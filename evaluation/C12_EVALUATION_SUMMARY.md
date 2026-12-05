# EvaluatorDPT Evaluation Summary

**Evaluation classification:** AI-reviewed exploratory sealed evaluation; not independently human-validated
**Model distribution:** Private; no weights or tokenizer artifacts are published

## Primary result

| Evaluation | N | EvaluatorDPT | Prior frozen checkpoint |
|---|---:|---:|---:|
| Targeted quantitative, uncertainty and temporal evaluation | 900 | **77.67% Macro-F1** | 62.88% |

Difference: **+14.80 points**, family-bootstrap 95% CI **[+12.01, +17.63]**.

## Per-class F1

| YES | NO | TBD |
|---:|---:|---:|
| 61.26% | 71.76% | 100.00% |

## Target reasoning skills

| Skill | Macro-F1 |
|---|---:|
| Numerical / quantitative | 71.59% |
| Probabilistic uncertainty | 82.90% |
| Temporal validity | 76.96% |

## Retention and auxiliary evidence

| Panel | Result |
|---|---:|
| Current reasoning benchmark | 96.33% Macro-F1 |
| Historical reasoning benchmark | 89.56% Macro-F1 |
| Transfer benchmark | 66.59% Macro-F1 |
| Foundation reasoning benchmark | 54.01% Macro-F1 |
| V10 native | 5.46% Micro-F1 |
| E28 native | 31.18% Micro-F1 |

Raw V10/E28 activations remain available on every record and are not replaced by calibrated values.

## Optional runtime

The separately calibrated EvaluatorDPT 38→3 runtime reached **92.99% agreement** and **92.96% Macro-F1** against the frozen EvaluatorDPT Decision across 3,795 records. Raw Decision and V10/E28 logits are preserved. Runtime steering is excluded from every base-model F1 result.

## Current same-record cross-model reference

| System | Macro-F1 |
|---|---:|
| Strands Decider 2B | **90.65%** |
| EvaluatorDPT | **90.29%** |
| HUMMBL Decision-0 | 29.47% |
| Decima Agent 2.3 | 25.44% |

Only EvaluatorDPT was newly executed. Frozen competitor predictions were reused unchanged. EvaluatorDPT minus Strands is **-0.36 points**, with a paired scenario-family bootstrap 95% CI of **[-3.03,+2.23]**.

## Scientific boundaries

- Runtime calibration, policy steering, feedback bias, and downstream decoding were not used in the base evaluation.
- The cross-model reference uses a separate established 900-record reasoning set, not the targeted evaluation above.
- The evaluation is exploratory and AI-reviewed, not independent human ground truth.
- YES recall is 51.67%; numerical and several deadline/time-zone/probability subfamilies remain improvement areas.
