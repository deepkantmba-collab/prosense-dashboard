# ProSense AI: how accurate is the model?

All data is synthetic or public. Every figure below is measured on a held-out test set of **1,000 people the model never saw in training** (stratified 80/20 split, seed 42; 4,000 train / 1,000 test; 67.1% of test people are labelled at risk).

## 1. Headline results

| Model | 5-fold CV AUC | Test AUC | Accuracy | Precision | Recall | F1 |
|---|---|---|---|---|---|---|
| **Random Forest** (primary) | 0.8968 ± 0.0051 | **0.9021** | 81.9% | 90.3% | 81.8% | 0.859 |
| HistGradientBoosting (challenger) | 0.8855 ± 0.0084 | 0.8934 | 81.6% | 90.0% | 81.7% | 0.856 |
| Logistic regression (baseline) | 0.8398 ± 0.0088 | 0.8343 | 77.8% | 88.0% | 77.5% | 0.824 |
| Majority class (baseline, always "at risk") | 0.500 | 0.500 | 67.1% | 67.1% | 100% | 0.803 |

Target set before training: **AUC at or above 0.85**. Both trained models clear it; the plain logistic baseline does not.

![Model comparison](accuracy_model_comparison.png)

**Why AUC and not accuracy alone.** Two-thirds of people are labelled at risk, so a model that always answers "at risk" is already 67.1% accurate. AUC (the chance the model scores a truly at-risk person above a healthy one) and the cross-validation spread are less fooled by that.

## 2. What the Random Forest got right and wrong

| | Predicted healthy | Predicted at risk |
|---|---|---|
| **Actually healthy** | 270 cleared correctly | 59 false alarms |
| **Actually at risk** | 122 missed | 549 caught |

- **Precision 90.3%** = 549 / (549 + 59): of the 608 alerts raised, about 9 in 10 were real.
- **Recall 81.8%** = 549 / (549 + 122): of the 671 truly at-risk people, about 4 in 5 were caught.

![Confusion matrix](accuracy_confusion_matrix.png)

A miss means someone struggling goes unnoticed, which is the failure ProSense AI exists to prevent. That is why the product treats the score as a prompt for a conversation, and a manager always decides.

## 3. The data-leak fix: accuracy before and after

The first run scored AUC 0.9479. An audit found that an outcome column (`attrition_risk`, which on its own scores AUC 0.80 against the label) had survived feature selection and let the model see part of the answer. We removed the outcome columns *before* selecting features and retrained.

| | Random Forest AUC | HistGradientBoosting AUC | Features |
|---|---|---|---|
| Before (leaked) | 0.9479 | 0.9376 | 7 |
| **After (honest)** | **0.9021** | **0.8934** | 6 |

![Leak fix before and after](accuracy_leak_fix_before_after.png)

## 4. Where does the accuracy come from?

The training table blends four public datasets whose at-risk rates are very different (see [Synthetic_Data.md](Synthetic_Data.md)). A model could score well just by recognising which dataset a row came from. We tested this:

| Check | AUC |
|---|---|
| Random Forest, all rows (headline) | 0.902 |
| **Source label alone, no behavioural features** | **0.846** |
| Random Forest inside IBM HR only (reliable) | 0.771 |
| Random Forest inside Mental Health in Tech only (reliable) | 0.832 |
| Random Forest inside Engagement Survey only (few healthy rows, not reliable) | 0.712 |
| Random Forest inside Burnout WFH only (1 healthy test row, not reliable) | 0.799 |

![Within-source accuracy](accuracy_within_source.png)

**Reading it honestly.** Part of the 0.90 is the source mix. Inside a single source the model scores about 0.77 to 0.83, which is still well above chance and above the 0.50 majority baseline, but lower than the headline. A real pilot on one organisation's data would look more like the within-source numbers.

## 5. What this does and does not show

- **Shows:** the method works end to end on this dataset, with a leak found and fixed, cross-validation that barely moves, and two simple baselines to beat.
- **Does not show:** that ProSense AI works on a real team. The label here is a rule applied to survey-style columns, not a verified human outcome, and the data is synthetic or public.
- **Next step:** a pilot on real, consented data, scored against real outcomes.
