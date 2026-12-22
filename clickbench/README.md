# clickbench workload

ClickBench is the web analytics benchmark of ClickHouse: about 100 million page hits from Yandex.Metrica (99,997,497 documents, 23.7 GB compressed) and a set of analytical queries over them: counts, distinct counts, group-bys with sorts and limits, URL and search phrase filters. This workload is the OpenSearch Benchmark workload of the same name, converted with `solr-orbit convert-workload`.

## The corpus is not hosted

There is no `base-url`: the corpus has to be downloaded by the user from the source, `https://datasets.clickhouse.com/hits_compatible/hits.json.gz`, and placed where Solr Orbit looks for it, `~/.solr-orbit/benchmarks/data/clickbench/hits.json.gz`, then run with `--offline`. With `--test-mode` the workload reads `hits-1k.json.gz` in the same directory, which is the first 1,000 lines of the corpus compressed.

## Quick start

```bash
# Sanity check against a local Solr: the 1,000 documents of the test-mode corpus
solr-orbit run \
  --pipeline=benchmark-only \
  --target-host=localhost:8983 \
  --workload=clickbench \
  --offline \
  --test-mode

# The whole corpus
solr-orbit run \
  --pipeline=benchmark-only \
  --target-host=localhost:8983 \
  --workload=clickbench \
  --offline
```

## Test procedures

| Name | Default | Description |
|------|---------|-------------|
| `dsl-clickbench` | ✓ | Indexes the whole corpus and runs the 42 queries, each in its own task. |
| `dsl-clickbench-test` | | The same, as a short run to check the setup. |
| `streaming-agg-clickbench` | | Indexes the corpus and runs the aggregation queries the upstream workload names streaming-eligible. |
| `sql-clickbench` | | The PPL queries as Solr requests (SQL handler, streaming expressions, select handler), without indexing. |

The upstream workload has more: two procedures that run the 43 queries as PPL, the piped query language of OpenSearch's SQL plugin, which Solr does not have, and a `clickbench-test` of the same. The PPL procedures themselves are left out; their queries are here as Solr SQL in `sql-clickbench` (below), and so are `put-settings`, the snapshot operations and `wait-for-recovery` left out. `dsl-clickbench` is the default here because the upstream default is the PPL one.

## Queries

The 46 `dsl` operations upstream are ClickBench queries as the search requests that OpenSearch's SQL plugin writes for them. 42 are here, converted to Solr JSON requests and facets:

* `q19` (the minute of `EventTime` as the second key of a `multi_terms`), `q29` (`REGEXP_REPLACE(Referer, ...)` as the group key) and `q40` (a `CASE` as the group key) have no form in Solr's JSON facets, and `q28` (`AVG(CHAR_LENGTH(URL))`) averages a script, so `dsl-clickbench` leaves them out, and `CONVERTED.md` says why. Their PPL forms are below, as streaming expressions written by the conversion.
* A distinct count is `hll()`, an estimate, as `cardinality` is on OpenSearch, and the two engines differ by about 2 % on the 189,390-document sample (UserID: 35,769 exact, 35,604 on OpenSearch, 36,379 on Solr).
* The index sort that upstream declares in `index.json` is not applied: every procedure runs on an unsorted collection.
* Empty strings are not loaded. The loader adds documents through `pysolr`, which leaves out a field whose value is `""`, so a document with `"SearchPhrase": ""` has no `SearchPhrase` in Solr, where OpenSearch keeps the empty string. On the 1,000-document sample that is 17,865 values in 23 fields; for `SearchPhrase` 860 of the 1,000 documents are affected, and `q06`, `q17` and `q18` answer differently (OpenSearch 3.10.0: 1000 documents have the field and 113 distinct values; Solr: 140 and 112).

## The PPL queries as Solr requests

The conversion writes 42 of the 43 queries of the upstream PPL procedures (`operations/default.json`): 30 in Solr SQL, 11 as streaming expressions (`q19`, `q21`, `q22`, `q23`, `q28`, `q29`, `q30`, `q35`, `q36`, `q40`, `q42`) and one as a select request (`q24`). `q43` has a DSL form only. The upstream procedures do not schedule `q29`, so `sql-clickbench` does not run it either; the operation `stream-q29-referer-analysis` is in `operations/default.json`. SQL needs `SOLR_MODULES=sql` on the node.

Each request was compared with the PPL query on OpenSearch 3.10.0 on 1,066 documents (the first 1,000 of the corpus and 66 added):

