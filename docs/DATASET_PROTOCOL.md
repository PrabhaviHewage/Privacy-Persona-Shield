# Dataset protocol

## Sampling
Select a documented, versioned website list and record inclusion/exclusion criteria. Use controlled browser sessions and repeat measurements where feasible.

## Proposed feature schema
- Anonymous study visit ID and site grouping key
- Browser/version and condition
- Third-party request counts and tracker-list matches
- Cookie and storage activity counts
- Observable fingerprinting indicators
- Permission request types/counts
- Missingness and measurement failure indicators
- Risk label and annotation rationale

Do not retain raw cookie values, credentials, request bodies, URL query strings or personal browsing histories. Review domain-level data for sensitivity before public release.

## Labeling
Define a rubric independent of model predictions. Where feasible, use independent annotators, record disagreements and report inter-rater agreement. Risk labels are operational proxies, not objective legal or harm determinations. Avoid circular evaluation if labels are derived directly from the same rules used as baseline.

## Splits and reproducibility
Group by registrable domain; prevent repeated visits from crossing train/test partitions. Version tracker lists, collection scripts, configuration and random seeds. Document missing data and retention/deletion rules.

Status: planned schema and protocol; no dataset is published here.
