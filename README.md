# Small SML example

**Read this first. Load the whole folder before writing SML. Every common construct appears once.**

One model, `Retail Sales`, over three TPC-DS facts: `store_sales`, `store_returns`, `inventory`. SML version 1.8.
Comments in the files mark rules that the YAML does not show, and mistakes that `sml-cli validate` does not catch.

## Feature index

| Feature | File |
|---|---|
| Catalog | `catalog.yml` |
| Connection | `connections/Connection - TPCDS.yml` |
| Table dataset, derived `sql:` column, `dialects:` override | `datasets/customer.yml`, `datasets/date_dim.yml` |
| Query dataset (`sql:`), `qds_materialization` | `datasets/security_users.yml` |
| `immutable` reference table | `datasets/income_band.yml` |
| Time dimension, calculation group, `unique_name` versus `label` | `dimensions/Date Dimension.yml` |
| Multi-level hierarchy, compound key, secondary attributes, `custom_empty_member` | `dimensions/Product.yml` |
| Embedded relationships (dimension to dimension) | `dimensions/Customer Dimension.yml` |
| Snowflake relationship (one dimension, two tables) | `dimensions/Household Demographics.yml` |
| Many-to-many bridge (`m2m: true`) | `dimensions/Return Reasons Bridge.yml`, `dimensions/Return Reason.yml` |
| Degenerate dimension shared by two facts | `dimensions/Sales Ticket.yml` |
| Metrics: sum, count distinct, `unrelated_dimensions_handling` | `metrics/Store Sales Amount.yml`, `metrics/Store Distinct Customers.yml` |
| Semi-additive metric (end of period) | `metrics/Quantity On Hand EOP.yml` |
| Guarded ratio across two facts | `calculations/Return Rate Pct.yml` |
| Year to date, prior year, year-over-year growth | `calculations/Store Sales YTD.yml`, `calculations/Store Sales Prior Year.yml`, `calculations/Store Sales YoY Growth Pct.yml` |
| Row security by group | `row_security/Store Security.yml` |
| Fact joins, role play, row-security joins, metric folders | `models/Retail Sales.yml` |

## Not here, see [`sml-models-tutorials-example-full`](https://github.com/diannewood/sml-models-tutorials-example-full)

- **Models:** composite model, hidden model, perspectives, drillthroughs, aggregates, partitions, `dataset_properties`
- **Dimensions:** two hierarchies on one dimension, `default_member`, level aliases, metrics inside a dimension, `parallel_periods`, two-hop snowflake, slowly changing dimension pattern
- **Metrics:** percentile, `count_if`, statistical methods, semi-additive over a degenerate dimension
- **Datasets and security:** `incremental`, `alternate`, row security by user on an attribute

## Data quirks

TPC-DS is generated data. Net profit is negative overall, sales end in early 2003, return reason "reason 31"
exists twice under different keys, and brand names repeat across brand ids. These come from the data, not the model.

## Validate and deploy

```bash
sml-cli validate .
ATSCALE_API_URL=<base-url> ATSCALE_API_TOKEN=<token> sml-cli atscale-deploy .
```

Before deploying, replace `example_user` in `datasets/security_users.yml` (both `sql:` blocks) with a real engine
login. Row security applies immediately: a user whose groups have no row there gets NULL from every secured query.
The sample rows allow stores 1 and 2 only, so sales and returns cover those two stores. Inventory has no
store column and is not secured.
