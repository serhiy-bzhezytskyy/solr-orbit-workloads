# Workload Conversion Record

This workload was automatically converted from OpenSearch Benchmark format to
Solr Orbit format by `solrorbit.conversion.workload_converter`.

## Metadata

- **Source workload**: `noaa_semantic_search`
- **Converted at**: `2026-12-22T08:15:44Z`
- **Converter version**: solr.conversion.workload_converter v1.0

## Skipped Operations

- `create-normalization-processor-no-weights-search-pipeline`
- `bool-3-subqueries-sort-by-score-search-after (not translated: search_after is carried for plong, pdate and pfloat sort fields with non-negative values only)`
- `hybrid-query-3-subqueries-sort-by-score-search-after (not translated: search_after next to a hybrid query is not translated: Solr refuses a cursorMark with the combiner)`
- `hybrid-query-3-subqueries-sort-by-two-fields-search-after (not translated: search_after next to a hybrid query is not translated: Solr refuses a cursorMark with the combiner)`
- `put-settings`
- `put-settings`
- `put-settings`
- `create-normalization-processor-no-weights-search-pipeline`
- `create-normalization-processor-no-weights-search-pipeline`
- `create-normalization-processor-no-weights-search-pipeline`
- `create-normalization-processor-no-weights-search-pipeline`
- `bool-3-subqueries-sort-by-score-search-after (not translated: search_after is carried for plong, pdate and pfloat sort fields with non-negative values only)`
- `hybrid-query-3-subqueries-sort-by-score-search-after (not translated: search_after next to a hybrid query is not translated: Solr refuses a cursorMark with the combiner)`
- `hybrid-query-3-subqueries-sort-by-two-fields-search-after (not translated: search_after next to a hybrid query is not translated: Solr refuses a cursorMark with the combiner)`
- `create-normalization-processor-no-weights-search-pipeline`
- `hybrid-query-3-subqueries-sort-by-score-search-after (not translated: search_after next to a hybrid query is not translated: Solr refuses a cursorMark with the combiner)`
- `hybrid-query-3-subqueries-sort-by-two-fields-search-after (not translated: search_after next to a hybrid query is not translated: Solr refuses a cursorMark with the combiner)`
- `params/one_replica_no_concurrent_segment_search.json (not shipped: it sets concurrent_segment_search_enabled, which Solr has no counterpart for)`
- `params/one_replica_with_concurrent_segment_search.json (not shipped: it sets concurrent_segment_search_enabled, which Solr has no counterpart for)`
- `params/target_througput_no_concurrent_segment_search.json (not shipped: it sets concurrent_segment_search_enabled, which Solr has no counterpart for)`
- `params/target_througput_with_concurrent_segment_search copy.json (not shipped: it sets concurrent_segment_search_enabled, which Solr has no counterpart for)`

### Why they were left out

- operation type 'create-search-pipeline' has no Solr counterpart: `create-normalization-processor-no-weights-search-pipeline`
- it sets a cluster setting, in the workloads search.default_search_timeout (-1, none, unless the user gives one); Solr has no cluster-wide default, only a timeAllowed default per collection through the request handler's defaults, which can be set only once the collection exists: `put-settings`

## Conversion Issues

- test_procedures/semantic-search-common/check-status-add-resources-no-index.json: cannot parse as JSON fragment (Cannot parse as JSON after Jinja2 substitution: Expecting ',' delimiter: line 14 column 3 (char 318)); copied verbatim
- test_procedures/semantic-search-common/profiler-workflow.json: cannot parse as JSON fragment (Cannot parse as JSON after Jinja2 substitution: Expecting ',' delimiter: line 2 column 1 (char 11)); copied verbatim
- test_procedures/semantic-search-common/search-with-sort.json: cannot parse as JSON fragment (Cannot parse as JSON after Jinja2 substitution: Expecting ',' delimiter: line 2 column 1 (char 11)); copied verbatim
- create-collection: OpenSearch index settings dropped, Solr does not read them
- create-collection: OpenSearch index settings dropped, Solr does not read them
- create-collection: OpenSearch index settings dropped, Solr does not read them
- create-collection: OpenSearch index settings dropped, Solr does not read them
- semantic-search-common/check-status-add-resources-no-index.json: the check-cluster-health task written as in the shared parts
- semantic-search-common/check-status-add-resources-no-index.json: the optimize operation written as in the shared parts
- semantic-search-common/check-status-add-resources-no-index.json: the commit-after-force-merge task written as in the shared parts
- semantic-search-common/check-status-add-resources-no-index.json: the wait-until-merges-finish task written as in the shared parts
- semantic-search-common/create-index-ingest-docs.json: the check-cluster-health-before-index-creation task written as in the shared parts
- removed task of 'hybrid-query-3-subqueries-sort-by-score-search-after' in hybrid-search-complex-queries.json
- removed task of 'hybrid-query-3-subqueries-sort-by-two-fields-search-after' in hybrid-search-complex-queries.json
- removed task of 'create-normalization-processor-no-weights-search-pipeline' in check-status-add-resources-no-index.json
- removed task of 'bool-3-subqueries-sort-by-score-search-after' in search-with-sort.json
- removed task of 'hybrid-query-3-subqueries-sort-by-score-search-after' in search-with-sort.json
- removed task of 'hybrid-query-3-subqueries-sort-by-two-fields-search-after' in search-with-sort.json
- an aggregation next to a hybrid query is computed by Solr over every document that any of the queries matches; OpenSearch 3.10.0 computes it over a subset that depends on the size of the request (measured: 7,876 of 46,633 documents at size 100), so the buckets and values of the two engines are not equal
- geohash_grid is written as a heatmap facet (a 2-D matrix of counts, not a list of cells) with gridLevel equal to the precision: a point on the edge of a cell lands in the lower cell where OpenSearch puts it in the upper one, and Solr walks a prefix tree where OpenSearch aggregates doc values, so the work is of a different kind
- the search pipeline's normalization-processor (min_max, arithmetic_mean) is written as Solr's rrf combiner (rank_constant 60): Solr's combiner takes rrf only, so the fused order of a hybrid query is not the one the min_max pipeline gives
- the steps that delete, create and fill the collection take the workload parameter collection_name (default 'weather-data-2016')

## Notes

- Search operation bodies have been translated to Solr JSON Query DSL format.
- Configsets were auto-generated from OpenSearch mappings (review for production use).
- Corpora (dataset files) are unchanged and shared with the source workload.
- Operations with no Solr equivalent were skipped (listed above if any).

Re-running `convert-workload` with `--force` will overwrite this directory.
