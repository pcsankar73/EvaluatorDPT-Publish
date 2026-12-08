# Model Card — EvaluatorDPT (Selected: 2026-12-07)

## Model Identity

| Field | Value |
|---|---|
| Model name | EvaluatorDPT |
| Model version | Current private EvaluatorDPT checkpoint |
| Base model | `bert-base-uncased` |
| Max sequence length | 128 |
| Input | Context + Objective |
| Native output | YES / NO / TBD probabilities + raw V10 (10) + raw E28 (28) activations |
| Distribution status | Private; no weights, tokenizer artifacts, datasets, or predictions are published |

## Architecture

`Context + Objective → BERT-base shared encoder → Decision head (3) + V10 head (10) + E28 head (28)`

The three heads read the shared encoder representation. The native Decision head does not consume V10/E28 predictions. The optional 38-to-3 runtime operates downstream on preserved auxiliary activations, does not modify the checkpoint, and is excluded from base-model F1.

## Purpose and Intended Use

EvaluatorDPT is a bounded decision model for governed routing, evidence sufficiency, policy-aware workflow control, deferral-aware triage, and human review queues. It is not a standalone decision authority and requires explicit deployment policy, logging, and escalation.

## Current EvaluatorDPT Evidence

| Evaluation | N | Result | Status |
|---|---:|---:|---|
| Loan and cybersecurity application decisions | 900 | **88.23% Macro-F1** | Verified exploratory |
| Prior frozen checkpoint on the same records | 900 | 65.37% Macro-F1 | Verified |
| Current reasoning benchmark | — | 96.33% Macro-F1 | Verified |
| Same-record cross-model reasoning reference | 900 | 90.93% Macro-F1 | Verified exploratory |
| Historical reasoning benchmark | — | 90.51% Macro-F1 | Verified |
| Transfer benchmark | — | 68.57% Macro-F1 | Verified |

The paired application-reference improvement is **+22.86 points**, with a 10,000-resample scenario-family bootstrap 95% interval of **[+20.08, +25.66]**. Results apply only to the named evaluations.

### Per-class F1 on the targeted evaluation

| YES | NO | TBD |
|---:|---:|---:|
| 85.14% | 83.93% | 95.62% |

### Target reasoning skills

| Skill | Macro-F1 |
|---|---:|
| Numerical / quantitative | 75.97% |
| Probabilistic uncertainty | 75.52% |
| Temporal validity | 77.52% |

## Current Same-Record Cross-Model Reference

The current selected EvaluatorDPT checkpoint and three frozen reference-system prediction sets were evaluated on the same 900 reasoning records:

| System | Macro-F1 |
|---|---:|
| EvaluatorDPT | **90.93%** |
| Strands Decider 2B | **90.65%** |
| Decima Agent 2.3 | 25.44% |
| HUMMBL Decision-0 | 29.47% |

EvaluatorDPT minus Strands is **+0.28 points**, with a paired scenario-family bootstrap 95% CI of **[-2.23,+2.72]**; the interval includes zero. Frozen model predictions were reused unchanged. This exploratory reference does not replace native competitor benchmarks.

### Same-record Loan and Cybersecurity comparison

| System | Macro-F1 |
|---|---:|
| **EvaluatorDPT** | **88.23%** |
| Strands Decider 2B | 78.82% |
| HUMMBL Decision-0 | 23.76% |
| Decima Agent 2.3 | 20.56% |

EvaluatorDPT minus Strands is **+9.41 points**, with a paired scenario-family bootstrap 95% CI of **[+6.14,+12.79]**.

## Auxiliary Outputs

EvaluatorDPT preserves all ten V10 and twenty-eight E28 raw activations.

| Head | Native Micro-F1 |
|---|---:|
| V10 | 3.25% |
| E28 | 33.11% |

Model selection and reported gold-label F1 values use the naked model. Calibrated runtime steering, feedback bias, policy controls, and downstream decoding are excluded.

## Optional Standard Runtime

Runtime calibration has not yet been performed for the current selected checkpoint. Raw Decision and V10/E28 activations remain preserved. Any future calibrated runtime will be versioned and reported separately from base-model F1.

## Limitations

- The targeted evaluation labels are AI-reviewed exploratory labels, not independently human-validated ground truth.
- Objective-change application cases remain weak at 31.15% Macro-F1.
- Numerical application decisions remain below other application skills at 73.95% Macro-F1.
- The registered evaluation path is one 128-token window; native long-context equivalence remains a capability-enhancement area.
- New domains require separate validation, calibration review, threshold selection, and error audit.
- The current checkpoint is not distributed from GitHub or Hugging Face.
