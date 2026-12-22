# Workload Conversion Record

This workload was automatically converted from OpenSearch Benchmark format to
Solr Orbit format by `solrorbit.conversion.workload_converter`.

## Metadata

- **Source workload**: `elb_logs`
- **Converted at**: `2026-12-22T15:44:50Z`
- **Converter version**: solr.conversion.workload_converter v1.0

## Skipped Operations

- `t1-06-5xx-rate`
- `t1-18-latency-errors-by-consumer`
- `t1-20-latency-percentiles-over-time`
- `t1-27-timechart-by-status`
- `t1-29-bytes-per-client`
- `t1-32-traffic-per-lb`
- `t2-05-near-unique-two-key`
- `t2-06-three-key-expression`
- `t2-08-ninety-aggregates`
- `t2-13-regex-alternation`
- `t2-14-rex-extraction-topn`
- `t2-15-dedup-latest-per-key`
- `put-settings`
- `put-settings`
- `t1-06-5xx-rate`
- `t1-18-latency-errors-by-consumer`
- `t1-20-latency-percentiles-over-time`
- `t1-27-timechart-by-status`
- `t1-29-bytes-per-client`
- `t1-32-traffic-per-lb`
- `t2-05-near-unique-two-key`
- `t2-06-three-key-expression`
- `t2-08-ninety-aggregates`
- `t2-13-regex-alternation`
- `t2-14-rex-extraction-topn`
- `t2-15-dedup-latest-per-key`
- `t1-06-5xx-rate`
- `t1-18-latency-errors-by-consumer`
- `t1-20-latency-percentiles-over-time`
- `t1-27-timechart-by-status`
- `t1-29-bytes-per-client`
- `t1-32-traffic-per-lb`
- `t2-05-near-unique-two-key`
- `t2-06-three-key-expression`
- `t2-08-ninety-aggregates`
- `t2-13-regex-alternation`
- `t2-14-rex-extraction-topn`
- `t2-15-dedup-latest-per-key`

### Why they were left out

