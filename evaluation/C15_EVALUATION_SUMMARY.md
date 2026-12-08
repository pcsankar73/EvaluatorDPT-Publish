# EvaluatorDPT Evaluation Summary

**Selected:** 2026-12-07  
**Classification:** AI-reviewed exploratory evidence; not independently human-validated

All scores below use the native EvaluatorDPT Decision head. Runtime calibration, downstream decoding, calibrated Identityware P, and policy steering are excluded.

## Current scorecard

| Evaluation | Records | EvaluatorDPT | Reference |
|---|---:|---:|---:|
| Loan and cybersecurity application decisions | 900 | **88.23% Macro-F1** | Prior frozen checkpoint: 65.37% |
| Established nine-skill reasoning | 900 | **90.93% Macro-F1** | Strands: 90.65% |
| Current reasoning benchmark | — | **96.33% Macro-F1** | — |
| Historical reasoning | — | **90.51% Macro-F1** | — |
| DS-L retention | — | **76.79% Macro-F1** | — |

## Application results

| Slice | Macro-F1 |
|---|---:|
| Loan | **88.49%** |
| Cybersecurity | **88.00%** |
| Prerequisites | **98.33%** |
| Hard veto | **96.74%** |
| Conflicting evidence | **90.00%** |
| Temporal | 81.50% |
| Numerical | 73.95% |
| Objective changes | 31.15% |

Per-class F1 on the application reference: YES **85.14%**, NO **83.93%**, TBD **95.62%**.

EvaluatorDPT improved over the prior frozen checkpoint by **+22.86 points**, with a paired scenario-family bootstrap 95% CI of **[+20.08,+25.66]**.

## Established reasoning skills

| Reasoning family | Macro-F1 |
|---|---:|
| Abductive | **100.00%** |
| Analogical | **100.00%** |
| Causal / counterfactual | **100.00%** |
| Commonsense | **100.00%** |
| Inductive | **100.00%** |
| Response judging | **100.00%** |
| Temporal | 77.52% |
| Numerical / quantitative | 75.97% |
| Probabilistic uncertainty | 75.52% |

EvaluatorDPT scored **90.93%** versus **90.65%** for Strands. The paired difference is **+0.28 points**, 95% CI **[-2.23,+2.72]**; the systems are statistically unresolved overall.

## Same-record application comparison

| System | Macro-F1 |
|---|---:|
| **EvaluatorDPT** | **88.23%** |
| Strands Decider 2B | 78.82% |
| HUMMBL Decision-0 | 23.76% |
| Decima Agent 2.3 | 20.56% |

EvaluatorDPT minus Strands is **+9.41 points**, 95% CI **[+6.14,+12.79]**.

## Auxiliary outputs and runtime boundary

EvaluatorDPT preserves ten V10 and twenty-eight E28 continuous activations. Native Micro-F1 is **3.25%** for V10 and **33.11%** for E28 on their registered validation sets. Current-checkpoint runtime calibration has not been performed and is not implied by any result above.

## Limitations

- Both 900-record references were previously examined and use AI-reviewed labels.
- Same-record competitor results use an adapted Context + Objective → YES/NO/TBD contract rather than each system's native benchmark.
- Objective-conditioned application decisions remain the clearest measured weakness.
- The registered evaluation path uses one 128-token window; long-context equivalence remains outside this evidence.
