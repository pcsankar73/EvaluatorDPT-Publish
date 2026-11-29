# Model Card — EvaluatorDPT S12C9 (Selected: 2026-11-28)

## Model Identity

| Field | Value |
|---|---|
| Model name | EvaluatorDPT S12C9 |
| Selection date | 2026-11-28 |
| Model version | S12-C9 Gold Epoch 4 |
| Checkpoint SHA-256 | `8050744b1333e2800a16f0e1a3b237e204938e0c2322fbdaed949bf9bb700df0` |
| Base model | `bert-base-uncased` |
| Max sequence length | 128 |
| Input | Context + Objective |
| Native output | YES / NO / TBD probabilities + raw V10 (10) + raw E28 (28) activations |

## Purpose

EvaluatorDPT is an auditable operational decision model for governed AI workflows. Its purpose is to support bounded routing decisions in settings where automation must remain reviewable, policy-controlled, and deployment-governed.

The model is designed to expose uncertainty as an operationally usable output rather than collapsing every case into forced automation. Final routed behavior is determined by deployment policy, logging rules, and fallback procedures.

## Intended Use

Appropriate research and evaluation uses include:

- governed decision routing
- policy-aware workflow control
- deferral-aware triage
- compliance or moderation escalation
- human-in-the-loop review queues
- operational studies of bounded AI decision infrastructure

The model is not intended to act as a standalone authority. It should be deployed only with an explicit runtime policy, logging, and escalation path.

## Out-of-Scope Use

Do not use the model as a standalone decision authority for medical diagnosis, legal adjudication, emergency response, autonomous weapons, credit decisions, employment decisions, or other regulated decisions without an approved governance process and human oversight.

## S12C9 Evidence

| Evaluation | N | Macro F1 / Agreement | Status |
|---|---:|---:|---|
| Family-separated reasoning | 600 | **0.9550 Macro-F1** | Verified |
| New C9 challenge set | 604 | **0.5913 Macro-F1** | Verified |
| 38-to-3 runtime vs frozen Decision | 3,795 | **0.9191 agreement** | Verified |

The runtime result measures agreement with the model Decision, not accuracy against gold labels. Decima and Decision-0 comparisons are exploratory same-case evidence. The Strands comparison uses a frozen adapter and does not establish native-runtime equivalence.

## Earlier Public-Release Lineage

The following metrics describe the earlier 2026-05-26 public-release setup. They are preserved for lineage and should not be substituted for the named S12C9 evaluations above.

| Split | N | Accuracy | Macro F1 |
|---|---:|---:|---:|
| Validation | 44,404 | 0.8224 | 0.8213 |
| Test | 44,597 | 0.8260 | 0.8252 |

Decision-class F1 for the released evaluation setup:

| Class | F1 |
|---|---:|
| Positive route | 0.8314 |
| Negative route | 0.8486 |
| Deferral route | 0.7956 |

Additional evidence:

- Validation ECE: 0.0338
- Multi-seed validation stability: PASS, std=0.0 over seeds 42, 0, and 7
- Forced non-deferral view: Macro F1=0.4945
- Boundary-refined release improves calibration and high-confidence error behavior; it is not primarily a raw-F1 claim

## Auxiliary Outputs

S12C9 preserves all ten V10 and twenty-eight E28 raw activations. Native threshold F1 remains weak, so raw continuous signals are retained rather than converted into hard semantic claims. A frozen calibrated 38-to-3 runtime reaches 91.91% agreement with S12C9's Decision output.

## Deployment Pattern

The recommended deployment pattern is policy-separable:

1. The checkpoint emits a bounded decision distribution.
2. A versioned runtime policy applies thresholds, routing rules, and fallback behavior.
3. The final routed label and policy version are logged.
4. Deferred or low-confidence cases route to human review, additional evidence collection, or another governed fallback.

## Limitations

- Results are specific to the evaluated corpus and the released setup.
- New domains require separate validation, calibration review, threshold selection, and error audit.
- The registered S12C9 evaluation path is one 128-token window; long-context native equivalence remains a planned capability enhancement.
- Deferral is a governed output, not a guarantee of correctness.
- Generalization varies materially by dataset and domain; the 59.13% new challenge-set score is the appropriate caution against reading the 95.50% reasoning-suite result as universal performance.
- Public evidence supports review; it does not replace deployment-specific governance.
