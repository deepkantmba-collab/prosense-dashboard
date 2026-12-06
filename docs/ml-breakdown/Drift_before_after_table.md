# ProSense AI: data drift, before vs after

Before = held-out split (n=1,000) vs training split (n=4,000), no shift. After = same held-out data with an **injected** shift: 30% of rows switched to remote, 25% flagged overtime, 1:1 frequency x0.85 (injected).

| Feature | PSI before | Status | PSI after | Status |
|---|---|---|---|---|
| Manager tenure | 0.0172 | stable | 0.0172 | stable |
| Remote work | 0.0005 | stable | 0.1509 | warning |
| Environment satisfaction | 0.0132 | stable | 0.0132 | stable |
| Training frequency | 0.0104 | stable | 0.0104 | stable |
| Overtime flag | 0.0043 | stable | 0.0518 | stable |
| 1:1 frequency | 0.0109 | stable | 0.1258 | warning |
| **Risk score (model output)** | 0.0163 | stable | 0.1749 | warning |

| Score check | Before | After |
|---|---|---|
| KS statistic | 0.046 (p = 0.069) | 0.163 (p = 5.3e-19) |
| Mean predicted risk | 0.594 | 0.701 |

PSI rule of thumb: below 0.1 stable, 0.1 to 0.2 warning, above 0.2 alert. Source: the project PSI demo script (PY__psi_demo.py) run on the synthetic v4 training data. Synthetic data; shift is injected.

![Drift before vs after](chart_drift_before_after.png)
