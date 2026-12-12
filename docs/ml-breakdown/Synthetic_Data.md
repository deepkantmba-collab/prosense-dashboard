# ProSense AI: the synthetic data, what is in it and why

All data in the demo is synthetic or public. The people on the dashboard (including "Arjun") are fictional. No company system is connected.

## 1. The training table

**5,000 rows × 29 columns, one row per person, 0 missing values.** It blends four public datasets into one harmonised table:

| Source dataset | Rows | At-risk share |
|---|---|---|
| IBM HR Analytics (attrition) | 1,575 | 36% |
| Burnout (work from home) | 1,540 | 99.6% |
| Employee Engagement Survey | 1,018 | 84% |
| Mental Health in Tech | 867 | 47% |
| **Total** | **5,000** | **67.1%** |

![Data composition](data_composition.png)

The table grew from v1 (25 columns, raw) to **v2 (29 columns, the current table)**, which adds four psychological-safety text-scoring columns. The download on the dashboard (`data/ProSense_Training_Data_5000_v2.csv`) is this table.

**The at-risk label.** It is derived, not hand-labelled. Reconstructed from the data, it follows the rule *at risk if burnout_risk > 0.63, or psysafe_score < 0.4, or attrition_risk = 1*, and about 97% of rows match it. None of the label's input columns are used as model features.

## 2. All 29 data points, by group

| Group | Columns | What they are | Used by the model? |
|---|---|---|---|
| Context | 7: source, team_id, team_size, manager_tenure_yrs, avg_age, dept, remote_work | Where the row came from and basic team context | Two of them: manager_tenure_yrs and remote_work |
| Seven pillars | 12: seven pillar scores (psysafe_score, speak_up_rate, collaboration_index, burnout_risk, work_life_balance, job_satisfaction, ai_adoption_score), plus for psychological safety a band, a short text justification, a text-derived score and band, and speak_up_justification_factor | The dashboard's pillar view. Text-derived scores come from the project's 420-phrase engine (60 phrases × 7 pillars) | **No.** They were removed in feature selection (see section 4) |
| Behaviour and survey | 6: env_satisfaction, relationship_satisfaction, training_frequency, overtime_flag, one_on_one_frequency, incident_count | Everyday working conditions | Four of them |
| Outcomes | 3: intervention_triggered, outcome_score, attrition_risk | What happened afterwards | **No.** Removed first, because they leak the answer |
| Label | 1: label | At risk or healthy | The thing being predicted |

## 3. The six features the model actually uses, and why

"Why included" is the design intent. "What the data shows" is measured: the correlation of each feature with the at-risk label across all rows, and inside each source separately.

| Feature | Type | Why included (design intent) | What the data shows |
|---|---|---|---|
| `remote_work` | 0 or 1 | Remote setups can hide withdrawal and blur work-life boundaries | Strongest pooled link (+0.44), but see the warning below |
| `overtime_flag` | 0 or 1 | Sustained overtime is a standard burnout driver | Positive in all four sources (+0.35, −0.02, +0.24, +0.64 in IBM, Burnout, Engagement, Mental Health): **consistent** |
| `env_satisfaction` | 0 to 1 | How people feel about their working environment | Negative in all four sources (−0.20, −0.03, −0.30, −0.28): **consistent** |
| `training_frequency` | 0 to 1 | Investment in growth; a weak engagement signal | Weakly negative everywhere (−0.04 to −0.22) |
| `one_on_one_frequency` | 0 to 1 | Manager contact is the main protective habit a manager controls | Pooled +0.17 (the wrong way round), but −0.03, −0.01, −0.17, −0.30 inside each source |
| `manager_tenure_yrs` | 0 to 17 | Experience of the manager | Pooled +0.16, but about zero inside every source |

![Feature direction by source](data_feature_direction.png)

### Warning: what the data shows about remote work

In this table, **every Burnout (work from home) row has `remote_work = 1` (1,540 of 1,540) and every IBM HR row has `remote_work = 0` (0 of 1,575).** Those two sources also have very different at-risk rates (99.6% and 36%). So `remote_work` partly works as a marker for *which dataset a row came from*, and that is part of why it is the top driver in the SHAP chart. Inside any single source its link to the label is near zero (0.00, 0.00, −0.03, −0.05).

The same pooling effect makes `one_on_one_frequency` and `manager_tenure_yrs` look like they point the wrong way across all rows. Inside each source, `env_satisfaction` and `overtime_flag` are the two features that behave consistently.

**What this means.** The accuracy figures are real measurements, but the "top drivers" on this synthetic table should not be read as workplace findings. On real data, the first step would be to retrain per population, remove or control for source-linked features, and re-check the drivers.

## 4. What was left out, and why

| Left out | Why |
|---|---|
| The three outcome columns | They describe what happened afterwards; using them leaked the answer (the 0.9479 → 0.9021 fix) |
| `team_id` and the text justification columns | Identifiers and free text, not numeric signals |
| 32 of 38 numeric candidates, including all seven pillar scores | Dropped by the VIF rule (variance inflation factor above 10): they are so closely related to each other that the model cannot separate them. The pillar scores are shown on the dashboard but are **not** model inputs |

## 5. What on the dashboard is not from this table

| Item | Basis |
|---|---|
| The six team members and their profiles | Fictional, illustrative values |
| Slack, Jira, Zoom, Confluence "key signals" | Illustrative scenario values; no company system is connected |
| GitHub tiles (500 commits, 54.2% after hours, 5.57 h PR response, 4.4% Copilot-attributed) | Real public data from the open-source `microsoft/vscode` repository, used as a stand-in for how real engineering signals look; not about the demo team |
| 90-day simulation, PsySafe 44 → 63, $2–4M exposure | Scripted scenario, labelled simulated or illustrative |
| BERT Fear Index, Delivery model, Blind AI Trust | Designed or simulated, not trained |

## 6. Why synthetic data at all

Real workplace signals about named people are personal data, and burnout is health-related. A capstone demo should not touch that. Synthetic and public data lets the method be built, measured and shown safely. The price is that nothing here proves ProSense AI works on a real organisation, which is what a consented pilot would test.
