# EvaluatorDPT S12C10 Evaluation Summary

Selected checkpoint SHA-256: `2bdd0772c545222e6961b463a9f3bfa4ebcb77e0d34aa16da1b0b9f79b8133b6`.

All scores below use the native model heads. Runtime calibration, policy steering, feedback bias, and downstream decoding are excluded.

## Decision evidence

| Evaluation | Records | Result |
|---|---:|---:|
| Sealed C10 reasoning holdout | 900 | **94.89% Macro-F1** |
| Fixed reasoning-retention suite | 600 | **95.17% Macro-F1** |
| DS-L Decision/NLI | 44,597 | **77.52% Macro-F1** |
| Historical domain/reasoning | 5,550 | **62.65% Macro-F1** |
| Reasoning enhancement | — | **63.39% Macro-F1** |
| Unified domain mix | — | **47.39% Macro-F1** |

The sealed C10 result improved over S12C9 by **+1.12 percentage points**, with a paired family-bootstrap 95% interval of **[+0.12, +2.22]**.

## Auxiliary evidence

| Head | Validation records | Micro average precision |
|---|---:|---:|
| V10 | 713 | **24.56%** |
| E28 non-neutral | 4,385 | **35.12%** |

Raw V10/E28 activations remain available. These results do not establish human-validated explanations.

## Optional runtime calibration

| Evidence | Records | Result |
|---|---:|---:|
| Frozen 38-to-3 probe vs C10 Decision | 3,795 | **92.75% agreement** |
| Frozen 38-to-3 probe vs C10 Decision | 3,795 | **92.63% Macro-F1** |

The supportive, protective, and deliberative profiles reached their registered targets on the bounded runtime validation case. These are agreement and execution checks, not gold-label accuracy or an F1 improvement claim.

## Competitor-facing diagnostics

| Evaluation | EvaluatorDPT S12C10 | Comparator |
|---|---:|---:|
| Decima-aligned same-record diagnostic, 180 records | **98.33% Macro-F1** | Decima 26.46% |
| Decision-0-aligned same-record diagnostic, 120 records | **100.00% Macro-F1** | Decision-0 67.74% |
| Decima AgentBench Fresh, 40 records | 54.68% Macro-F1 | **Decima 91.09%** |
| Adapted JevBench, 231 records | 38.10% adapted accuracy | Strands published native 76.19% |

The adapted JevBench result is not Macro-F1 or a native JevBench score. Strands was not reproduced on the T4 environment.

## Known gaps

- Numerical-threshold reasoning.
- Temporal-validity reasoning.
- Cross-domain and competitor-native transfer.
- Native long-context and broad typed-selection equivalence.

