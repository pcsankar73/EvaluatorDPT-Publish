
# Measured Comparisons

## Paired prior checkpoint → EvaluatorDPT sealed evaluation

| Frozen evaluation | Records | prior EvaluatorDPT | EvaluatorDPT | Difference |
|---|---:|---:|---:|---:|
| New EvaluatorDPT family-separated holdout | 900 | 71.97% | **89.64%** | **+17.66%**, 95% family CI [14.74%, 20.66%] |

EvaluatorDPT corrected 187 prior checkpoint errors and introduced 33 regressions on the same frozen records.

## Same-record four-model reasoning comparison


**Reference:** 900 frozen reasoning records / 300 scenario families / balanced YES-NO-TBD
**Method:** Same records, same gold labels, unrestricted three-class argmax
**Classification:** Exploratory; The evaluation labels are AI-reviewed, not independently human-validated

| Reasoning family | EvaluatorDPT | Strands Decider 2B | Decima Agent 2.3 | HUMMBL Decision-0 |
|---|---:|---:|---:|---:|
| Abductive | 100.00% | 68.59% | 31.11% | 18.33% |
| Analogical | 100.00% | 98.41% | 28.00% | 42.09% |
| Causal/counterfactual | 100.00% | 91.73% | 33.53% | 40.08% |
| Commonsense | 100.00% | 100.00% | 19.24% | 19.90% |
| Inductive | 100.00% | 97.78% | 21.57% | 35.75% |
| Numerical/quantitative | 72.85% | 97.79% | 26.30% | 16.76% |
| Probabilistic uncertainty | 67.10% | 100.00% | 15.49% | 16.67% |
| Response judging | 100.00% | 85.92% | 24.38% | 38.50% |
| Temporal | 78.39% | 78.27% | 19.73% | 27.42% |

## Prespecified views

| View | Records | EvaluatorDPT | Strands Decider 2B | Decima Agent 2.3 | HUMMBL Decision-0 |
|---|---:|---:|---:|---:|---:|
| Complete Reasoning Reference | 900 | 89.64% | 90.65% | 25.44% | 29.47% |
| Core Strengths | 540 | 100.00% | 89.98% | 27.53% | 33.87% |
| Development Priorities | 360 | 73.67% | 91.40% | 21.27% | 21.12% |

## Verified interpretation

- EvaluatorDPT leads Decima by **64.20%** and Decision-0 by **60.17%** on all 900 records.
- On the prespecified 540-record core-strength view, EvaluatorDPT scores **100.00%** versus **89.98%** for Strands; paired difference **+10.02 points**, 95% CI **[+7.55, +12.67]**.
- On all 900 records, Strands is 1.01 points above EvaluatorDPT, but the paired 95% CI **[-3.81, +1.72]** includes zero; overall superiority is not established.
- Strands leads the 360-record numerical/probabilistic/temporal development-priority view: **91.40%** versus **73.67%**.
- Competitor label adapters were frozen before full prediction. This is not any competitor's native benchmark protocol.
