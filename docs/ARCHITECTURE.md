# Proposed architecture

```mermaid
flowchart TD
 A[Controlled browser session] --> B[Signal collection]
 B --> C[Minimized feature extraction]
 C --> D[Rule-based baseline or ML classifier]
 D --> E[Risk estimate and explanation]
 E --> F[Persona recommendation]
 F --> G[User choice]
 G --> H[Browser protection rules]
 H --> I[Exposure and functionality evaluation]
```

## Components
- Measurement: observe third-party requests, tracking-domain matches, cookie/storage activity, fingerprinting indicators and permission requests.
- Feature extraction: aggregate signals locally where feasible; distinguish missing observations from negative observations.
- Risk assessment: compare transparent rules with supervised classifiers.
- Explanation: expose contributing signals and uncertainty; do not equate correlation with causation.
- Recommendation: Standard, Private and Shopping profiles, with explicit user override.
- Enforcement: investigate Chrome Manifest V3 declarativeNetRequest and narrowly scoped permissions; document platform constraints.
- Evaluation: compare matched sessions under baseline and intervention conditions.

No component is represented as implemented in this repository yet. Proposed tools: Python, Playwright, scikit-learn and JavaScript/Manifest V3.
