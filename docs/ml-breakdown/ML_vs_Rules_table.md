# ProSense AI: where ML is used

| Component | Type | Status | Evidence |
|---|---|---|---|
| Random Forest (primary risk model) | Trained ML model | Trained | AUC 0.902 · precision 90.3% · recall 81.8% on 1,000 unseen people |
| HistGradientBoosting (challenger) | Trained ML model | Trained | AUC 0.893 |
| SHAP explainability | Built ML tooling | Built | Top drivers behind every score |
| VIF selection, 5-fold CV, baselines | Built ML tooling | Built | 38 candidates cut to 6 features · CV 0.897 ± 0.005 |
| PSI and KS drift check | Built ML tooling | Built (synthetic) | PSI 0.016 today · 0.175 under stress test |
| 420-phrase NLP engine | Rule-based or scripted (built) | Built | Weighted phrase lexicon, 7 pillars, not trained |
| Ask ProSense AI assistant | Rule-based or scripted (built) | Built | Keyword rules in the browser, no LLM calls |
| 90-day simulation | Rule-based or scripted (built) | Built (illustrative) | Scripted curve, PsySafe 44 to 63 |
| BERT Fear Index | Designed or simulated | Designed | Not trained, bias audit pending |
| Delivery model (ARIMA + LSTM) | Designed or simulated | Simulated | Scenario values only |
| Blind AI Trust classifier | Designed or simulated | Simulated | Scenario values only |
| Kafka, dbt/Feast, auto-retrain, canary | Designed or simulated | Designed | Target production design, not deployed |

All data is synthetic or public. Trained models were validated on 1,000 unseen test people.

![Components by type](chart_components_by_type.png)

![AUC vs target](chart_auc_vs_target.png)