* `q04` differs in the last digits of an average computed in double, and `q06` by one distinct value, the empty string (see Queries above).
* `q20`, `q28` and `q29` select nothing there. On synthetic rows `q20` returns the same 7 rows and `q28`, with its own threshold of 100,000, the same 2 groups.
* `q39` and `q41` end in `head N from M`, written as `OFFSET`. ⚠️ Solr 10.1.0 ignores `OFFSET` on an aggregation without an error (SOLR-9078), so these two return the first page, not the page at the offset; their whole results are equal.
* `q40` and `q42` are streaming expressions, which have no skip: they return the first 1,010 and 10,010 groups, and the page asked for is the last 10. On synthetic rows `q40` equals OpenSearch over all 1,010, and `q42` over the first 10,000 (all OpenSearch returns) and on its page.
* The other queries return the same rows.

## The streaming expressions

Streaming expressions read the matching documents through `/export`, so every field they name needs doc values and a large corpus needs heap on the node. Solr answers a refused expression or statement with `200` and an `EXCEPTION` row in the body, so the error rate of a run does not show a request that failed. Read the rows.

`q29` and `q40` were also run on 2,000,000 consecutive rows of the original file. `q29` returns 4 hosts above its threshold of 100,000 rows, with the same count, average length and minimum `Referer` as two separate stream requests that compute them (57 and 119 seconds in two runs); on synthetic values with and without `www.` it equals the answer computed from the values. `q40`'s first 1,010 groups (8 seconds) equal the answer computed from the file and the one OpenSearch gives.

* `q29` sorts the rows by the host in the memory of one node, twice: `rollup` computes the count and the average length, and since it cannot take the minimum of a string, the first row of each host gives `min(Referer)`, returned as `min_Referer`. It takes the length as `sub(length(split(x,"")),1)`: `length` is for arrays, and `split(x,"")` has one element more than the string has characters. A string with a character above U+FFFF was not measured.
* A field that a document lacks comes back from `rollup` as the string `NULL`; because empty strings are not loaded (above), `q40` groups those documents under `NULL` where OpenSearch has `""`.

## Parameters

* `bulk_indexing_clients` (default: 8), `bulk_size` (5000), `ingest_percentage` (100): indexing
* `collection_name` (default: `clickbench`), `num_shards` (1), `replication_factor` (2), `configset_path`: the collection
* `cluster_health` (default: `green`), `request_timeout` (60), `error_level` (`non-fatal`). `optimize_timeout` (600) is the timeout of each `optimize`; a `request_timeout` that a run sets applies to it too
* `search_clients` (default: 1), `target_throughput` (2), `warmup_iterations` (100), `test_iterations` (100), `time_period` (300), `warmup_time_period` (120): the queries
* `date_range_start`, `date_range_end`: the range of the buckets of `dsl-q43-hourly-pageviews`, a count by minute (default: `2013-07-01T00:00:00Z` to `2013-08-02T00:00:00Z`, the month the hits were collected in). Rows with an `EventTime` outside the range are in no bucket

## Checks

Converted from the upstream workload and run with `--test-mode` on Solr 10.1.0 with no parameter: `dsl-clickbench`, `dsl-clickbench-test` and `streaming-agg-clickbench` index the 1,000 documents and run every task with no error. The 42 queries select the same documents as on OpenSearch 3.10.0, and their aggregations are equal key by key, except for the distinct counts above, on 189,390 documents of the first part of the corpus and seven added so that the queries that select nothing there select something (apache/solr-orbit#229). Not run: the whole corpus and more than one node.

## License & Attribution

### Dataset license

**Source**: the ClickHouse hits dataset from Yandex.Metrica, https://datasets.clickhouse.com/hits_compatible/hits.json.gz
**License**: CC BY-NC-SA 4.0 (Creative Commons Attribution-NonCommercial-ShareAlike 4.0)
**Copyright**: © Yandex LLC

The dataset is not in this repository and is not hosted by it; it is downloaded by the user from the source above, under its license, which does not allow commercial use. When benchmark results are published: credit the ClickHouse/Yandex.Metrica dataset, link the source, state the CC BY-NC-SA 4.0 license and describe the modifications made.

### Workload configuration license

Apache License 2.0. It applies to the JSON configurations, the Solr configuration set, the operations and the test procedures of this directory, which are converted from the OpenSearch Benchmark workload `clickbench` (https://github.com/opensearch-project/opensearch-benchmark-workloads), also under Apache License 2.0.
