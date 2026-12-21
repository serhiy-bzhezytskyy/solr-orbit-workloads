# Workload Conversion Record

This workload was automatically converted from OpenSearch Benchmark format to
Solr Orbit format by `solrorbit.conversion.workload_converter`.

## Metadata

- **Source workload**: `tpch_sf_100`
- **Converted at**: `2026-12-21T17:22:29Z`
- **Converter version**: solr.conversion.workload_converter v1.0

## Skipped Operations

- `flush-all`
- `q01-pricing-summary`
- `q02-minimum-cost-supplier`
- `q03-shipping-priority`
- `q04-order-priority-checking`
- `q05-local-supplier-volume`
- `q06-forecasting-revenue-change`
- `q07-volume-shipping`
- `q08-national-market-share`
- `q09-product-type-profit-measure`
- `q10-returned-item-reporting`
- `q11-important-stock-identification`
- `q12-shipping-modes-and-order-priority`
- `q13-customer-distribution`
- `q14-promotion-effect`
- `q15-top-supplier`
- `q16-parts-supplier-relationship`
- `q17-small-quantity-order-revenue`
- `q18-large-volume-customer`
- `q19-discounted-revenue`
- `q20-potential-part-promotion`
- `q21-suppliers-who-kept-orders-waiting`
- `q22-global-sales-opportunity`
- `put-settings`
- `put-settings`
- `flush-all`
- `q01-pricing-summary`
- `q02-minimum-cost-supplier`
- `q03-shipping-priority`
- `q04-order-priority-checking`
- `q05-local-supplier-volume`
- `q06-forecasting-revenue-change`
- `q07-volume-shipping`
- `q08-national-market-share`
- `q09-product-type-profit-measure`
- `q10-returned-item-reporting`
- `q11-important-stock-identification`
- `q12-shipping-modes-and-order-priority`
- `q13-customer-distribution`
- `q14-promotion-effect`
- `q15-top-supplier`
- `q16-parts-supplier-relationship`
- `q17-small-quantity-order-revenue`
- `q18-large-volume-customer`
- `q19-discounted-revenue`
- `q20-potential-part-promotion`
- `q21-suppliers-who-kept-orders-waiting`
- `q22-global-sales-opportunity`
- `put-settings`
- `q01-pricing-summary`
- `q02-minimum-cost-supplier`
- `q03-shipping-priority`
- `q04-order-priority-checking`
- `q05-local-supplier-volume`
- `q06-forecasting-revenue-change`
- `q07-volume-shipping`
- `q08-national-market-share`
- `q09-product-type-profit-measure`
- `q10-returned-item-reporting`
- `q11-important-stock-identification`
- `q12-shipping-modes-and-order-priority`
- `q13-customer-distribution`
- `q14-promotion-effect`
- `q15-top-supplier`
- `q16-parts-supplier-relationship`
- `q17-small-quantity-order-revenue`
- `q18-large-volume-customer`
- `q19-discounted-revenue`
- `q20-potential-part-promotion`
- `q21-suppliers-who-kept-orders-waiting`
- `q22-global-sales-opportunity`

### Why they were left out

- it flushes every index (/_flush), a path Solr does not have, since a commit is per collection; the converter writes a commit of each collection after the bulk operation: `flush-all`
- it is a search in PPL, the piped query language of OpenSearch's SQL plugin (/_plugins/_ppl), which Solr does not have; the nearest Solr form is its SQL handler (/sql, another language, a module to enable) and needs a translation per query; its statement in Solr's SQL was tried and refused: the function 'date_sub' in a condition has no form in Solr's SQL here: `q01-pricing-summary`
- it is a search in PPL, the piped query language of OpenSearch's SQL plugin (/_plugins/_ppl), which Solr does not have; the nearest Solr form is its SQL handler (/sql, another language, a module to enable) and needs a translation per query; its statement in Solr's SQL was tried and refused: the PPL command 'join' has no form in Solr's SQL here: `q02-minimum-cost-supplier`, `q03-shipping-priority`, `q05-local-supplier-volume` and 14 more
- it is a search in PPL, the piped query language of OpenSearch's SQL plugin (/_plugins/_ppl), which Solr does not have; the nearest Solr form is its SQL handler (/sql, another language, a module to enable) and needs a translation per query; its statement in Solr's SQL was tried and refused: the function 'date' in a condition has no form in Solr's SQL here: `q04-order-priority-checking`
- it is a search in PPL, the piped query language of OpenSearch's SQL plugin (/_plugins/_ppl), which Solr does not have; the nearest Solr form is its SQL handler (/sql, another language, a module to enable) and needs a translation per query; its statement in Solr's SQL was tried and refused: cannot read ' .06 - 0.01 and .06 ' of the PPL query: `q06-forecasting-revenue-change`
- it is a search in PPL, the piped query language of OpenSearch's SQL plugin (/_plugins/_ppl), which Solr does not have; the nearest Solr form is its SQL handler (/sql, another language, a module to enable) and needs a translation per query; its statement in Solr's SQL was tried and refused: the PPL command 'left' has no form in Solr's SQL here: `q13-customer-distribution`
- it is a search in PPL, the piped query language of OpenSearch's SQL plugin (/_plugins/_ppl), which Solr does not have; the nearest Solr form is its SQL handler (/sql, another language, a module to enable) and needs a translation per query; its statement in Solr's SQL was tried and refused: the function 'substring' in a condition has no form in Solr's SQL here: `q22-global-sales-opportunity`
- it sets a cluster setting, in the workloads search.default_search_timeout (-1, none, unless the user gives one); Solr has no cluster-wide default, only a timeAllowed default per collection through the request handler's defaults, which can be set only once the collection exists: `put-settings`

