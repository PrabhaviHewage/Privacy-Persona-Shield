# Research methodology

## Phase 1 — Literature and protocol
Review browser tracking, privacy measurement, explainable classification and usable security. Define observable signals, operational risk labels and inclusion criteria before collection.

## Phase 2 — Controlled measurement
Use a versioned site sample, clean browser profiles and documented browser versions. Record visit failures, consent-banner interactions, geography and repeat visits. Avoid real account credentials and purchases.

## Phase 3 — Modeling
Establish a transparent rule-based baseline. Compare logistic regression, decision tree, random forest and gradient boosting. Split by site or registrable domain before preprocessing; keep a held-out test set. Fit preprocessing and tune models only on training/validation data. Check class imbalance, calibration and errors.

## Phase 4 — Adaptive protection
Compare matched baseline and persona sessions using exposure proxies, task success and overhead. Randomize condition order where feasible; report uncertainty and failure cases.

## Phase 5 — Human-centered evaluation
Subject to ethics approval, compare explanation and recommendation interfaces using standardized tasks and comprehension questions. Obtain informed consent, minimize participant data and permit withdrawal.

All phases are planned. Record protocol changes, negative results and deviations rather than silently excluding them.
