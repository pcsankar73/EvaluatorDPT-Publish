
# EvaluatorDPT Evaluation Summary

**Selected checkpoint SHA-256:** `af18f48aff21aca944f52a68d7879df2932f3934231996bdf47b1cc952cc47d2`  
**Evaluation classification:** AI-reviewed exploratory sealed holdout; not independently human-validated

## Primary result

| Evaluation | N | EvaluatorDPT | Paired prior checkpoint baseline |
|---|---:|---:|---:|
| New family-separated EvaluatorDPT holdout | 900 | **89.64% Macro-F1** | 71.97% |

Difference: **+17.66%**, family-bootstrap 95% CI **[14.74%, 20.66%]**.

## Per-class F1

| YES | NO | TBD |
|---:|---:|---:|
| 83.60% | 85.31% | 100.00% |

## Reasoning skills

| Skill | Records | Macro-F1 |
|---|---:|---:|
| Abductive | 90 | 100.00% |
| Analogical | 63 | 100.00% |
| Causal Counterfactual | 135 | 100.00% |
| Commonsense | 63 | 100.00% |
| Inductive | 90 | 100.00% |
| Numerical Quantitative | 135 | 72.85% |
| Probabilistic Uncertainty | 90 | 67.10% |
| Response Judging | 99 | 100.00% |
| Temporal | 135 | 78.39% |

## Retention and auxiliary evidence

| Panel | Result |
|---|---:|
| Current reasoning | 95.83% Macro-F1 |
| Historical reasoning | 89.63% Macro-F1 |
| prior checkpoint development | 94.89% Macro-F1 |
| C8 weakness development | 100.00% Macro-F1 |
| C9 external development | 59.18% Macro-F1 |
| Transfer retention | 68.33% Macro-F1 |
| V10 native | 4.94% Micro-F1 |
| E28 native | 31.31% Micro-F1 |

## Optional runtime

The separately calibrated EvaluatorDPT 38→3 runtime reached **91.49% agreement** and **91.43% Macro-F1** against the frozen EvaluatorDPT Decision across 3,795 records. Raw Decision and V10/E28 logits are preserved. Runtime steering is excluded from every base-model F1 result.

Runtime freeze SHA-256: `13b30157d5bebc665551ca1ec2e5194ff8ced65aea66950966e71b1d5bc06da4`.


## Same-record four-model comparison

| System | Macro-F1 |
|---|---:|
| EvaluatorDPT | **89.64%** |
| Strands Decider 2B | 90.65% |
| Decima Agent 2.3 | 25.44% |
| HUMMBL Decision-0 | 29.47% |

All systems used the same 900 frozen records and unrestricted YES/NO/TBD scoring. This is exploratory cross-model evidence with frozen adapters; it does not replace native benchmarks. Full family metrics and paired intervals are in `../competitive-comparison/c11/MEASURED_COMPARISONS.md`.
