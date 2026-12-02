# Model Card — EvaluatorDPT S12C10 (Selected: 2026-12-01)

## Model Identity

| Field | Value |
|---|---|
| Model name | EvaluatorDPT S12C10 |
| Selection date | 2026-12-01 |
| Model version | S12-C10 Treatment Epoch 4 |
| Checkpoint SHA-256 | `2bdd0772c545222e6961b463a9f3bfa4ebcb77e0d34aa16da1b0b9f79b8133b6` |
| Base model | `bert-base-uncased` |
| Max sequence length | 128 |
| Input | Context + Objective |
| Native output | YES / NO / TBD probabilities + raw V10 (10) + raw E28 (28) activations |
| Distribution status | Private; no weights or tokenizer artifacts are published |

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

## S12C10 Evidence

| Evaluation | N | Macro F1 / Agreement | Status |
|---|---:|---:|---|
| Sealed C10 reasoning holdout | 900 | **0.9489 Macro-F1** | Verified |
| Fixed reasoning-retention suite | 600 | **0.9517 Macro-F1** | Verified |
| DS-L retained Decision/NLI evaluation | 44,597 | **0.7752 Macro-F1** | Verified |
| Historical domain/reasoning evaluation | 5,550 | **0.6265 Macro-F1** | Verified |
| Reasoning-enhancement evaluation | — | **0.6339 Macro-F1** | Verified |
| Unified domain mix | — | **0.4739 Macro-F1** | Verified |

The sealed C10 holdout result improved over S12C9 by 0.0112 Macro-F1, with a paired family-bootstrap 95% interval of [+0.0012, +0.0222]. Results are specific to their named datasets and are not universal performance claims.

## Auxiliary Outputs

S12C10 preserves all ten V10 and twenty-eight E28 raw activations. Raw continuous signals are retained rather than converted into hard semantic claims.

| Head | Validation records | Micro average precision |
|---|---:|---:|
| V10 | 713 | 0.2456 |
| E28 non-neutral | 4,385 | 0.3512 |

C10 selection and reported F1 values use the naked model. runtime calibration, policy steering, feedback bias, and downstream downstream decoding are excluded.

## Optional Standard Runtime

The separately calibrated C10 38-to-3 runtime reached **0.9275 agreement** and **0.9263 Macro-F1** against the frozen C10 Decision across 3,795 records. All three registered profiles reached their target decision on the bounded validation case. This is downstream runtime agreement—not gold-label accuracy—and remains excluded from every base-model F1 result.

Runtime calibration freeze SHA-256: `8da5a81f31d5c9abca72c756b65939b0e5e34151757c892aaf1a5a2cf134035a`.

## Deployment Pattern

The recommended deployment pattern is policy-separable:

1. The checkpoint emits a bounded decision distribution.
2. A versioned runtime policy applies thresholds, routing rules, and fallback behavior.
3. The final routed label and policy version are logged.
4. Deferred or low-confidence cases route to human review, additional evidence collection, or another governed fallback.

## Limitations

- Results are specific to the evaluated corpus and the released setup.
- New domains require separate validation, calibration review, threshold selection, and error audit.
- The registered S12C10 evaluation path is one 128-token window; long-context native equivalence remains a planned capability enhancement.
- Deferral is a governed output, not a guarantee of correctness.
- Generalization varies materially by dataset and domain; the 47.39% unified-domain result is the appropriate caution against reading the 94.89% sealed reasoning result as universal performance.
- Numerical-threshold and temporal-validity reasoning remain weaker than the other measured C10 skills.
- C10 reached 54.68% Macro-F1 on the 40-record Decima AgentBench Fresh panel versus 91.09% for Decima; broader specialist transfer remains a capability-enhancement area.
- C10's 38.10% result on the 231-record adapted JevBench suite is accuracy under a truncating adapter, not a native JevBench score.
- The checkpoint is not distributed from GitHub or Hugging Face.
- Public evidence supports review; it does not replace deployment-specific governance.
