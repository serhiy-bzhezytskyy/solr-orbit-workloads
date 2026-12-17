## Geonames workload

This workload is based on a [geonames](http://www.geonames.org/) dump of the file
[allCountries.zip](http://download.geonames.org/export/dump/allCountries.zip) retrieved as of
**April 27, 2017**. This is a **fixed historical snapshot** — it is not updated as the live
Geonames database changes — which ensures reproducible benchmark results across runs and time.

For further details about the semantics of individual fields, please see the
[geonames dump README](http://download.geonames.org/export/dump/readme.txt).

Modifications from the original data:

* The original CSV data have been converted to JSON.
* The original `longitude` and `latitude` fields are combined into a single `location` field
  (`[longitude, latitude]` array in GeoJSON order).

### Example Document

```json
{
  "geonameid": 2986043,
  "name": "Pic de Font Blanca",
  "asciiname": "Pic de Font Blanca",
  "alternatenames": "Pic de Font Blanca,Pic du Port",
  "feature_class": "T",
  "feature_code": "PK",
  "country_code": "AD",
  "admin1_code": "00",
  "population": 0,
  "dem": "2860",
  "timezone": "Europe/Andorra",
  "location": [
    1.53335,
    42.64991
  ]
}
```

### Test Procedures

* `append-no-conflicts` (default): Indexes the whole corpus with unique document IDs, times requests to Solr's Metrics API (`collection-metrics` for the collection, `node-metrics` for the node), then runs a suite of search and faceting queries.
* `append-no-conflicts-index-only`: Indexes the whole corpus with unique document IDs, no queries.
* `append-sorted-no-conflicts`: Same as `append-no-conflicts-index-only`, on a collection whose merge policy sorts the index by `country_code_raw` and `admin1_code_raw`, both ascending. It uses the config set `geonames_sorted`, which is `geonames` plus the `SortingMergePolicyFactory` of that sort, under a name of its own so that Solr does not serve the plain config set from its cache.
* `append-fast-with-conflicts`: Same as `append-no-conflicts-index-only`, on a collection with six shards (`num_shards`, default 6), a soft commit every 30 seconds and a hard commit when the transaction log passes 4 GB, which are the shard count, refresh interval and translog size that the upstream procedure sets. It uses the config set `geonames_fast`, which is `geonames` with those two commit settings, under a name of its own so that Solr does not serve the plain config set from its cache. Despite its name and description it indexes without conflicts: upstream's `index-append` has no conflict parameter and the procedure never runs `index-update`, which is the operation that writes conflicting ids.

### Scoring operations

* `field_value_function_query`: ranks every document by `log10(population * 1.2 + 2)`, written as the function query `log(sum(product(population,1.2),2))`; Solr's `log` is the base-10 logarithm.
* `decay_geo_gauss_function_query`: ranks every document by a gaussian decay of its distance from `52.37,4.8951`, with a scale of 500 km, no offset and a decay of 0.1 at the scale. The score is `exp(-d^2 / (2*sigma^2))`, where `d` is `geodist(location, ...)` in kilometres and `2*sigma^2 = -scale^2 / ln(decay) = 108573.62` km^2, which is the constant in the query. Solr has no built-in decay function, so the curve is composed from `exp`, `pow` and `div`.

### Expression operation

`expression` orders all documents by `abs(ln(abs(population) + 1) + lon + lat)`, a Lucene expression evaluated for every document. The expression is registered as the function `custom_func_expression` in the collection's `solrconfig.xml` and called with `population`, `location_lon` and `location_lat`. `location_lat` and `location_lon` are fields of their own in the schema (doc values only); they are filled from `location` when a document is indexed, by the update processor chain `geo-split` in the same file, so the corpus is unchanged.

Because they belong to the collection's configuration, the two fields and the chain apply to every operation of this workload, not only to this one.

### Script score operations

`painless_static`, `painless_dynamic`, `field_value_script_score` and `decay_geo_gauss_script_score` are the four Painless scripts of the upstream workload, written as the Lucene expressions that compute the same number (to within float precision, apache/solr-orbit#191). Each is registered in the collection's `solrconfig.xml` as `custom_func_<name>` and called from its operation, like `expression`: `painless_static` and `painless_dynamic` score by `abs(ln(abs(population) + 1) + lon * lat)`, `field_value_script_score` by `log10(population * 1.2 + 2)`, and `decay_geo_gauss_script_score` by the gaussian decay of the distance from `52.37,4.8951` with a scale of 500 km, written with `haversinMeters`. The operations that read `location_lat` and `location_lon` use the two fields and the update chain described above.

### Keyset operations

`asc_sort_with_cursor_population` (after population 1,000,000), `desc_sort_with_cursor_geonameid` and `asc_sort_with_cursor_geonameid` (after geonameid 5,000,000) fetch the page that follows a given sort value, with a `cursorMark` set in the request.

A cursor mark is the Base64 of the JavaBin encoding of one value per sort clause, in order: here the value to start after, and an `id` that excludes documents equal to it (`"~"`, above every id, for `id asc`; the empty string for `id desc`). Solr requires the uniqueKey `id` in the sort when a cursor is used, so these operations sort by it as a second key. A new starting point needs a new mark.

### Relatedness operations

`relatedness_selective` (documents whose `alternatenames` contain `street`) and `relatedness_unselective` (documents whose `timezone` contains `America`) list the ten terms of `alternatenames` that are most characteristic of the matching documents. They use a terms facet sorted by `relatedness()`, with the matching documents as the foreground and the whole collection as the background.

The score is the `relatedness()` value; the text of the documents is not analysed again at query time, the facet reads the indexed terms.

`relatedness_sampled_selective` and `relatedness_sampled_unselective` list the same terms for the 100 best-scoring documents of the query only, as the upstream `significant_text` does under a `sampler` aggregation. Solr has no single request for that, so the `sampled-search` operation first asks for the 100 best documents and then runs the facet over exactly those, with them as the foreground too (apache/solr-orbit#192). The sample is 100 documents of the whole collection; the collection has one shard, so that is also 100 per shard as upstream counts them. For the unselective query every matching document scores the same, so which 100 are sampled follows the index layout.

### Parameters

This workload allows the following parameters via `--workload-params`:

#### Indexing

* `bulk_size` (default: `5000`): Number of documents per bulk indexing request.
* `bulk_indexing_clients` (default: `8`): Number of clients that issue bulk indexing requests.
* `warmup_time_period` (default: `120`): Seconds of indexing warm-up before measurements begin.
* `ingest_percentage` (default: `100`): A number between 0 and 100 that defines how much of the document corpus should be ingested.
* `conflicts` (default: `"random"`): Type of id conflicts to simulate. Valid values are `sequential` (a document id is replaced with a sequentially increasing id) and `random` (replaced with a random other id).
* `conflict_probability` (default: `25`): A number between 0 and 100 that defines the probability of id conflicts. Only applies when running `index-update` operations.
* `on_conflict` (default: `"index"`): Whether to use an `"index"` or `"update"` action when simulating an id conflict.
* `recency` (default: `0`): A number between 0 and 1 that biases towards more recent ids when simulating conflicts. `0` means uniform distribution; `1` means always pick the most recent id.
* `error_level` (default: `"non-fatal"`): Error handling for bulk operations. Use `"fatal"` to abort on any indexing error.

#### Collection

* `num_shards` (default: `1`): Number of shards for the Solr collection.
* `replication_factor` (default: `1`): Number of NRT replica copies per shard.

#### Optimize

* `max_segments`: The number of segments to optimize down to; when it is not set, Solr decides.
* `optimize_timeout` (default: `600`): Seconds the optimize operation may take before the benchmark gives up on it.

#### Search

* `target_throughput`: Global default for maximum requests per second across all search operations. Use `none` for no limit. Individual operations can be overridden with `<operation_name>_target_throughput`.
* `search_clients` (default: `1`): Number of clients issuing search requests.
* `warmup_iterations`: Global default warmup iterations before measurement begins.
* `iterations`: Global default number of measured iterations per operation.

### License

The data originates from [GeoNames](https://www.geonames.org/) and is licensed under the
[Creative Commons Attribution 3.0 License](https://creativecommons.org/licenses/by/3.0/).
Use of this data requires crediting GeoNames as the source.

```
This work is licensed under a Creative Commons Attribution 3.0 License,
see http://creativecommons.org/licenses/by/3.0/
The Data is provided "as is" without warranty or any representation of accuracy, timeliness or completeness.
```