- it is a search in PPL, the piped query language of OpenSearch's SQL plugin (/_plugins/_ppl), which Solr does not have; the nearest Solr form is its SQL handler (/sql, another language, a module to enable) and needs a translation per query; its statement in Solr's SQL was tried and refused: an eval after stats has no form here: `t1-06-5xx-rate`
- it is a search in PPL, the piped query language of OpenSearch's SQL plugin (/_plugins/_ppl), which Solr does not have; the nearest Solr form is its SQL handler (/sql, another language, a module to enable) and needs a translation per query; its statement in Solr's SQL was tried and refused: an eval has no form in Solr's SQL here; a streaming expression was tried too and refused: a percentile next to an eval has no form here: `t1-18-latency-errors-by-consumer`
- it is a search in PPL, the piped query language of OpenSearch's SQL plugin (/_plugins/_ppl), which Solr does not have; the nearest Solr form is its SQL handler (/sql, another language, a module to enable) and needs a translation per query; its statement in Solr's SQL was tried and refused: a group key span() has no form in Solr's SQL, which has no date truncation; a streaming expression was tried too and refused: a percentile by a time span needs the window of the data, which the query does not hold: `t1-20-latency-percentiles-over-time`
- it is a search in PPL, the piped query language of OpenSearch's SQL plugin (/_plugins/_ppl), which Solr does not have; the nearest Solr form is its SQL handler (/sql, another language, a module to enable) and needs a translation per query; its statement in Solr's SQL was tried and refused: the PPL command 'timechart' has no form in Solr's SQL here: `t1-27-timechart-by-status`
- it is a search in PPL, the piped query language of OpenSearch's SQL plugin (/_plugins/_ppl), which Solr does not have; the nearest Solr form is its SQL handler (/sql, another language, a module to enable) and needs a translation per query; its statement in Solr's SQL was tried and refused: the PPL command 'eval mb = received_bytes / 1000000.0' has no form here: only name = if(field <op> number, number, number) or name = case(field <op> number [and ...], 'label', ...): `t1-29-bytes-per-client`
- it is a search in PPL, the piped query language of OpenSearch's SQL plugin (/_plugins/_ppl), which Solr does not have; the nearest Solr form is its SQL handler (/sql, another language, a module to enable) and needs a translation per query; its statement in Solr's SQL was tried and refused: the PPL command 'eval tb = received_bytes + sent_bytes' has no form here: only name = if(field <op> number, number, number) or name = case(field <op> number [and ...], 'label', ...): `t1-32-traffic-per-lb`
- it is a search in PPL, the piped query language of OpenSearch's SQL plugin (/_plugins/_ppl), which Solr does not have; the nearest Solr form is its SQL handler (/sql, another language, a module to enable) and needs a translation per query; its statement in Solr's SQL was tried and refused: an eval has no form in Solr's SQL here; a streaming expression was tried too and refused: the aggregate AVG(received_bytes) has no streaming metric here: `t2-05-near-unique-two-key`
- it is a search in PPL, the piped query language of OpenSearch's SQL plugin (/_plugins/_ppl), which Solr does not have; the nearest Solr form is its SQL handler (/sql, another language, a module to enable) and needs a translation per query; its statement in Solr's SQL was tried and refused: the PPL command 'eval m = minute(`@timestamp`)' has no form here: only name = if(field <op> number, number, number) or name = case(field <op> number [and ...], 'label', ...): `t2-06-three-key-expression`
- it is a search in PPL, the piped query language of OpenSearch's SQL plugin (/_plugins/_ppl), which Solr does not have; the nearest Solr form is its SQL handler (/sql, another language, a module to enable) and needs a translation per query; its statement in Solr's SQL was tried and refused: the aggregate 'sum(received_bytes + 1) as s1' takes an expression, not a field: `t2-08-ninety-aggregates`
- it is a search in PPL, the piped query language of OpenSearch's SQL plugin (/_plugins/_ppl), which Solr does not have; the nearest Solr form is its SQL handler (/sql, another language, a module to enable) and needs a translation per query; its statement in Solr's SQL was tried and refused: the function 'regex_match' in a condition has no form in Solr's SQL here: `t2-13-regex-alternation`
- it is a search in PPL, the piped query language of OpenSearch's SQL plugin (/_plugins/_ppl), which Solr does not have; the nearest Solr form is its SQL handler (/sql, another language, a module to enable) and needs a translation per query; its statement in Solr's SQL was tried and refused: the PPL command 'rex' has no form in Solr's SQL here: `t2-14-rex-extraction-topn`
- it is a search in PPL, the piped query language of OpenSearch's SQL plugin (/_plugins/_ppl), which Solr does not have; the nearest Solr form is its SQL handler (/sql, another language, a module to enable) and needs a translation per query; its statement in Solr's SQL was tried and refused: the PPL command 'dedup' has no form in Solr's SQL here: `t2-15-dedup-latest-per-key`
- it sets a cluster setting, in the workloads search.default_search_timeout (-1, none, unless the user gives one); Solr has no cluster-wide default, only a timeAllowed default per collection through the request handler's defaults, which can be set only once the collection exists: `put-settings`

## Conversion Issues

