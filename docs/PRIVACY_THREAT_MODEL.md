# Preliminary privacy threat model

## Assets and boundaries
Browsing activity, derived features, risk labels, user preferences and research logs are potentially sensitive. Trust boundaries include websites, browser extension, local storage and any optional research export.

| Threat | Proposed mitigation | Residual limitation |
| --- | --- | --- |
| Excessive collection | Aggregate signals; exclude raw payloads, credentials and full URLs | Aggregates can remain identifying |
| Malicious websites | Treat page content as untrusted; validate messages | Evasion remains possible |
| Extension privilege abuse | Minimal permissions and local processing | Browser APIs may require broad access for some measurements |
| Linkage or re-identification | Avoid stable user identifiers; limit retention | Pseudonymization is not anonymity |
| Misleading explanations | Show uncertainty and observed evidence | Models can misclassify |
| Website breakage | User override and task-based evaluation | Some protection/functionality tradeoffs remain |
| Sensitive research exports | Review and sanitize before sharing | Manual review is imperfect |

## Non-goals
No guarantee of anonymity, complete fingerprinting detection, legal compliance or resistance to every adversary. No collection of private browsing histories from participants without an approved protocol.

This is a proposed threat model, not a completed security audit.
