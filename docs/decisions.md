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

## D5. References, models, variants and metrics

- **Decision:**
  - **References without a model**, scored like any model:
    - No skill: the PR-AUC of a random score equals the prevalence of the set, and notifying X% of orders at random gives precision equal to the prevalence and recall equal to X.
    - State rate: the score of an order is the late rate of its customer state in the training set; states with fewer than 100 training orders get the overall training rate (the 100-order minimum of P1-D12 and P1-D16).
  - **Baseline model:** logistic regression (`LogisticRegression`, default regularization `C=1.0`, `max_iter=1000`). Preprocessing is fit on the training set only, inside one pipeline: numeric features are imputed with the training median plus a missing-value indicator; `distance_km`, `total_price`, `total_freight`, `total_weight_g` and `total_volume_cm3` are log-transformed (`log1p`) because they are strongly right-skewed; all numeric features are standardized; categorical features are one-hot encoded, with categories unseen in training ignored.
  - **Stronger model:** histogram gradient boosting (`HistGradientBoostingClassifier`), with native handling of missing values and of categorical features (categories learned on the training set; a category unseen in training is treated as missing). Early stopping is off, because its internal holdout is a random sample, not a temporal one. Four settings are compared on the validation set: learning rate 0.05 or 0.1 crossed with 15 or 31 leaves per tree, 300 iterations, at least 50 orders per leaf, `random_state=42`. No other tuning.
  - **Variants, evaluated on the validation set only:**
    - Class weights: each model refit with `class_weight="balanced"`. The variant replaces the unweighted model only if its validation PR-AUC is higher by at least 0.01.
    - Purchase month: the stronger model refit with the calendar month of purchase (1 to 12) as an extra categorical feature (D3). Its validation PR-AUC is reported next to the main model; the month never enters the final model, whatever the result.
    - No resampling (no SMOTE or undersampling).
  - **Model selection:** the final model is the one with the highest validation PR-AUC. The stronger model is chosen over the logistic regression only if its PR-AUC is higher by at least 0.01; otherwise the simpler model is kept. The choice is committed before the test set is scored.
  - **Metrics:** PR-AUC (`average_precision_score`) next to the prevalence of the same set, ROC-AUC as a secondary metric, and, at the threshold of D6, precision, recall, the share of orders notified and the confusion matrix. Accuracy is not reported. On the test set, PR-AUC and the recall at the threshold get a 95% bootstrap interval (1,000 resamples of test orders, fixed seed). Scores are used as a ranking; they are not calibrated probabilities.
  - **Feature importance:** permutation importance of the final model on the validation set (10 repeats, scored by PR-AUC), on the 13 features of D3, so each one-hot or missing-value column counts with its original feature.
  - **Weekly diagnostic:** for each purchase week from March to August 2018 (the gap, validation and test months, all outside the training set), the observed late rate is plotted next to the average score of the final model. The two gap months (D4) are scored for this chart only and enter no metric. Training weeks are left out because scores on the data the model was fit on look better than they are. A week in which the observed rate rises well above the average score is a candidate external disruption; the chart does not identify the cause (D3).
- **Reason:** a model only adds value if it beats a rule anyone could compute, so the state rate is the bar, not zero. The upstream analysis found the delay to be geographic (P1-D12), which makes the state rate a demanding reference. The 0.01 margins prefer the simpler option when the difference is within the noise of a two-month validation set; they were set before any model was fit. A small, fixed grid keeps the number of choices made on the validation set low, so the validation result is only mildly optimistic, and the test set stays untouched. PR-AUC is used because the late class is 4.81% to 6.63% of the sets (D4) and the action targets the top of the ranking; ROC-AUC is dominated by the many on-time orders. Permutation importance measures the loss of PR-AUC when one feature is shuffled; impurity-based importance favors features with many values.
- **Impact:** every model result is written next to the two references. Notebook 02 runs the references, the two models, the four boosting settings, the two variants, the selection, the threshold (D6) and the importance on the validation set first; the test set is scored in a separate, last section, after the validation results and the model choice are committed.

## D6. Threshold by capacity: notify the 10% of orders with the highest score