- operation 't1-01-status-504' is a PPL selection of every field written for Solr's select handler
- operation 't1-03-5xx-count-5min-by-status' is a PPL query written as a streaming expression over /export, which Solr runs without a module
- operation 't1-04-status-mix-over-time' is a PPL query written as a streaming expression over /export, which Solr runs without a module
- operation 't1-05-hourly-requests-errors' is a PPL query written as a streaming expression over /export, which Solr runs without a module
- operation 't1-07-top-urls-5xx' is a PPL query written as a statement of Solr's SQL handler (/sql): start Solr with the module sql
- operation 't1-08-5xx-newest-1000' is a PPL selection of every field written for Solr's select handler
- operation 't1-09-elb-vs-target-status' is a PPL query written as a streaming expression over /export, which Solr runs without a module
- operation 't1-11-requests-per-client' is a PPL query written as a statement of Solr's SQL handler (/sql): start Solr with the module sql
- operation 't1-13-top-verb-client' is a PPL query written as a statement of Solr's SQL handler (/sql): start Solr with the module sql
- operation 't1-14-client-elb-url-counts' is a PPL query written as a statement of Solr's SQL handler (/sql): start Solr with the module sql
- operation 't1-15-safari-urls' is a PPL query written as a streaming expression over /export, which Solr runs without a module
- operation 't1-17-scanner-hunting' is a PPL query written as a streaming expression over /export, which Solr runs without a module
- operation 't1-19-latency-per-backend' is a PPL query written as a streaming expression over /export, which Solr runs without a module
- operation 't1-21-p95-latency-per-status' is a PPL query written as a streaming expression over /export, which Solr runs without a module
- operation 't1-23-avg-processing-times' is a PPL query written as a statement of Solr's SQL handler (/sql): start Solr with the module sql
- operation 't1-24-slowest-requests' is a PPL query written as a streaming expression over /export, which Solr runs without a module
- operation 't1-28-distinct-clients' is a PPL query written as a statement of Solr's SQL handler (/sql): start Solr with the module sql
- operation 't1-33-one-day-rows' is a PPL selection of every field written for Solr's select handler
- operation 't1-34-oldest-100' is a PPL selection of every field written for Solr's select handler
- operation 't2-01-count-all' is a PPL query written as a statement of Solr's SQL handler (/sql): start Solr with the module sql
- operation 't2-04-two-key-topn' is a PPL query written as a statement of Solr's SQL handler (/sql): start Solr with the module sql
- operation 't2-07-topn-no-order' is a PPL query written as a statement of Solr's SQL handler (/sql): start Solr with the module sql
- operation 't2-09-ten-key-groupby' is a PPL query written as a streaming expression over /export, which Solr runs without a module
- operation 't2-10-twenty-key-groupby' is a PPL query written as a streaming expression over /export, which Solr runs without a module
- operation 't2-11-deep-pagination' is a PPL query written as a statement of Solr's SQL handler (/sql): start Solr with the module sql
- operation 't2-16-numeric-point-lookup' is a PPL query written as a statement of Solr's SQL handler (/sql): start Solr with the module sql
- test_procedures/default.json: cannot parse as JSON fragment (Cannot parse as JSON after Jinja2 substitution: Expecting ',' delimiter: line 7 column 9 (char 240)); copied verbatim
- create-collection: OpenSearch index settings dropped, Solr does not read them
- operation 't1-01-status-504' is a PPL selection of every field written for Solr's select handler
- operation 't1-03-5xx-count-5min-by-status' is a PPL query written as a streaming expression over /export, which Solr runs without a module
- operation 't1-04-status-mix-over-time' is a PPL query written as a streaming expression over /export, which Solr runs without a module
- operation 't1-05-hourly-requests-errors' is a PPL query written as a streaming expression over /export, which Solr runs without a module
- operation 't1-07-top-urls-5xx' is a PPL query written as a statement of Solr's SQL handler (/sql): start Solr with the module sql
- operation 't1-08-5xx-newest-1000' is a PPL selection of every field written for Solr's select handler
- operation 't1-09-elb-vs-target-status' is a PPL query written as a streaming expression over /export, which Solr runs without a module
- operation 't1-11-requests-per-client' is a PPL query written as a statement of Solr's SQL handler (/sql): start Solr with the module sql
- operation 't1-13-top-verb-client' is a PPL query written as a statement of Solr's SQL handler (/sql): start Solr with the module sql
- operation 't1-14-client-elb-url-counts' is a PPL query written as a statement of Solr's SQL handler (/sql): start Solr with the module sql
- operation 't1-15-safari-urls' is a PPL query written as a streaming expression over /export, which Solr runs without a module
- operation 't1-17-scanner-hunting' is a PPL query written as a streaming expression over /export, which Solr runs without a module
- operation 't1-19-latency-per-backend' is a PPL query written as a streaming expression over /export, which Solr runs without a module
- operation 't1-21-p95-latency-per-status' is a PPL query written as a streaming expression over /export, which Solr runs without a module
- operation 't1-23-avg-processing-times' is a PPL query written as a statement of Solr's SQL handler (/sql): start Solr with the module sql
- operation 't1-24-slowest-requests' is a PPL query written as a streaming expression over /export, which Solr runs without a module
- operation 't1-28-distinct-clients' is a PPL query written as a statement of Solr's SQL handler (/sql): start Solr with the module sql
- operation 't1-33-one-day-rows' is a PPL selection of every field written for Solr's select handler
- operation 't1-34-oldest-100' is a PPL selection of every field written for Solr's select handler
- operation 't2-01-count-all' is a PPL query written as a statement of Solr's SQL handler (/sql): start Solr with the module sql
- operation 't2-04-two-key-topn' is a PPL query written as a statement of Solr's SQL handler (/sql): start Solr with the module sql
- operation 't2-07-topn-no-order' is a PPL query written as a statement of Solr's SQL handler (/sql): start Solr with the module sql
- operation 't2-09-ten-key-groupby' is a PPL query written as a streaming expression over /export, which Solr runs without a module
- operation 't2-10-twenty-key-groupby' is a PPL query written as a streaming expression over /export, which Solr runs without a module
- operation 't2-11-deep-pagination' is a PPL query written as a statement of Solr's SQL handler (/sql): start Solr with the module sql
- operation 't2-16-numeric-point-lookup' is a PPL query written as a statement of Solr's SQL handler (/sql): start Solr with the module sql
- create-collection: OpenSearch index settings dropped, Solr does not read them
- create-collection: OpenSearch index settings dropped, Solr does not read them
- create-collection: OpenSearch index settings dropped, Solr does not read them
- procedure 'elb_logs' runs statements of Solr's SQL handler: it is not the default and needs the module sql
- procedure 'elb_logs-test' runs statements of Solr's SQL handler: it is not the default and needs the module sql
- check_cluster_health.json: check-cluster-health reads the cluster state and does not wait for a status: a Solr collection creation has returned when it is read
- optimize.json: the force-merge part is an optimize alone: Solr's optimize returns when the merge is done, so the refresh and the wait for merges that follow it upstream are left out
- index.json: the index sort it declares was not applied: only a sort named in a procedure's index settings is carried over, and every procedure here runs on an unsorted collection
- removed inline task of type 'put-settings' in elb-logs-schedule.json
- removed task of 't1-06-5xx-rate' in elb-logs-schedule.json
- removed task of 't1-18-latency-errors-by-consumer' in elb-logs-schedule.json
- removed task of 't1-20-latency-percentiles-over-time' in elb-logs-schedule.json
- removed task of 't1-27-timechart-by-status' in elb-logs-schedule.json
- removed task of 't1-29-bytes-per-client' in elb-logs-schedule.json
- removed task of 't1-32-traffic-per-lb' in elb-logs-schedule.json
- removed task of 't2-05-near-unique-two-key' in elb-logs-schedule.json
- removed task of 't2-06-three-key-expression' in elb-logs-schedule.json
- removed task of 't2-08-ninety-aggregates' in elb-logs-schedule.json
- removed task of 't2-13-regex-alternation' in elb-logs-schedule.json
- removed task of 't2-14-rex-extraction-topn' in elb-logs-schedule.json
- removed task of 't2-15-dedup-latest-per-key' in elb-logs-schedule.json
- removed task of 't1-06-5xx-rate' in test-schedule.json
- removed task of 't1-18-latency-errors-by-consumer' in test-schedule.json
- removed task of 't1-20-latency-percentiles-over-time' in test-schedule.json
- removed task of 't1-27-timechart-by-status' in test-schedule.json
- removed task of 't1-29-bytes-per-client' in test-schedule.json
- removed task of 't1-32-traffic-per-lb' in test-schedule.json
- removed task of 't2-05-near-unique-two-key' in test-schedule.json
- removed task of 't2-06-three-key-expression' in test-schedule.json
- removed task of 't2-08-ninety-aggregates' in test-schedule.json
- removed task of 't2-13-regex-alternation' in test-schedule.json
- removed task of 't2-14-rex-extraction-topn' in test-schedule.json
- removed task of 't2-15-dedup-latest-per-key' in test-schedule.json
- procedure 'append-no-conflicts-index-only' is the default: the upstream default was left out and a workload needs one
- workload_setup.json: the use_snapshot branch is left out, the corpus is always indexed (snapshots need a repository that Solr declares in the node's configuration (a backup repository), which a benchmark cannot set up; searchable snapshots have no Solr counterpart)
- the workload parameter index_name is renamed collection_name in the JSON and Markdown files
- the steps that delete, create and fill the collection take the workload parameter collection_name (default 'elb_logs')

## Notes

- Search operation bodies have been translated to Solr JSON Query DSL format.
- Configsets were auto-generated from OpenSearch mappings (review for production use).
- Corpora (dataset files) are unchanged and shared with the source workload.
- Operations with no Solr equivalent were skipped (listed above if any).

Re-running `convert-workload` with `--force` will overwrite this directory.
