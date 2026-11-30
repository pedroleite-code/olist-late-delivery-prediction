# Modeling decisions

Decisions for the late-delivery model of the Olist dataset. Each entry follows the form: decision, reason, impact. Every entry is committed before the results it governs, so the commit history shows the order. Premises that cannot be verified with the data are marked as **assumption**.

Decisions of the upstream analysis are cited as P1-D1 to P1-D26 and refer to [`docs/decisions.md` of `olist-logistics-analysis`, tag `v1.0`](https://github.com/pedroleite-code/olist-logistics-analysis/blob/v1.0/docs/decisions.md).

Last updated: 2026-11-30

## D1. Target: the late-delivery flag, predicted at purchase time

- **Decision:** the model is a binary classifier of `is_late`, as defined in P1-D9 (customer delivery date later than the estimated delivery date, comparing dates without time). The flag is read from the input file, never recalculated. The population is the delay scope of P1-D2 (`in_delay_scope`: delivered orders with a delivery date; 96,470 orders, of which 6,534 are late, 6.77%). Predictions are made at purchase time, so only information known at that moment can be a feature (defined in a later decision). The action the model supports is a proactive notice to the customer for the orders with the highest predicted risk; the share of orders notified is set in a later decision, before any model result. Prioritization by the operations team is a possible use and is not designed here.
- **Reason:** the upstream analysis found that, for 74.5% of the reviewed late orders, the review survey was created before the order was delivered (P1-D5), and late orders receive much lower scores. A notice sent before the delay addresses the missed promise directly, and a false positive costs one unnecessary message. An alternative target was considered and left out of this version: a regression of the actual delivery time (`actual_delivery_days`) to propose a more realistic delivery date. A promised date must hold for most orders, so it needs a high quantile of the delivery time, not a mean or a median (a median estimate is exceeded by about half of the deliveries by definition). The most recent months, the natural test period of a temporal split, are also truncated: long deliveries were still open at the data cutoff (P1-D10), which biases a duration target downward exactly in the test set.
- **Impact:** evaluation uses metrics for a rare class (precision, recall, PR-AUC and the confusion matrix); accuracy is not used alone. The 1,729 orders that were never delivered and were already past their estimated date at the cutoff are outside the population (P1-D10); they would be positives, and counting them would raise the late rate from 6.77% to 8.41%. This is stated as a limitation. The timing of the review survey is not decided by the model: sending the survey after the delivery event is a workflow rule outside this repository. The duration regression stays as a next step.

## D2. Input: the two processed tables of the upstream release v1.0, verified by hash

- **Decision:** the only input is `olist_processed_csv.zip`, attached to the release [`v1.0`](https://github.com/pedroleite-code/olist-logistics-analysis/releases/tag/v1.0) of `olist-logistics-analysis` (tag commit `20683e0`, P1-D26). The zip and the two CSVs it contains are stored in `data/raw/` (not versioned) and identified by their SHA-256 hashes:

  | File | Bytes | SHA-256 |
  | --- | --- | --- |
  | `olist_processed_csv.zip` | 18,290,809 | `398cd4d4551c94f0b9bb49e9689ab20e80b3fdbc28959ef6eb9f2582607d7dec` |
  | `orders.csv` | 25,451,992 | `4af71a1482f39e9fd3255fd887723c053107d1959fe8029fed31c24bfddfddbd` |
  | `order_items.csv` | 25,195,717 | `121b70eb57c6c84d6f66097df536ed26a40f422b96524b73f87ab3d21e222570` |

  Notebook 01 stops if any hash differs. Every column is read with an explicit type and the column list is checked (identifiers, ZIP prefixes and states as text; flags as nullable booleans; day counts as nullable integers), following P1-D15. The flags and day counts are read, never recalculated.
- **Reason:** the processed tables already carry the delay scope, the late flag, the promised time and the distance, all reconciled across SQL, pandas, Excel and Power BI in the upstream analysis. Rebuilding them from the raw Kaggle files would duplicate that pipeline and require PostgreSQL. A hash ties every result of this repository to one exact version of the input; the release asset can be replaced on GitHub without a new commit, so the release tag alone does not guarantee identical bytes. The zip hash was obtained from two independent downloads (Linux and Windows), both equal.
- **Impact:** the recount in notebook 01 matches the upstream decisions on 14 of 14 checks: 99,441 orders (`order_id` unique), 96,470 in the delay scope, 6,534 late (late rate 0.067731), 2,971 without a late flag (outside the scope), 481 scope orders without a distance, 112,650 item rows (key `order_id` + `order_item_id` unique), 110,189 item rows in scope, average promised and actual times 24.37 and 12.50 days, price R$ 13,220,248.93 and freight R$ 2,198,145.90 in scope. The data inherit the CC BY-NC-SA 4.0 license of the Olist dataset; any derived file published by this repository (for example a table of predicted risk) carries the same license.

## D3. Features: what is known at purchase time, one row per order

- **Decision:** the model uses thirteen features, built at order grain for the orders in the delay scope (D1). Item-level values are aggregated per order from `order_items.csv`; order-level values are read from `orders.csv`.

  | Feature | Type | Definition |
  | --- | --- | --- |
  | `promised_delivery_days` | integer | estimated date minus purchase date, read from the input (P1-D13) |
  | `distance_km` | float, can be missing | seller-to-customer distance of the farthest item, read from the input (P1-D14) |
  | `customer_state` | category | customer state |
  | `seller_state` | category | seller state of the main item |
  | `category` | category | product category of the main item (`unknown` kept as a category, P1-D6) |
| `purchase_weekday` | category | day of the week of `purchase_ts` (Monday to Sunday) |
  | `n_items` | integer | number of item rows |
  | `n_sellers` | integer | number of distinct sellers |
  | `total_price` | float | sum of `price` |
  | `total_freight` | float | sum of `freight_value` |
  | `freight_share` | float | `total_freight / (total_price + total_freight)`, a ratio of sums (P1-D4) |
  | `total_weight_g` | float, can be missing | sum of `product_weight_g`; missing if any item has no weight |
  | `total_volume_cm3` | float, can be missing | sum of length x height x width; missing if any item has no dimensions |

  The main item of an order is the item with the highest `price + freight_value`, ties broken by the lowest `order_item_id`. Missing values are kept as missing in this table; how each model handles them is set in the modeling decision.
- **Excluded columns and reason:**
  - Known only after purchase (leakage): `approved_ts`, `carrier_ts`, `delivered_ts`, `actual_delivery_days`, `delivery_delay_days`, the four `flag_*` date flags, `order_status`, `review_score`, and `is_late` itself. `in_delay_scope` defines the population and is not a feature.
  - `shipping_limit_ts` (the seller's deadline to hand the order to the carrier): it is set from the approval time, not the purchase time. In the delay scope, its time of day equals the approval time of day for 78.8% of the item rows (3.3% for the purchase time), the most common gaps to approval are whole days (6 days for 43,848 of 110,174 item rows with an approval time), and 126 item rows have a deadline before approval. Approval takes a median of about 21 minutes but more than 15 hours for a quarter of the item rows, so this column carries post-purchase information.
  - Purchase month (`purchase_month`) and raw dates (`purchase_ts`, `estimated_date`): with 20 months of data, each calendar month appears once or twice, so a month feature would learn single events (the monthly late rate ranges from 1.16% to 18.96%, P1 dashboard) and could not tell a seasonal pattern from a one-off disruption. The month is left out of the main model and tested only as a declared variant on the validation set (modeling decision). The weekday is kept: each weekday occurs on 89 to 93 distinct purchase days between September 2016 and October 2018, so it does not hinge on a single event. Raw dates are not features.
  - Identifiers, ZIP prefixes and cities (`order_id`, `customer_unique_id`, `product_id`, `seller_id`, `*_zip_code_prefix`, `*_city`): high cardinality; seller-level and customer-level history would need counts restricted to orders before each purchase. Left out of this version.
  - `has_distance`: redundant with a missing `distance_km`.
- **Reason:** the model must use only what the platform knows when the order is placed (D1). Every kept feature is a property of the basket, the route or the promise shown at checkout. The main-item rule gives one category and one seller state per order: in the delay scope, 780 orders have more than one category and 509 have sellers in more than one state (P1-D11), and an order's value is dominated by its most expensive item. Rates derived from the target (late rate by state or seller) are not features in this version; the late rate by customer state, computed on the training set only, is used as a reference model (decision on references).
- **Impact:** 96,470 rows and 13 features, one row per order in scope. Notebook 01 writes them to `data/processed/order_features.csv` (not versioned, regenerated by the notebook) with `order_id`, `purchase_ts` (for the temporal split), `purchase_month` (for the month variant only) and `is_late`. `distance_km` is missing for 481 orders (0.50%, P1-D14). `total_weight_g` and `total_volume_cm3` are missing for 16 orders, whose items include the 2 products without weight or dimensions (18 item rows); this closes the upstream not-investigated item 2. The main-item rule breaks a tie in 7,317 orders, mostly several units of the same product listed as separate items. Seller history and customer history stay as next steps. Attributing late deliveries to external events (weather, road works, strikes) needs external data joined by date and place; a calendar feature alone cannot identify the cause.

## D4. Temporal split: train, validation and test by purchase month, with a one-month gap

- **Decision:** the orders of the upstream monthly window (January 2017 to August 2018, P1-D10) are split by purchase month with a fixed rule: the last two months are the test set, the month before them is a gap, the two months before the gap are the validation set, the month before them is a second gap, and all earlier months are the training set. Orders in the gap months are not used. The model is fit on the training set only; every choice (model, settings, variants, threshold) is made on the validation set; the test set is scored once, after those choices are committed, and its result is reported whatever it is. The model is not refit on training plus validation before the test.

  | Set | Purchase months | Orders | Late | Late rate |
  | --- | --- | --- | --- | --- |
  | Train | Jan 2017 to Feb 2018 | 57,050 | 3,782 | 6.63% |
  | Gap | Mar 2018 | 7,003 | 1,328 | not used |
  | Validation | Apr 2018 to May 2018 | 13,547 | 749 | 5.53% |
  | Gap | Jun 2018 | 6,096 | 71 | not used |
  | Test | Jul 2018 to Aug 2018 | 12,507 | 601 | 4.81% |

  Minimum: at least 500 late orders in the validation set and in the test set. **Assumption:** the rule and the minimum were set after looking at the monthly order and late counts (already public in the upstream analysis) and before any model was fit.
- **Reason:** a model used at purchase time only knows the past, so a random split would let it learn from orders placed after the ones it is evaluated on. The label of an order is known only after delivery: without a gap, 3,852 training orders (1,506 of them late) would be delivered after the first day of the validation period, so the training set would use outcomes that were not yet known. With the one-month gap, 353 of 57,050 training orders are delivered after the validation period starts, and 28 of 13,547 validation orders after the test period starts. In the delay scope, 95.55% of orders are delivered within 30 days of purchase (47.25% of late orders), so one month covers most label delays without discarding more data. Two-month validation and test sets keep at least 500 late orders each. The months before January 2017 fail the upstream window criteria (P1-D10).
- **Impact:** 83,104 orders are used (57,050 + 13,547 + 12,507) out of the 96,203 orders in the window; 13,099 orders in the gap months and 267 orders before the window are left out. The late rate falls from 6.63% in training to 4.81% in test, so PR-AUC is always reported next to the prevalence of the same set (the PR-AUC of a model without skill equals the prevalence). A consequence of the fixed rule, not a choice: March 2018, the month with the highest late rate (18.96%), falls in the first gap, so the model is neither trained nor evaluated on it; this is stated as a limitation. Seasonal effects cannot be validated with this window: the validation and test months appear once in the training period (April to August 2017).
