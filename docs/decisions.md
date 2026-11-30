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
