## HTTP logs workload

This workload is based on [Web server logs from the 1998 Football world cup](http://ita.ee.lbl.gov/html/contrib/WorldCup.html): 247,249,096 requests in seven document files, one Solr collection for each (`logs-181998` … `logs-241998`).

> **Corpus not currently available for download.** The hosted data corpus has been removed pending a data-license review. Obtain the source data yourself from the original source (https://ita.ee.lbl.gov/html/contrib/WorldCup.html) and provide it locally with `--offline` and a populated data directory.

Modifications to the source data:

* Applied number to IP conversion as suggested in the original readme
* Removed illegal characters in "object_mappings.sort"
* Transformed the source data to a bulk-friendly JSON format (ignoring all entries that contained unrecognised / problematic characters and invalid IP addresses like "0"; around 0.001% of the source data was lost due to this approach)

### Example Document

```json
{
  "@timestamp": 898459201,
  "clientip": "211.11.9.0",
  "request": "GET /english/index.html HTTP/1.0",
  "status": 304,
  "size": 0
}
```

`@timestamp` is in epoch seconds in the files; the runner writes it to Solr as an ISO-8601 instant (`1998-05-21T19:20:01Z`), which a `pdate` needs, and the generated `id` is a UUID. The corpus has no id of its own and 832 lines of a 999,890-line sample repeat another line exactly, so an id taken from the content would merge them.

### Test Procedures

* `append-no-conflicts` (default): indexes the whole corpus, then runs the search operations of `operations/default.json`.
* `append-no-conflicts-original`: the same with the earlier, shorter set of searches: without `hourly_facet_with_filter`, `hourly_facet_with_filter_and_metrics` and `multi_term_facet`.
* `append-no-conflicts-index-only`: indexes the whole corpus, no queries.
* `append-sorted-no-conflicts`: indexes the whole corpus into collections whose index is sorted by `@timestamp`, newest first. Each collection gets a config set of its own (`configsets/<collection>_sorted`) whose merge policy is `SortingMergePolicyFactory`; the procedure only passes the suffix `_sorted`.
* `update`: indexes the corpus with a quarter of the ids repeated (`conflict_probability`, default 25), so that the repeated documents update the earlier ones; on the 7,000-line test corpus of `--test-mode` it leaves 5,212 documents.
* `append-index-only-with-ingest-pipeline`: indexes the whole corpus through an update chain of the config set, chosen by `ingest_pipeline` (see below), then commits and optimizes. No queries.
* `intra-segment`: indexes the whole corpus, then runs the 27 operations of `operations/intra-segment.json` (facets, cardinality, percentiles, significant terms, span and interval queries, a histogram of `size`, …).

### Values written by hand

The converter writes a marker where OpenSearch needed no value and Solr does; these are the values of the shipped files, each measured on the whole corpus (247,249,096 documents):

* `date_range_start` (default `1998-04-30T19:00:00Z`) and `date_range_end` (default `1998-06-14T21:00:00Z`): the range of the three hourly facets (`hourly_facet`, `hourly_facet_with_filter`, `hourly_facet_with_filter_and_metrics`). A Solr range facet needs both ends. The first document is at 1998-04-30T19:30:17Z and the last at 1998-06-14T20:00:00Z, so the range holds every document in 1,082 hourly ranges.
* `intra-histogram-facet` counts `size` in ranges of 100 from `start` 0 to `end` 2891900: the largest `size` of the corpus is 2,891,887. That is 28,919 ranges, and Solr's cost of a range facet grows with their number: **3.7 s per request on Solr against 0.06 s on OpenSearch** (999,890-document sample, 7 collections). It is a different cost from OpenSearch's for the same answer, not a defect of the run; lower `end` to make it cheaper.

### Operations that do not answer as in OpenSearch

* `intra-significant-terms-facet`, `intra-match-significant-terms-facet`, `intra-terms-significant-terms-facet`: OpenSearch scores with JLH and drops the terms that are not significant; Solr ranks by `relatedness` and returns the top five, so the lists differ (with the whole index as foreground and background OpenSearch returns nothing, Solr five terms). The work is comparable, the answer is not the same.
* `intra-cardinality-*` and `intra-percentiles-facet`: both engines estimate (HyperLogLog, t-digest). Against the exact distinct `clientip` (565,303 on the first six files, 65.8 million documents) OpenSearch says 566,996 and the shipped Solr operation 565,303 (Solr's own `unique()` over the seven collections says 600,753, so the operation does not use it; on the 999,890-document sample the exact value was 425,569, OpenSearch 419,125 and Solr 434,458); On the first six files (65.8 million documents) Solr's percentiles are the closer ones on average, but Solr's answer changes between two identical requests on an unchanged index (the 25th percentile 198.3 in seven runs of eight and 204.5 in the eighth), OpenSearch's does not: the 25th is 198 in Solr, 232 in OpenSearch, 190 exactly, and the 99th 58,701 against 54,663 and 60,349; on a 1,000-document sample it was the other way round, so the direction depends on the data (Solr uses an `AVLTreeDigest`, OpenSearch a `MergingDigest`). `intra-percentile-ranks-facet` counts documents exactly in Solr (divide by `size_ranks_count` for a percent), where OpenSearch estimates: at rank 1000 it says 53.95 % against the exact 58.93 %.
* `intra-extended-stats-facet`: Solr's `variance` and `stddev` are the sample ones, OpenSearch's `variance_sampling` and `std_deviation_sampling`.
* `intra-adjacency-matrix-facet`: Solr also lists the empty intersections, with a count of 0.
* `multi_terms` facet: Solr refines every level, so its counts are exact; OpenSearch's default is approximate on seven shards.

### Reindex

The procedure `append-no-conflicts-index-reindex-only` indexes the corpus and then copies the seven collections into one new collection, `reindexed-logs`. Solr's `REINDEXCOLLECTION` takes one source and creates and locks its own target, so the copy is a streaming expression sent to the destination: a `list` of seven copies, each an `update` and `commit` over the `/export` of one source (sorted on `id`), run one after the other. The procedure deletes and creates the destination first, from the config set of the first source, and no other procedure declares it.

* Every stored field that no `copyField` fills is copied; `request_raw` is not read, the destination's `copyField` fills it again. A field without doc values (`request`, `geoip_location`) is read from its stored value (`includeStoredFields`).
* A field name that starts with `@` has to be the last in the field list: `/export` refuses it at the start of a list.
* The request waits for the whole copy (`request-timeout` 7200, as upstream's `request_timeout`).
* The sources are not read side by side: a `merge` of two sources ended with `Idle timeout 60000 ms elapsed` at 386,000 documents on one node, while one source after the other copied 1.6 million.

### Left out

* `grpc-index-append`, `grpc-cbor-index-append` and the procedure `grpc-append-no-conflicts-index-only`: Solr has no gRPC request transport.
* The seven `create-http-log-*-search-pipeline` operations and the procedure `search-pipeline`: they measure OpenSearch's search-pipeline framework, which Solr does not have.
* `intra-terms-top-hits-facet` asks for three documents of each of five status buckets with no query, so every document scores the same; it is a `terms` facet on `id` ordered by the index (`method` `stream`) under the bucket. On the 65.8 million documents both engines return the same five buckets with the same counts (55,316,315, 10,170,927, 165,750, 126,648, 4,186) and three documents of each bucket's status, which are not the same documents.
* `intra-match-top-hits-facet` is not under a bucket, so it is a search with `limit` 3: the same 57,637,748 hits and the same top score (1.61969) as OpenSearch; the documents that share that score come in each engine's own order.
* The generated-corpus option of upstream (`expand-data-corpus.py`) is not part of this workload.

### Ingest pipelines

OpenSearch's ingest pipelines are update chains in the `solrconfig.xml` of each config set, each with an update handler of the same name (`/update/http-log-grok-pipeline`); the bulk operation names the handler (`update-handler`). The procedure `append-index-only-with-ingest-pipeline` takes `ingest_pipeline`:

* `baseline` (default): the pipeline of upstream that changes nothing (an `uppercase` of a field that does not exist), as a chain with a processor that matches no field. It measures the cost of going through a chain. The documents are those of the parsed corpus.
* `grok`: the documents of the `unparsed` corpus (`documents-<n>.unparsed.json.bz2`, one `message` field with the log line, the timestamp in the zone -05:00; 247,249,096 lines in all), cut into `clientip`, `@timestamp`, `request`, `status` and `size` by the chain: the field is copied once for each capture, each copy is cut by a regular expression expanded from the grok pattern of upstream, copies that matched nothing are dropped, and the timestamp is parsed. `message` stays in the document. Like the parsed corpus it has to be provided locally (see the note at the top); on 2026-12-22 the files `documents-<n>.unparsed.json.bz2` were not served by the host that still serves the parsed ones (the parsed file answered, the unparsed one was refused as a key that is not there), so the form of the line is the one upstream's README shows and `grok` has been run on lines built from the parsed corpus in that form, not on OSB's own file.
* `geoip`: the documents of the parsed corpus, with `geoip_country_name`, `geoip_city_name` and `geoip_location` added from the address in `clientip`, as OpenSearch's `geoip` processor adds `geoip.country_name`, `geoip.city_name` and `geoip.location`. ⚠️ Solr has no update processor that looks an address up in a GeoIP database, so the chain uses a class of this workload (`org.solrorbit.geoip.GeoIpUpdateProcessorFactory`, source in `_tools/geoip`) and **it runs only on a node that has it**: the node must start with a module that holds the jar of that class and MaxMind's reader (`SOLR_MODULES`), and a GeoLite2 City database that you get from MaxMind yourself, at `/opt/geoip/GeoLite2-City.mmdb` or at the path of `-Dgeoip.database`. Without them the creation of the first collection fails (the other values of `ingest_pipeline` are not affected: the chain is only in the config sets `configsets/logs-<n>_geoip`, which the procedure takes for `geoip`). How to build and install it, and what was measured, is in `_tools/geoip/README.md`.

`index-append-with-timestamp-pipeline` (the grok of the timestamp alone) is converted too, but no procedure selects it: upstream's procedure creates `create-http-log-<ingest_pipeline>-pipeline` and the pipeline of that operation is named `create-timestamp-pipeline`.

How it differs from OpenSearch's grok: a line the pattern does not match fails the document there, and here it is indexed with `message` only; a pattern is matched once there and five times here (once for each field), so the indexing rate of `grok` is not the rate of OpenSearch's pipeline for the same work. Measured on 1,000 lines of the first file written in the unparsed form, against OpenSearch 3.10.0 (`_simulate` of the pipeline of upstream): the same five fields on every line (0 of 1,000 differ), and the instants equal the epoch seconds of the parsed corpus. Run through the procedure on the 1,000-line test corpus of each of the seven files (`--test-mode`), the seven collections hold 7,000 documents whose fields equal the parsed corpus's, for `grok` and `baseline` with no error; for `geoip` the 7,000 documents (6,345 with an entry in the database) have the same country, city and location as OpenSearch's pipeline gives for the same addresses, 0 differ. The whole unparsed corpus has not been run, and neither has the whole parsed corpus through `geoip`.

### Parameters

This workload allows the following parameters to be specified using `--workload-params` (a value with a colon, such as an ISO time, needs a JSON file):

* `bulk_size` (default: 5000)
* `bulk_indexing_clients` (default: 8): Number of clients that issue bulk indexing requests.
* `ingest_percentage` (default: 100): A number between 0 and 100 that defines how much of the document corpus should be ingested.
* `num_shards` (default: 1)
* `replication_factor` (default: 2)
* `date_range_start` and `date_range_end`: The range of the hourly facets, see above.
* `conflicts`, `on_conflict` and `conflict_probability` (defaults: random, update, 25): used by the procedure `update` only.
* `max_segments`: If set, the force-merge after indexing merges down to this number of segments.
* `ingest_pipeline` (default: `baseline`): Only for `append-index-only-with-ingest-pipeline`: `baseline`, `grok` or `geoip`, see above.
* `error_level` (default: "non-fatal"): Available for bulk operations only to specify ignore-response-error-level.
* `warmup_iterations` and `iterations`: For the search operations; each operation also has `<operation>_warmup_iterations` and `<operation>_iterations`.
* `target_throughput` (default: default values for each operation): Number of requests per second; each operation also has `<operation>_target_throughput`.
* `search_clients`: Number of clients that issue search requests; each operation also has `<operation>_search_clients`.

### License

Original license text:

               Copyright (C) 1997, 1998, 1999 Hewlett-Packard Company
                             ALL RIGHTS RESERVED.

      The enclosed software and documentation includes copyrighted works
      of Hewlett-Packard Co. For as long as you comply with the following
      limitations, you are hereby authorized to (i) use, reproduce, and
      modify the software and documentation, and to (ii) distribute the
      software and documentation, including modifications, for
      non-commercial purposes only.

      1.  The enclosed software and documentation is made available at no
          charge in order to advance the general development of
          the Internet, the World-Wide Web, and Electronic Commerce.

      2.  You may not delete any copyright notices contained in the
          software or documentation. All hard copies, and copies in
          source code or object code form, of the software or
          documentation (including modifications) must contain at least
          one of the copyright notices.

      3.  The enclosed software and documentation has not been subjected
          to testing and quality control and is not a Hewlett-Packard Co.
          product. At a future time, Hewlett-Packard Co. may or may not
          offer a version of the software and documentation as a product.

      4.  THE SOFTWARE AND DOCUMENTATION IS PROVIDED "AS IS".
          HEWLETT-PACKARD COMPANY DOES NOT WARRANT THAT THE USE,
          REPRODUCTION, MODIFICATION OR DISTRIBUTION OF THE SOFTWARE OR
          DOCUMENTATION WILL NOT INFRINGE A THIRD PARTY'S INTELLECTUAL
          PROPERTY RIGHTS. HP DOES NOT WARRANT THAT THE SOFTWARE OR
          DOCUMENTATION IS ERROR FREE. HP DISCLAIMS ALL WARRANTIES,
          EXPRESS AND IMPLIED, WITH REGARD TO THE SOFTWARE AND THE
          DOCUMENTATION. HP SPECIFICALLY DISCLAIMS ALL WARRANTIES OF
          MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE.

      5.  HEWLETT-PACKARD COMPANY WILL NOT IN ANY EVENT BE LIABLE FOR ANY
          DIRECT, INDIRECT, SPECIAL, INCIDENTAL OR CONSEQUENTIAL DAMAGES
          (INCLUDING LOST PROFITS) RELATED TO ANY USE, REPRODUCTION,
          MODIFICATION, OR DISTRIBUTION OF THE SOFTWARE OR DOCUMENTATION.
