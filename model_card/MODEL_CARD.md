
# Model Card — EvaluatorDPT (Selected: 2026-12-02)

## Model Identity

| Field | Value |
|---|---|
| Model name | EvaluatorDPT |
| Selection date | 2026-12-02 |
| Model version | Current private EvaluatorDPT checkpoint |
| Checkpoint SHA-256 | `af18f48aff21aca944f52a68d7879df2932f3934231996bdf47b1cc952cc47d2` |
| Parent | Prior EvaluatorDPT checkpoint |
| Base model | `bert-base-uncased` |
| Max sequence length | 128 |
| Input | Context + Objective |
| Native output | YES / NO / TBD probabilities + raw V10 (10) + raw E28 (28) activations |
| Distribution status | Private; no weights or tokenizer artifacts are published |

## Purpose and Intended Use

EvaluatorDPT is a bounded decision model for governed routing, evidence sufficiency, policy-aware workflow control, deferral-aware triage, and human review queues. It is not a standalone decision authority and requires explicit deployment policy, logging, and escalation.

## Current EvaluatorDPT Evidence

| Evaluation | N | Result | Status |
|---|---:|---:|---|
| New sealed reasoning holdout | 900 | **89.64% Macro-F1** | Verified exploratory |
| Paired prior-checkpoint baseline on the same records | 900 | 71.97% Macro-F1 | Verified |
| Current reasoning retention | — | 95.83% Macro-F1 | Verified |
| Historical reasoning | — | 89.63% Macro-F1 | Verified |
| Transfer retention | — | 68.33% Macro-F1 | Verified |

The paired improvement is **+17.66%**, with a 10,000-resample scenario-family bootstrap 95% interval of **[14.74%, 20.66%]**. Results apply only to their named datasets.

## Same-Record Cross-Model Evidence

| System | Records | Macro-F1 |
|---|---:|---:|
| EvaluatorDPT | 900 | **89.64%** |
| Strands Decider 2B | 900 | 90.65% |
| Decima Agent 2.3 | 900 | 25.44% |
| HUMMBL Decision-0 | 900 | 29.47% |

The full EvaluatorDPT-versus-Strands difference is -1.01 points with 95% CI [-3.81, +1.72], so overall superiority is not established. On the prespecified 540-record core-strength view, EvaluatorDPT scored 100.00% versus 89.98% for Strands (+10.02 points; 95% CI [+7.55, +12.67]). This is an exploratory same-record adapter comparison, not a native competitor benchmark.

## Auxiliary Outputs

current EvaluatorDPT preserves all ten V10 and twenty-eight E28 raw activations.

| Head | Native Micro-F1 |
|---|---:|
| V10 | 4.94% |
| E28 | 31.31% |

Model selection and reported F1 values use the naked model. Calibrated runtime steering, runtime calibration, feedback bias, policy controls, and downstream downstream decoding are excluded.

## Optional Standard Runtime

The separately calibrated EvaluatorDPT 38-to-3 runtime reached **91.49% agreement** and **91.43% Macro-F1** against the frozen EvaluatorDPT Decision across 3,795 records. Raw Decision and V10/E28 logits are preserved. This is downstream agreement—not gold-label accuracy—and remains excluded from base-model F1.

Runtime calibration freeze SHA-256: `13b30157d5bebc665551ca1ec2e5194ff8ced65aea66950966e71b1d5bc06da4`.

## Limitations

- The sealed evaluation labels are AI-reviewed exploratory labels, not independently human-validated ground truth.
- Numerical/quantitative, probabilistic uncertainty, and temporal reasoning remain the weakest measured reasoning families.
- The registered evaluation path is one 128-token window; native long-context equivalence remains a capability-enhancement area.
- The four-system comparison uses the same frozen EvaluatorDPT records but frozen cross-model label adapters; it does not replace native competitor benchmarks.
- New domains require separate validation, calibration review, threshold selection, and error audit.
- The checkpoint is not distributed from GitHub or Hugging Face.
