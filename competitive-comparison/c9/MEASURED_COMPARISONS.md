# Measured Comparisons

## Frozen same-case diagnostics

| Reviewed diagnostic | Records | EvaluatorDPT S12C9 | Comparator |
|---|---:|---:|---:|
| Command governance, read-only boundaries, and secret detection | 180 | **98.33% Macro-F1** | Decima 26.46% |
| Evidence sufficiency and policy application | 120 | **100.00% Macro-F1** | Decision-0 67.74% |

These are exploratory frozen same-case comparisons with multi-AI reference labels. They are not universal product rankings.

## Competitor-native and published context

| Evaluation | EvaluatorDPT S12C9 | Comparator | Interpretation |
|---|---:|---:|---|
| Decima AgentBench Fresh, 40 records | 51.47% Macro-F1 | **Decima 91.09%** | Decima leads on its native specialist benchmark |
| JevBench public, 231 records | 37.66% adapted accuracy | Strands published native 76.19% | Not a head-to-head result; runtimes and context handling differ |

EvaluatorDPT's 37.66% result must be called the **C9 JevBench-adapted score**. The frozen adapter processed one candidate at a time and truncated 111 records; Strands' published result is native at 4,096 tokens.

## Reciprocal same-record transfer

| Frozen evaluation | Records | EvaluatorDPT S12C9 | Comparator | C9 difference, 95% family CI |
|---|---:|---:|---:|---:|
| Family-separated reasoning | 600 | **95.50%** | Decima 17.37% | **+78.13** points [+76.10, +80.00] |
| Decima-oriented governance | 180 | **98.33%** | Decision-0 44.44% | **+53.89** points [+49.59, +59.07] |
| Decision-0-oriented policy | 120 | **100.00%** | Decima 20.05% | **+79.95** points [+75.39, +83.33] |
| New C9 challenge set | 604 | **59.13%** | Decima 45.13% | **+13.99** points [+8.31, +19.46] |
| New C9 challenge set | 604 | **59.13%** | Decision-0 16.73% | **+42.39** points [+37.65, +47.00] |

These are exploratory frozen-adapter results, not native competitor benchmarks. They show breadth across the tested contracts, while the competitor-only correct cases identify C9's legitimate-action approval boundary as the main next improvement area.

## EvaluatorDPT evidence context

| Dataset | Records | Macro-F1 |
|---|---:|---:|
| Family-separated reasoning | 600 | **95.50%** |
| Historical reasoning | 1,350 | **89.81%** |
| DS-L retained Decision/NLI | 44,597 | **78.18%** |
| New C9 challenge set | 604 | **59.13%** |

Results are dataset-specific. The challenge-set score is included to show the measured generalization boundary.