## Conversion Issues

- test_procedures/default.json: cannot parse as JSON fragment (Cannot parse as JSON after Jinja2 substitution: Expecting ',' delimiter: line 8 column 5 (char 237)); copied verbatim
- create-collection: OpenSearch index settings dropped, Solr does not read them
- create-collection: OpenSearch index settings dropped, Solr does not read them
- check_cluster_health.json: check-cluster-health reads the cluster state and does not wait for a status: a Solr collection creation has returned when it is read
- optimize.json: the force-merge part is an optimize alone: Solr's optimize returns when the merge is done, so the refresh and the wait for merges that follow it upstream are left out
- removed task of 'flush-all' in default.json
- removed inline task of type 'put-settings' in mustang-settings.json
- removed task of 'q01-pricing-summary' in tpch-schedule.json
- removed task of 'q02-minimum-cost-supplier' in tpch-schedule.json
- removed task of 'q03-shipping-priority' in tpch-schedule.json
- removed task of 'q04-order-priority-checking' in tpch-schedule.json
- removed task of 'q05-local-supplier-volume' in tpch-schedule.json
- removed task of 'q06-forecasting-revenue-change' in tpch-schedule.json
- removed task of 'q07-volume-shipping' in tpch-schedule.json
- removed task of 'q08-national-market-share' in tpch-schedule.json
- removed task of 'q09-product-type-profit-measure' in tpch-schedule.json
- removed task of 'q10-returned-item-reporting' in tpch-schedule.json
- removed task of 'q11-important-stock-identification' in tpch-schedule.json
- removed task of 'q12-shipping-modes-and-order-priority' in tpch-schedule.json
- removed task of 'q13-customer-distribution' in tpch-schedule.json
- removed task of 'q14-promotion-effect' in tpch-schedule.json
- removed task of 'q15-top-supplier' in tpch-schedule.json
- removed task of 'q16-parts-supplier-relationship' in tpch-schedule.json
- removed task of 'q17-small-quantity-order-revenue' in tpch-schedule.json
- removed task of 'q18-large-volume-customer' in tpch-schedule.json
- removed task of 'q19-discounted-revenue' in tpch-schedule.json
- removed task of 'q20-potential-part-promotion' in tpch-schedule.json
- removed task of 'q21-suppliers-who-kept-orders-waiting' in tpch-schedule.json
- removed task of 'q22-global-sales-opportunity' in tpch-schedule.json
- removed procedure 'tpch_sf_100-query-only': every task of ppl/mustang-settings.json was left out
- removed the collect of ppl/tpch-schedule.json from the procedures that keep other tasks: every task of it was left out
- removed the collect of ppl/mustang-settings.json from the procedures that keep other tasks: every task of it was left out
- workload_setup.json: the use_snapshot branch is left out, the corpus is always indexed (snapshots need a repository that Solr declares in the node's configuration (a backup repository), which a benchmark cannot set up; searchable snapshots have no Solr counterpart)
- the workload parameter index_name is renamed collection_name in the JSON and Markdown files
- the collections take the workload parameter collection_prefix (default empty), config sets included

## Notes

- Search operation bodies have been translated to Solr JSON Query DSL format.
- Configsets were auto-generated from OpenSearch mappings (review for production use).
- Corpora (dataset files) are unchanged and shared with the source workload.
- Operations with no Solr equivalent were skipped (listed above if any).

Re-running `convert-workload` with `--force` will overwrite this directory.
