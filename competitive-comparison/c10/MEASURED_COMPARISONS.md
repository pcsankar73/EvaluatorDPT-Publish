# Measured Comparisons

## Selected-checkpoint evidence

| Frozen evaluation | Records | S12C9 | EvaluatorDPT S12C10 | Difference |
|---|---:|---:|---:|---:|
| Sealed C10 holdout | 900 | 93.76% Macro-F1 | **94.89% Macro-F1** | **+1.12 points**, 95% family CI [+0.12, +2.22] |
| Fixed reasoning-retention suite | 600 | **95.50% Macro-F1** | 95.17% Macro-F1 | -0.33 points |
| DS-L Decision/NLI | 44,597 | **78.18% Macro-F1** | 77.52% Macro-F1 | -0.66 points |

The sealed comparison selected S12C10. The fixed reasoning and DS-L results document retained capability and small measured regressions rather than hiding them.

## Frozen same-case competitor diagnostics

| Reviewed diagnostic | Records | EvaluatorDPT S12C10 | Decima | Decision-0 |
|---|---:|---:|---:|---:|
| Command governance, read-only boundaries, and secret detection | 180 | **98.33% Macro-F1** | 26.46% | 44.44% |
| Evidence sufficiency and policy application | 120 | **100.00% Macro-F1** | 20.05% | 67.74% |

These are exploratory same-record comparisons using frozen adapters and reviewed reference labels. They are not universal product rankings.

## Competitor-native and published context

| Evaluation | EvaluatorDPT S12C10 | Comparator | Interpretation |
|---|---:|---:|---|
| Decima AgentBench Fresh, 40 records | 54.68% Macro-F1 | **Decima 91.09%** | Decima leads on its native specialist benchmark |
| Adapted JevBench, 231 records | 38.10% adapted accuracy | Strands published native 76.19% | Not head-to-head; runtimes and context handling differ |
| Adapted JevBench lossless ≤128 slice, 120 records | 37.50% adapted accuracy | — | C10 result without the adapter's overlength truncation |

The 38.10% result must be called the **C10 JevBench-adapted accuracy**. The preserved adapter truncated 111 overlength records. Strands was not reproduced on the T4 environment, so no same-runtime Strands score is claimed.

## EvaluatorDPT evidence context

| Dataset | Records | EvaluatorDPT S12C10 |
|---|---:|---:|
| Sealed C10 reasoning holdout | 900 | **94.89% Macro-F1** |
| C10 reasoning development | 900 | **94.66% Macro-F1** |
| Fixed reasoning-retention suite | 600 | **95.17% Macro-F1** |
| DS-L Decision/NLI | 44,597 | **77.52% Macro-F1** |
| Historical domain/reasoning | 5,550 | **62.65% Macro-F1** |
| Unified domain mix | — | **47.39% Macro-F1** |
| Optional 38-to-3 runtime vs C10 Decision | 3,795 | **92.75% agreement** |

Results are dataset-specific. Runtime agreement is not gold-label accuracy. Numerical-threshold and temporal-validity reasoning remain the clearest measured C10 skill gaps.

