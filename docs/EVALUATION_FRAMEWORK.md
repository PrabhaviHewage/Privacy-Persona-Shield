# Evaluation framework

| Question | Planned measures |
| --- | --- |
| Risk classification | Precision, recall, F1, ROC-AUC and PR-AUC where appropriate |
| Reliability | Calibration plots, Brier score for probabilistic outputs, error analysis |
| Protection | Changes in observed third-party requests, tracker matches and storage events |
| Functionality | Task completion, website breakage and user overrides |
| Efficiency | Measurement and inference latency, page-load overhead |
| Human factors | Comprehension, perceived control, appropriate trust and usability |

Compare a transparent rule baseline against supervised models on identical held-out site groups. Report class prevalence, sample sizes and uncertainty; use site-level resampling where suitable. Compare protection profiles using paired visits and document confounders. Exposure proxies are not direct measurements of actual harm.

No performance numbers or successful test runs are claimed. Publish sanitized results and reproducibility instructions when available.
