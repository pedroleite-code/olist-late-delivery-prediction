# Olist Late Delivery Prediction

Can an e-commerce platform tell, at the moment an order is placed, which orders will arrive late, so it can warn those customers before the delay? A late-delivery classifier for 96,470 delivered Olist orders, built with scikit-learn on the processed tables of the [`olist-logistics-analysis`](https://github.com/pedroleite-code/olist-logistics-analysis) project, with every modeling rule committed before the result it governs.

**Main result:** on the two test months (July and August 2018), the model does not find late orders reliably. Its PR-AUC is 0.0651 against a prevalence of 0.0481 (a random score scores the prevalence). The notification cutoff, calibrated on the validation months to notify 10% of orders, notified 20.64% of the test orders and reached 22.63% of the late ones (95% interval 19.44% to 26.21%). Random notices sent to 20.64% of orders reach 20.64% of the late ones on average, a value inside that interval. The same model beat both references on the validation months (PR-AUC 0.1403), so the drop between periods is the central result, and the method and the diagnosis of that drop are what this repository shows.

![Observed late rate and average model score by purchase week, March to August 2018](docs/images/weekly_observed_vs_score.png)

## Business problem

Which orders carry the highest risk of arriving after the promised date, judged only with what is known when the order is placed?

The upstream analysis found that reviewed late orders average 2.27 out of 5 against 4.29 for the others, and that for 74.5% of the reviewed late orders the review survey was created before the order arrived; whether those reviews were also answered before delivery was not checked ([P1-D5](https://github.com/pedroleite-code/olist-logistics-analysis/blob/v1.0/docs/decisions.md)). The action this model supports is a proactive notice to the customers of the orders with the highest predicted risk. A false positive costs one unnecessary message (D1). Prioritization by the operations team is a possible use and is not designed here. Sending the review survey after the delivery event is a workflow rule, not a model output.

## Data

- **Input:** the two processed tables (`orders.csv`, `order_items.csv`) attached to the [`v1.0` release of `olist-logistics-analysis`](https://github.com/pedroleite-code/olist-logistics-analysis/releases/tag/v1.0) as `olist_processed_csv.zip`, identified by SHA-256 hashes recorded in D2. Notebook 01 stops if a single byte differs.
- **Original source:** [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) (Kaggle, `olistbr/brazilian-ecommerce`).
- **License:** [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) (non-commercial use, attribution, share alike).
- **Not included:** input and processed files are not in this repository (size and license). See [How to reproduce](#how-to-reproduce).

**Scope and definitions** (all decisions are in [`docs/decisions.md`](docs/decisions.md)):

- Decisions of this repository are cited as D1 to D9. Decisions of the upstream analysis are cited as P1-D1 to P1-D26 and refer to [its `docs/decisions.md` at tag `v1.0`](https://github.com/pedroleite-code/olist-logistics-analysis/blob/v1.0/docs/decisions.md).
- **Population:** delivered orders with a delivery date, 96,470 orders, of which 6,534 are late (6.77%) (D1, P1-D2).
- **Target:** `is_late`, delivered after the estimated date, comparing calendar dates (P1-D9). The flag is read from the input, never recalculated.
- **Recount:** the input matches the upstream decisions on 14 of 14 checks (D2, notebook 01, section 4).

**Data limitations:**

- The 1,729 orders never delivered and already past their estimated date at the data cutoff are outside the population; counted as late, they would raise the late rate from 6.77% to 8.41% (D1, P1-D10).
- `distance_km` is a straight line between ZIP prefix centroids and is missing for 481 orders (0.50%); weight and volume are missing for 16 orders (D3, P1-D14).
- March 2018, the month with the highest late rate (18.96%), falls in a gap month of the split and is neither used for training nor for evaluation (D4).

## Approach

```
Release v1.0 of olist-logistics-analysis (zip, verified by SHA-256)
  ─► notebook 01: recount, 13 features known at purchase time ─► order_features.csv
  ─► notebook 02: temporal split, references, models, search, threshold ─► test scored once
                                                                         ─► test_risk_scores.csv (release asset)
```

| Step | What was done | Decision |
| --- | --- | --- |
| Target | `is_late` at purchase time; action is a proactive notice | D1 |
| Input | Release zip and CSVs verified by hash; 14 of 14 recount checks | D2 |
| Features | 13 features at order grain: promised delivery days, distance, customer state, seller state and category of the main item, purchase weekday, number of items and sellers, price, freight, freight share, weight, volume. Columns known only after purchase are excluded, including `shipping_limit_ts`, which is set from the approval time | D3 |
| Split | By purchase month with a one-month gap between sets (table below) | D4 |
| Models | Two references without a model, logistic regression, histogram gradient boosting, class-weight and purchase-month variants, selection rule with a 0.01 PR-AUC margin | D5 |
| Threshold | Notify the 10% of orders with the highest score (**assumption**, no cost data); cutoff at the 90th percentile of validation scores | D6 |
| Search | Time-series cross-validation inside the training set, 3 folds, 7 logistic and 36 boosting settings | D7 |
| Final model | Logistic regression with `C=0.01`, cutoff 0.1217116410, committed before the test | D8 |
| Risk file | Test orders with their score and two cutoff options, no outcome column, for a separate notification workflow | D9 |

| Set | Purchase months | Orders | Late | Late rate |
| --- | --- | --- | --- | --- |
| Train | Jan 2017 to Feb 2018 | 57,050 | 3,782 | 6.63% |
| Gap | Mar 2018 | 7,003 | 1,328 | not used |
| Validation | Apr 2018 to May 2018 | 13,547 | 749 | 5.53% |
| Gap | Jun 2018 | 6,096 | 71 | not used |
| Test | Jul 2018 to Aug 2018 | 12,507 | 601 | 4.81% |

The gaps exist because a label is known only after delivery: without the first gap, 3,852 training orders (1,506 of them late) would be delivered after the validation period starts (D4).

**References.** A model is compared with two rules anyone could compute: no skill (a random score; its PR-AUC equals the prevalence of the set) and the state rate (the late rate of the customer's state in the training set). PR-AUC is always shown next to the prevalence of the same set, because the late rate falls from 6.63% in training to 4.81% in test. Accuracy is not reported (D5).

**Order of decisions and results.** Every decision that governs a model result (D1, D3 to D8) was committed before that result, so the commit history shows the order; D2 and D3 share their commits with the input recount and the feature checks they define. D9 was written and committed after the test and governs no metric, only the content of the risk file.

| Decision | Commit | Results it governs, committed in |
| --- | --- | --- |
| D1 target | `0836636` | all |
| D2 input | `225e08b` | `225e08b` (recount in the same commit, expected values copied from the upstream decisions) |
| D3 features | `c805b2b` | `c805b2b` (feature build and checks) |
| D4 split | `3b58501` | `9c26081` and later |
| D5 models, D6 threshold | `5ca01d2` | `9c26081`, `e196447` |
| D7 search | `e196447` | `110143a` |
| D8 final model | `110143a` | `0383c7e` (test) |
| D9 risk file | `f8715d9`, timing stated in `5a36dfb` | none |

D7 was decided after the validation results of the D5 settings were seen; the search uses only the training set and adds two validation scorings (D7, marked as an assumption there).

### Repository structure

```
├── data/raw/             input zip and CSVs from the upstream release (not versioned)
├── data/processed/       order_features.csv and test_risk_scores.csv (not versioned, written by the notebooks)
├── notebooks/
│   ├── 01_data_and_features.ipynb   hash check, recount, features
│   └── 02_modeling.ipynb            split, references, models, search, test, risk file
├── docs/
│   ├── decisions.md                 D1 to D9
│   └── images/                      weekly diagnostic chart
├── .claude/agents/code-reviewer.md  review instructions used with an AI assistant
├── requirements.txt
└── LICENSE
```

### Validation of the pipeline

- Notebook 01 checks the three input hashes, recounts 14 control totals against the upstream decisions (14 PASS) and checks the feature table against 11 expected values (11 PASS), with expected values written before each check.
- Notebook 02 asserts the set sizes of D4 and D7 before fitting, and the size of the risk file before writing it.
- Both notebooks have sequential execution counts and no error outputs after Restart and Run All.

**Use of AI assistance.** The work was done with an AI assistant guided by instruction files: `.claude/agents/code-reviewer.md` in this repository (leakage, temporal split, rare-class metrics, repository hygiene) and the `readme-writer` file of the [upstream repository](https://github.com/pedroleite-code/olist-logistics-analysis/tree/v1.0/.claude/agents), used for this README. The author ran every notebook and made every commit.

## Key findings

All figures below come from the saved outputs of `notebooks/02_modeling.ipynb` and from `docs/decisions.md`; the table of sources is at the end of this section.

**1. On the test months, the model is close to random notices at its operating point.** PR-AUC is 0.0651 (95% bootstrap interval 0.0553 to 0.0802) against a prevalence of 0.0481; the state rate reaches 0.0521. At the fixed cutoff, the model notified 20.64% of test orders with precision 5.27% and recall 22.63% (interval 19.44% to 26.21%). Random notices sent to the same 20.64% of orders reach 20.64% of the late ones on average (D5), which is inside the recall interval. *Recommendation:* do not use these scores to send notices to customers. The risk file published with this repository serves to demonstrate a notification workflow, not a reliable risk model (D9).

| Test set (prevalence 0.0481) | PR-AUC | ROC-AUC | Share notified | Precision | Recall |
| --- | --- | --- | --- | --- | --- |
| No skill (expected, at 10%) | 0.0481 | 0.5000 | 10.00% | 4.81% | 10.00% |
| State rate (its own validation cutoff) | 0.0521 | 0.5071 | 12.58% | 4.70% | 12.31% |
| Logistic regression, `C=0.01` (final) | 0.0651 | 0.5380 | 20.64% | 5.27% | 22.63% |

The final model notified 2,581 test orders: 136 late and 2,445 on time; 465 late orders were not notified.

**2. The cutoff calibrated to notify 10% on validation notified 20.64% on test: the score distribution shifted between periods.** Over the same months, the median promised delivery time fell from 25 days in training to 23 in validation and 17 in test, and the late rate fell from 6.63% to 5.53% and 4.81%. The promised delivery time is the most important feature on the validation set (permutation importance 0.0520, ahead of distance 0.0403 and customer state 0.0333). The analysis does not decompose the score shift into its causes. *Recommendation:* recompute the cutoff for each period instead of fixing it once. The risk file carries a weekly score percentile for that reason (D9), and the share of orders notified each week is the first number to monitor.

**3. A good validation result did not carry over to the next period.** On the validation months (prevalence 0.0553), the final model reached a PR-AUC of 0.1403 against 0.0781 for the state rate. Notifying 10% of orders, it reached 246 of the 749 late orders (recall 32.84%, precision 18.15%), with 1,109 unnecessary notices. The test result above came after this. *Recommendation:* judge a delivery-risk model on several consecutive periods, retrain it often, and track it with a weekly diagnostic like the chart above before acting on its scores.

**4. The simpler model won, and adding the calendar month made the stronger one worse.** In the search inside the training set, the best logistic regression (`C=0.01`, mean PR-AUC 0.1328) beat the best gradient boosting (learning rate 0.03, 7 leaves, 0.1199) in each of the 3 folds, and on validation the tuned models scored 0.1403 and 0.1338, below the 0.01 margin that would have chosen the boosting. Adding the purchase month lowered the boosting from 0.1324 to 0.0899. In both families the best setting was the simplest one tested, so the optimum may lie outside the searched range (D8). *Recommendation:* keep the simple model and leave the calendar month out until more years of data are available (each month appears once or twice in 20 months, D3).

<details>
<summary>Notice share: sensitivity and cost (validation set)</summary>

D6 fixes the share notified at 10% as an **assumption**. The tables show what other shares would give on the validation set (final model, prevalence 0.0553). They were not computed on the test set.

| Share notified | Precision | Recall | Late caught | Unnecessary notices | Notices per late order caught |
| --- | --- | --- | --- | --- | --- |
| 5% | 20.50% | 18.56% | 139 | 539 | 4.8777 |
| 10% (D6) | 18.15% | 32.84% | 246 | 1,109 | 5.5081 |
| 15% | 15.21% | 41.26% | 309 | 1,723 | 6.5761 |
| 20% | 13.51% | 48.87% | 366 | 2,344 | 7.4044 |

Total cost = unnecessary notices + ratio x missed late orders. The ratios of 5, 10 and 20 (cost of a missed late order over the cost of an unnecessary notice) are **assumptions** with no source; the lowest cost in each column is in bold.

| Share notified | Ratio 5 | Ratio 10 | Ratio 20 |
| --- | --- | --- | --- |
| 5% | **3,589** | 6,639 | 12,739 |
| 10% | 3,624 | 6,139 | 11,169 |
| 15% | 3,923 | **6,123** | 10,523 |
| 20% | 4,259 | 6,174 | **10,004** |

The share stays at 10% whatever the table shows (D6).

</details>

<details>
<summary>All validation results</summary>

Prevalence 0.0553; precision and recall at a 10% share notified (D8).

| Model | PR-AUC | ROC-AUC | Precision | Recall |
| --- | --- | --- | --- | --- |
| No skill (expected) | 0.0553 | 0.5000 | 0.0553 | 0.1000 |
| State rate (13.05% notified, tied scores) | 0.0781 | 0.6046 | 0.0679 | 0.1602 |
| Logistic, `C=1` (D5) | 0.1389 | 0.7331 | 0.1793 | 0.3244 |
| Logistic, `C=1`, balanced weights | 0.1396 | 0.7360 | 0.1756 | 0.3178 |
| Boosting, best D5 setting (lr 0.05, 15 leaves) | 0.1324 | 0.7022 | 0.1535 | 0.2777 |
| Boosting, same setting, balanced weights | 0.1272 | 0.7002 | 0.1542 | 0.2790 |
| Boosting, same setting, plus purchase month | 0.0899 | 0.6074 | 0.1159 | 0.2096 |
| Logistic, tuned `C=0.01` (final) | 0.1403 | 0.7354 | 0.1815 | 0.3284 |
| Boosting, tuned (lr 0.03, 7 leaves) | 0.1338 | 0.7119 | 0.1638 | 0.2964 |

Class weights were not adopted: neither variant beat its unweighted model by the 0.01 margin of D5. Permutation importance of the final model, `category` included, is in notebook 02, section 14; `category` has a negative importance (-0.0030), so its training-period pattern did not hold in the validation months (D8).

</details>

<details>
<summary>Sources of the numbers</summary>

A decision number names the decision that defines the metric or the rule; the value is in the notebook section named next to it.

| Number | Source |
| --- | --- |
| 96,470 orders, 6,534 late, 6.77% | D1; notebook 01, section 4 |
| 14 of 14 and 11 of 11 checks | D2, D3; notebook 01, sections 4 and 5.4 |
| 1,729 orders, 8.41% | D1 (P1-D10) |
| 481 and 16 missing values | D3; notebook 01, section 5.4 |
| 18.96% in March 2018 | D4; notebook 02, section 3 |
| Set sizes and late rates | D4; notebook 02, section 3 |
| 3,852 and 1,506 orders without a gap | D4 |
| 2.27, 4.29 and 74.5% | P1-D5 |
| Test table, 2,581, 136, 2,445, 465 | D8; notebook 02, section 15 |
| Bootstrap intervals | D5; notebook 02, section 16 |
| Random recall equals the share notified | D5 (no-skill reference) |
| Median promised days 25, 23, 17 | D9; notebook 02, section 18 |
| Permutation importance 0.0520, 0.0403, 0.0333, -0.0030 | D8; notebook 02, section 14 |
| Validation results, 246, 749, 1,109 | D8; notebook 02, sections 5 to 8 and 13 |
| Search means 0.1328 and 0.1199 | D7, D8; notebook 02, section 12 |
| Sensitivity and cost tables | D6, D8; notebook 02, section 14 |
| Weekly rates and scores | D5; notebook 02, section 17 |
| Risk file: 12,507 rows, 2,581 and 1,255 orders | D9; notebook 02, section 18 |

</details>

### Weekly diagnostic (descriptive)

The chart at the top shows, for each complete purchase week from March to August 2018, the observed late rate next to the average score of the final model. None of these weeks was used for training, and the gap weeks (shaded) enter no metric (D5). Scores are a ranking, not calibrated probabilities, so the chart is read for movements, not for the distance between the two lines.

Two periods stand out. In the weeks of 5 and 12 March 2018 (a gap month), the observed rate was 24.78% and 21.09% while the average score stayed at 7.74% and 7.36%. In the week of 14 May 2018 (validation), the observed rate was 12.13% against an average score of 7.58%. A rise of this kind, which the score does not follow, is a candidate external disruption; the data in this repository cannot identify the cause (D3). In every test week, the average score is above the observed rate.

## Screenshots

The weekly diagnostic above is the only chart. All tables are printed in the saved outputs of [`notebooks/02_modeling.ipynb`](notebooks/02_modeling.ipynb).

## How to reproduce

**Prerequisites:** Python 3.15 (the notebooks were run with 3.15.2) and VS Code with the Python and Jupyter extensions. No database is needed.

1. **Get the input.** Download `olist_processed_csv.zip` (18,290,809 bytes) from the [`v1.0` release of `olist-logistics-analysis`](https://github.com/pedroleite-code/olist-logistics-analysis/releases/tag/v1.0), put it in `data/raw/` and extract `orders.csv` and `order_items.csv` into the same folder. Notebook 01 checks the SHA-256 of all three files against D2.
2. **Set up Python.**
   ```
   python -m venv .venv
   .venv\Scripts\activate
   pip install -r requirements.txt
   ```
   On macOS or Linux, activate with `source .venv/bin/activate`. `requirements.txt` was frozen on Windows.
3. **Run the notebooks in order**, each with Restart and Run All on the `.venv` kernel:
   1. `notebooks/01_data_and_features.ipynb`: checks the input and writes `data/processed/order_features.csv`.
   2. `notebooks/02_modeling.ipynb`: fits and evaluates the models and writes `data/processed/test_risk_scores.csv`. The search in section 12 takes a few minutes.

**Risk file without running anything.** `test_risk_scores.csv` is attached to the [`v1.0` release of this repository](https://github.com/pedroleite-code/olist-late-delivery-prediction/releases/tag/v1.0): 12,507 test orders with `order_id`, `purchase_ts`, `purchase_week`, `customer_state`, `risk_score`, `notified_fixed_cutoff` (2,581 orders) and `weekly_risk_percentile` (1,255 orders above 0.9). It has no late flag (D9).

## Limitations and next steps

**Limitations**

- One test period of two months. The result could differ in another period, in either direction.
- Historical, observational data: feature importance shows association with the score, not causes of delay.
- The validation result is mildly optimistic: several choices were made on the validation set, and D7 was decided after seeing the D5 validation results (D5, D7).
- The best search settings sit at the edge of the searched range (D8).
- Orders never delivered are outside the population (D1), and March 2018 is in a gap month (D4).
- Scores are not calibrated probabilities; they are used only as a ranking (D5).
- The weekly diagnostic flags candidate disruptions without verifying their causes.

**Next steps (planned)**

- Retrain often and monitor the weekly chart and the share notified; recompute the capacity cutoff for each period.
- Add a feature for the promised time relative to the recent pattern of the same route, and seller history counted only from orders placed before each purchase.
- Widen the hyperparameter search beyond the current edges, and test the model without `category`.
- Predict the delivery time itself with a quantile regression, to propose a promise that holds for most orders (D1).
- Join external data by date and place (weather, road works, strikes) to test the disruptions flagged by the weekly chart.

## License

- **Code** (the code in the notebooks, agent instruction files): [MIT License](LICENSE).
- **Data and data-derived content** (the saved outputs of the notebooks, the chart, `test_risk_scores.csv` in the release, and the figures reported in this README and in `docs/decisions.md`): [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/), the license of the source data, with attribution to Olist.

## Author and contact

Pedro Leite de Souza

- LinkedIn: [linkedin.com/in/pedroleitedesouza1004](https://www.linkedin.com/in/pedroleitedesouza1004/)
- GitHub: [github.com/pedroleite-code](https://github.com/pedroleite-code)
