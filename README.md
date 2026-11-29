# Privacy Persona Shield

**An Explainable AI Framework for Context-Aware and Adaptive Browser Privacy Protection**

![Status](https://img.shields.io/badge/status-research%20proposal-blue)
![Focus](https://img.shields.io/badge/focus-privacy%20engineering-teal)

Privacy Persona Shield is an independent research project exploring how observable browser privacy signals can inform contextual risk assessment, understandable explanations and adaptive protection recommendations.

**Research status:** Proposal and experimental design. The repository currently contains research documentation, not a completed browser extension, trained model or evaluated dataset.

---

## Why This Project Exists

Modern websites can collect information through third-party requests, tracking technologies, browser storage, fingerprinting and permission requests. Users may struggle to understand these mechanisms or balance privacy protection against website functionality.

> How can browser privacy protection become context-aware, explainable and adaptive without requiring users to become privacy experts?

The project investigates whether empirical web measurement and interpretable machine learning can support more informed privacy decisions.

## Research Questions

- Can observable browser signals support reproducible contextual privacy-risk estimation?
- How do supervised classifiers compare with a transparent rule-based baseline?
- Can adaptive protection profiles reduce observed privacy exposure while preserving website functionality?
- Do explanations improve comprehension, perceived control and appropriate trust?

## Proposed Architecture

```mermaid
flowchart TD
 A[Browser activity] --> B[Privacy signal measurement]
 B --> C[Minimized feature extraction]
 C --> D[Contextual risk assessment]
 D --> E[Human-readable explanation]
 E --> F[Persona recommendation]
 F --> G[User choice and override]
 G --> H[Adaptive browser controls]
 H --> I[Exposure and functionality evaluation]
```

## Privacy Signals

| Signal | Proposed observation |
| --- | --- |
| Third-party requests | Request counts and destination relationships |
| Tracking domains | Matches against versioned tracker lists |
| Cookies and storage | Aggregate activity without retaining values |
| Fingerprinting | Observable API usage indicators |
| Permissions | Types and frequency of permission requests |

These signals are proxies for exposure, not proof of harmful tracking or legal violations.

## Adaptive Privacy Personas

| Profile | Intended behavior |
| --- | --- |
| Standard | Balance routine functionality with privacy protection |
| Private | Recommend stronger restrictions where appropriate |
| Shopping | Preserve necessary shopping functionality while limiting unnecessary exposure |

Profiles are proposed research conditions, not implemented protection guarantees. Users should retain the ability to override recommendations.

## Explainable Risk Assessment

The planned benchmark compares transparent rules with logistic regression, decision trees, random forests and gradient boosting. Explanations may include contributing features, decision paths and local explanations. Risk estimates should communicate uncertainty rather than imply absolute safety.

## Illustrative Output

The following is a hypothetical example, not a measured result.

```json
{
  "risk_level": "elevated",
  "observed_signals": ["third_party_requests", "tracker_list_matches"],
  "recommended_persona": "Private",
  "explanation": "Observed tracking-related signals suggest considering stronger protection.",
  "user_override_available": true
}
```

## Research Methodology

1. Define a signal taxonomy and operational labeling rubric.
2. Collect controlled browser measurements from a versioned website sample.
3. Establish a rule-based baseline and compare supervised models.
4. Evaluate adaptive controls using matched browsing sessions.
5. Conduct human-centered evaluation subject to applicable ethics approval.

Site-grouped train/test splits, independent labeling where feasible, calibration and error analysis are planned to improve evaluation rigor.

## Evaluation Framework

| Dimension | Planned metrics |
| --- | --- |
| Classification | Precision, recall, F1, ROC-AUC, PR-AUC |
| Reliability | Calibration and error analysis |
| Privacy exposure | Third-party requests, tracker matches and storage activity |
| Functionality | Task success and website breakage |
| Efficiency | Inference latency and page-load overhead |
| Human factors | Comprehension, control, appropriate trust and usability |

No experimental results are claimed at this stage.

## Proposed Technology Stack

- Python and Playwright for controlled browser measurement
- pandas and scikit-learn for feature processing and model evaluation
- JavaScript and Chrome Manifest V3 for browser prototype development
- Git and versioned experiment configurations for reproducibility

These are proposed tools, not a claim that dependencies or implementations are already available.

## Privacy Engineering Principles

**Data minimization:** Collect only research-relevant signals; avoid raw cookies, credentials and request payloads.

**Local processing:** Prefer on-device feature extraction where feasible.

**Transparency:** Explain observed signals and limitations of recommendations.

**User autonomy:** Preserve user choice and override.

**Least privilege:** Investigate narrowly scoped browser permissions.

**Accountability:** Document research decisions, limitations and protocol changes.

## Repository Documentation

| Document | Purpose |
| --- | --- |
| [Research proposal](docs/RESEARCH_PROPOSAL.md) | Motivation, questions and intended contributions |
| [Architecture](docs/ARCHITECTURE.md) | Proposed components and data flow |
| [Methodology](docs/METHODOLOGY.md) | Experimental design and validation |
| [Privacy threat model](docs/PRIVACY_THREAT_MODEL.md) | Threats, mitigations and residual risks |
| [Evaluation framework](docs/EVALUATION_FRAMEWORK.md) | Planned metrics and comparisons |
| [Dataset protocol](docs/DATASET_PROTOCOL.md) | Sampling, features, labeling and leakage prevention |
| [Roadmap](ROADMAP.md) | Development milestones |

## Limitations and Research Ethics

Browser observability is incomplete; tracker lists may be inaccurate; website behavior changes over time; and stronger controls can break functionality. Risk labels are operational proxies. The proposed system does not guarantee anonymity, complete tracker detection or regulatory compliance.

Participant recruitment and collection of personal browsing information require an appropriate ethics and data protection protocol. No participant data or sensitive browsing logs should be committed.

## Current Development Focus

The immediate priorities are refining the literature review, finalizing the measurement protocol, implementing a pilot collection pipeline and establishing a reproducible risk baseline. Implementation instructions and results will be added when available.

## Research Presentation

Privacy Persona Shield was presented as a research proposal at Westcliff University's SOAR Research Symposium in November 2026, as reported by the author. This repository does not claim peer-reviewed publication.

## Author

**Prabhavi Hewage**

Privacy Engineering | Trustworthy AI | Human-Centered Security

[GitHub profile](https://github.com/PrabhaviHewage) · [Related project: PrivAd Identity Gateway](https://github.com/PrabhaviHewage/PrivAd-Identity-Gateway)
