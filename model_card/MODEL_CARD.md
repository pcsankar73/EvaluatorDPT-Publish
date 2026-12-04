# Model Card — EvaluatorDPT (Selected: 2026-12-03)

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
| Targeted quantitative, uncertainty and temporal evaluation | 900 | **77.67% Macro-F1** | Verified exploratory |
| Prior frozen checkpoint on the same records | 900 | 62.88% Macro-F1 | Verified |
| Current reasoning benchmark | — | 96.33% Macro-F1 | Verified |
| Same-record cross-model reasoning reference | 900 | 90.29% Macro-F1 | Verified exploratory |
| Historical reasoning benchmark | — | 89.56% Macro-F1 | Verified |
| Transfer benchmark | — | 66.59% Macro-F1 | Verified |

The paired improvement is **+14.80 points**, with a 10,000-resample scenario-family bootstrap 95% interval of **[+12.01, +17.63]**. Results apply only to the named evaluations.

### Per-class F1 on the targeted evaluation

| YES | NO | TBD |
|---:|---:|---:|
| 61.26% | 71.76% | 100.00% |

### Target reasoning skills

| Skill | Macro-F1 |
|---|---:|
| Numerical / quantitative | 71.59% |
| Probabilistic uncertainty | 82.90% |
| Temporal validity | 76.96% |

## Current Same-Record Cross-Model Reference

The current selected EvaluatorDPT checkpoint and three frozen reference-system prediction sets were evaluated on the same 900 reasoning records:

| System | Macro-F1 |
|---|---:|
| Strands Decider 2B | **90.65%** |
| EvaluatorDPT | **90.29%** |
| Decima Agent 2.3 | 25.44% |
| HUMMBL Decision-0 | 29.47% |

EvaluatorDPT minus Strands is **-0.36 points**, with a paired scenario-family bootstrap 95% CI of **[-3.03,+2.23]**; the interval includes zero. Only EvaluatorDPT was newly executed, while frozen competitor predictions were reused unchanged. This exploratory reference does not replace native competitor benchmarks.

## Auxiliary Outputs

EvaluatorDPT preserves all ten V10 and twenty-eight E28 raw activations.

| Head | Native Micro-F1 |
|---|---:|
| V10 | 5.46% |
| E28 | 31.18% |

Model selection and reported gold-label F1 values use the naked model. Calibrated runtime steering, runtime calibration, feedback bias, policy controls, and downstream downstream decoding are excluded.

## Optional Standard Runtime

The separately calibrated EvaluatorDPT 38-to-3 runtime reached **92.99% agreement** and **92.96% Macro-F1** against the frozen EvaluatorDPT Decision across 3,795 records. Raw Decision and V10/E28 logits are preserved. This is downstream agreement—not gold-label accuracy—and remains excluded from base-model F1.

## Limitations

- The targeted evaluation labels are AI-reviewed exploratory labels, not independently human-validated ground truth.
- YES recall is 51.67% on the targeted evaluation.
- Numerical reasoning remains the weakest target skill; deadline, time-zone, absolute-difference and several probability subfamilies remain weak.
- The registered evaluation path is one 128-token window; native long-context equivalence remains a capability-enhancement area.
- New domains require separate validation, calibration review, threshold selection, and error audit.
- The current checkpoint is not distributed from GitHub or Hugging Face.