- **Decision:** the operation sends a proactive notice to the X% of orders with the highest score, with X = 10%. **Assumption:** 10% is a capacity chosen for the illustration, not a number from the data; no cost of a notice or of a late delivery is available. The cutoff is the score at the 90th percentile of the final model on the validation set, and it is applied unchanged to the test set, where the share of orders above it is reported (it can differ from 10%, because the score distribution can shift over time). At this point, the validation and test results report precision, recall, the share notified and the confusion matrix.
  - **Sensitivity on the validation set:** precision, recall and notices per late order caught for X = 5%, 10%, 15% and 20%. For assumed cost ratios of a missed late order to an unnecessary notice of 5, 10 and 20 (assumptions, no source), the table shows which of these X has the lowest total cost (unnecessary notices + ratio x missed late orders). X stays at 10% whatever the table shows.
- **Reason:** the action is cheap and capacity-bound: a false positive costs one unnecessary message (D1), and the team or the messaging budget decides how many orders can be handled, not a cost ratio that the data cannot provide. With a prevalence of 4.81% to 6.63% (D4), notifying 10% of orders leaves room to reach most late orders while keeping the volume of messages bounded; a perfect ranking would reach a recall of 100% at a precision near the prevalence divided by 0.10. A cutoff fixed on the validation set mirrors operation, where each order is scored when it is placed and the week's ranking is not known in advance.
- **Impact:** the headline result of the model is its precision and recall at 10% on the test set, next to the same figures for the two references (random notices and the state rate at the same 10%). The sensitivity table (X = 5%, 10%, 15% and 20%) and the cost table are published in the README next to the headline result, so a reader can see how precision and recall change if the capacity is different; the cost table is labeled as based on assumptions.

## D7. Hyperparameter search inside the training set, as a robustness check of D5

- **Decision:** before the test set is touched, both model families are tuned with a time-series cross-validation that uses the training set only (D4), so the validation set is not spent on the search.
  - **Folds:** three expanding windows over the training months, each with the D4 structure (a one-month gap, then two evaluation months):

    | Fold | Fit on | Gap | Evaluate on | Evaluation orders | Late |
    | --- | --- | --- | --- | --- | --- |
    | 1 | Jan to May 2017 | Jun 2017 | Jul to Aug 2017 | 8,065 | 230 |
    | 2 | Jan to Aug 2017 | Sep 2017 | Oct to Nov 2017 | 11,766 | 1,091 |
    | 3 | Jan to Nov 2017 | Dec 2017 | Jan to Feb 2018 | 13,624 | 1,329 |

  - **Search spaces:** logistic regression with the D5 pipeline and `C` in {0.01, 0.03, 0.1, 0.3, 1, 3, 10} (7 settings); gradient boosting with the D5 settings and learning rate in {0.03, 0.05, 0.1}, leaves per tree in {7, 15, 31}, minimum orders per leaf in {50, 200} and L2 regularization in {0, 1} (36 settings). Every other parameter stays as in D5; no class weights (the D5 variants were rejected).
  - **Score:** the mean PR-AUC over the three folds; the fold-by-fold values are reported. In each family, the setting with the highest mean is the tuned model.
  - **Selection:** each tuned model is fit on the whole training set and scored once on the validation set. The D5 rule picks the final model between the two tuned models (gradient boosting only if its validation PR-AUC is higher by at least 0.01). The results of the fixed D5 settings stay reported next to the tuned ones.
  - **Assumption:** this decision was taken after the validation results of the D5 settings were seen (logistic regression 0.1389, best boosting setting 0.1324, month variant 0.0899). The search itself does not use the validation set; it adds two validation scorings, one per tuned model.
- **Reason:** the D5 grid had four boosting settings and one logistic setting, so a reader could ask whether the boosting lost only because it was under-tuned. A search on the validation set would answer that question with the same data that judges the answer, and with 749 late orders a large search would pick partly by chance. Cross-validation over earlier months tests whether a setting works across several periods, which is the property a model used over time needs. The fold structure repeats D4, so every fold respects the order of time and the delay before a label is known. Fold 1 has only 230 late orders and is the noisiest; the mean over three folds limits its weight.
- **Impact:** if the tuned boosting beats the tuned logistic regression by at least 0.01 on the validation set, it becomes the final model; otherwise the conclusion of D5 holds under a wider search. The final model, its validation results and the D6 cutoff are recorded in the next decision, before the test set is scored.

