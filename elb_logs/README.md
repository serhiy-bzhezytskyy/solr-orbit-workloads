# elb_logs workload

Access logs of an Application Load Balancer: 56,048,585 documents (2.76 GB compressed), one per request, with the request line broken out into method, URL, host, path and query. This workload is the OpenSearch Benchmark workload of the same name, converted with `solr-orbit convert-workload`. The 38 queries of the original are written in PPL, which Solr does not have, so the conversion writes them as Solr requests (see `SQL.md`).

## The corpus

`base-url` points at the corpus of the original workload; Solr Orbit downloads `documents.json.bz2` the first time. With `--test-mode` the workload reads `documents-1k.json.bz2`, the first 1,000 documents.

## Quick start

The queries need the `sql` module on the Solr node (`SOLR_MODULES=sql`).

```bash
# Short check: indexes 1,000 documents and runs each of the 38 requests once
solr-orbit run \
  --pipeline=benchmark-only \
  --target-host=localhost:8983 \
  --workload=elb_logs \
  --test-procedure=elb_logs-test \
  --test-mode

# The whole corpus and the queries
solr-orbit run \
  --pipeline=benchmark-only \
  --target-host=localhost:8983 \
  --workload=elb_logs \
  --test-procedure=elb_logs
```

## Test procedures

| Name | Default | Description |
|------|---------|-------------|
| `append-no-conflicts-index-only` | ✓ | Indexes the whole corpus. No queries, so it needs no module. |
| `elb_logs` | | Indexes the corpus, then runs the 38 requests described in `SQL.md`. |
| `elb_logs-test` | | The same, with one iteration of each request: a short run to check the setup. |

The upstream default runs the PPL queries and is left out, with `put-settings`.

## Parameters

* `bulk_indexing_clients` (default: 8), `bulk_size` (5000), `ingest_percentage` (100): indexing
* `collection_name` (default: `elb_logs`), `num_shards` (1), `replication_factor` (2), `configset_path`: the collection
* `cluster_health` (default: `green`), `request_timeout` (60), `error_level` (`non-fatal`). `optimize_timeout` (600) is the timeout of each `optimize`; a `request_timeout` that a run sets applies to it too
* `search_clients` (default: 1), `target_throughput` (2), `warmup_iterations` (100), `test_iterations` (100): the queries
* `date_range_start`, `date_range_end` (default: `2026-09-14T00:00:00Z`, `2026-10-10T00:00:00Z`, the days the corpus covers): the window of the query `t1-20`

## Percentiles

`t1-18`, `t1-19`, `t1-20` and `t1-21` ask for latency percentiles. Their values differ from OpenSearch's: both engines estimate them with a t-digest, Solr with an `AVLTreeDigest` and OpenSearch with a `MergingDigest`, and Solr's estimate depends on the order in which the values reach it, so it can also change between two runs of the same request. On a small group or a long tail the difference is large: for one group of `t1-18` with 9,330 requests the exact 99th percentile is 0.133, OpenSearch 3.10.0 gives 0.133 and Solr 10.1.0 gives 0.52 (5,000,000 documents). The groups and their counts are the same, but the rows that a sort by a percentile puts first can differ.

## License & Attribution

The corpus is generated data of the original workload, hosted by it, and carries no license statement there. The JSON configurations, the Solr configuration set, the operations and the test procedures of this directory are converted from the OpenSearch Benchmark workload `elb_logs` (https://github.com/opensearch-project/opensearch-benchmark-workloads), under Apache License 2.0, which applies here too.
