# EvaluatorDPT Same-Record Reasoning Comparison

**Classification:** AI-reviewed exploratory reference; not independently human-validated

The current selected EvaluatorDPT checkpoint was executed on the established 900-record, 300-family reasoning reference. Frozen Strands, Decima, and Decision-0 predictions were reused byte-for-byte. All systems use the same gold labels and unrestricted YES / NO / TBD scoring.

## Overall

| System | Macro-F1 | Accuracy |
|---|---:|---:|
| Strands Decider 2B | **90.65%** | **90.44%** |
| EvaluatorDPT | **90.29%** | 90.33% |
| HUMMBL Decision-0 | 29.47% | 40.11% |
| Decima Agent 2.3 | 25.44% | 33.33% |

## Reasoning families

| Reasoning family | EvaluatorDPT | Strands | Decima | Decision-0 |
|---|---:|---:|---:|---:|
| Abductive | **100.00%** | 68.59% | 31.11% | 18.33% |
| Analogical | **100.00%** | 98.41% | 28.00% | 42.09% |
| Causal / counterfactual | **100.00%** | 91.73% | 33.53% | 40.08% |
| Commonsense | **100.00%** | **100.00%** | 19.24% | 19.90% |
| Inductive | **100.00%** | 97.78% | 21.57% | 35.75% |
| Numerical / quantitative | 68.33% | **97.79%** | 26.30% | 16.76% |
| Probabilistic uncertainty | 77.68% | **100.00%** | 15.49% | 16.67% |
| Response judging | **100.00%** | 85.92% | 24.38% | 38.50% |
| Temporal | **78.45%** | 78.27% | 19.73% | 27.42% |

## Statistical comparison

| Comparison | Macro-F1 difference | Paired family-bootstrap 95% CI |
|---|---:|---:|
| EvaluatorDPT minus Strands | -0.36 points | [-3.03,+2.23] |
| EvaluatorDPT minus Decima | +64.85 points | [+62.07,+67.61] |
| EvaluatorDPT minus Decision-0 | +60.82 points | [+58.30,+63.40] |

EvaluatorDPT and Strands are statistically unresolved overall on this reference. EvaluatorDPT's principal competitive gaps are numerical/quantitative reasoning and probabilistic uncertainty. The base Decision Head was used directly; runtime calibration, downstream decoding, and policy steering were excluded.