## D8. Final model before the test: logistic regression with C = 0.01

- **Decision:** the final model is the D5 logistic-regression pipeline with `C=0.01`, fit on the whole training set (January 2017 to February 2018). The D6 cutoff is 0.1217116410, the 90th percentile of its validation scores. On the test set (July and August 2018, scored once, D4), an order is notified when its score is at or above this cutoff. The two references are scored on the test set the same way: the state rate learned on the training set with its own validation cutoff (the 90th percentile of its validation scores), and the no-skill reference written from the test prevalence.
- **Reason:** results of the training-set search (D7), mean PR-AUC over three folds, best setting of each family: logistic regression with `C=0.01`, 0.1328 (folds 0.0407, 0.1284, 0.2293); gradient boosting with learning rate 0.03, 7 leaves, at least 50 orders per leaf and no L2 regularization, 0.1199 (folds 0.0376, 0.1181, 0.2041). The logistic regression is ahead in each fold. Scored once on the validation set (prevalence 0.0553), the tuned logistic regression reaches a PR-AUC of 0.1403 and the tuned boosting 0.1338, below the 0.01 margin of D5, so the logistic regression is kept. Validation results of every model (prevalence 0.0553; precision and recall at the 10% share notified):

  | Model | PR-AUC | ROC-AUC | Precision | Recall |
  | --- | --- | --- | --- | --- |
  | No skill (expected) | 0.0553 | 0.5000 | 0.0553 | 0.1000 |
  | State rate (13.05% notified, tied scores) | 0.0781 | 0.6046 | 0.0679 | 0.1602 |
  | Logistic, C=1 (D5) | 0.1389 | 0.7331 | 0.1793 | 0.3244 |
  | Logistic, C=1, balanced weights | 0.1396 | 0.7360 | 0.1756 | 0.3178 |
  | Boosting, best D5 setting (lr 0.05, 15 leaves) | 0.1324 | 0.7022 | 0.1535 | 0.2777 |
  | Boosting, same setting, balanced weights | 0.1272 | 0.7002 | 0.1542 | 0.2790 |
  | Boosting, same setting, plus purchase month | 0.0899 | 0.6074 | 0.1159 | 0.2096 |
  | Logistic, tuned C=0.01 (final) | 0.1403 | 0.7354 | 0.1815 | 0.3284 |
  | Boosting, tuned (lr 0.03, 7 leaves) | 0.1338 | 0.7119 | 0.1638 | 0.2964 |

  At the 10% share, the final model reaches 246 of the 749 late validation orders with 1,109 unnecessary notices. Other shares (validation): 5% gives precision 0.2050 and recall 0.1856; 15% gives 0.1521 and 0.4126; 20% gives 0.1351 and 0.4887. Under the assumed cost ratios of D6, the lowest-cost share is 5% for a ratio of 5, 15% for 10 and 20% for 20; the share stays at 10% (D6). Permutation importance (drop in validation PR-AUC): `promised_delivery_days` 0.0520, `distance_km` 0.0403, `customer_state` 0.0333, `total_freight` 0.0155, `n_items` 0.0094, `seller_state` 0.0067; the other features are below 0.002, and `category` is negative (-0.0030, standard deviation 0.0017), so its training-period pattern did not hold in the validation months.
- **Impact:** the result of D5 holds under the wider search: the boosting does not beat the logistic regression in any fold or on the validation set, and adding the purchase month lowers the boosting PR-AUC from 0.1324 to 0.0899. In both families the best setting is the simplest one tested (the lowest `C`; the lowest learning rate with the fewest leaves), which is consistent with a shift between the training and validation periods; it also means the optimum may lie outside the searched range. Widening the search now would be a second search chosen after seeing the first, so it is left as a next step, together with dropping `category` and a seller-history feature. The test section is written after this entry is committed.
