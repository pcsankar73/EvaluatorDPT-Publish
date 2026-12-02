
# Measured Comparisons

## Paired C10 → C11 sealed evaluation

| Frozen evaluation | Records | S12C10 | EvaluatorDPT S12C11 | Difference |
|---|---:|---:|---:|---:|
| New C11 family-separated holdout | 900 | 71.97% | **89.64%** | **+17.66%**, 95% family CI [14.74%, 20.66%] |

C11 corrected 187 C10 errors and introduced 33 regressions on the same frozen records.

## Complete available reasoning-family evidence

| Reasoning family | EvaluatorDPT S12C11 | Strands Decider 2B | Decima Agent 2.3 | HUMMBL Decision-0 |
|---|---:|---:|---:|---:|
| Abductive | 100.00% | 67.32% | Not measured | Not measured |
| Analogical | 100.00% | 98.33% | Not measured | Not measured |
| Causal/counterfactual | 100.00% | 91.53% | Not measured | Not measured |
| Commonsense | 100.00% | 100.00% | Not measured | Not measured |
| Inductive | 100.00% | 98.09% | Not measured | Not measured |
| Numerical/quantitative | 72.85% | 98.67% | 30.50% | 16.67% |
| Probabilistic uncertainty | 67.10% | 100.00% | Not measured | Not measured |
| Response judging | 100.00% | Not measured | 42.34% | 37.57% |
| Temporal | 78.39% | 84.98% | 31.15% | 17.02% |
| Governed domain transfer | Not measured | Not measured | 51.35% | 41.27% |

These are **family-aligned results on different frozen record sets**, not one head-to-head benchmark. “Not measured” means no verified value is available. The table supports capability-specific comparison, not a universal superiority claim.

## Dataset identity

| System | Records | Families | Frozen set |
|---|---:|---:|---|
| EvaluatorDPT S12C11 | 900 | 300 | C11 sealed holdout |
| Strands Decider 2B | 900 | 300 | C11 teacher-eligibility training pool |
| Decima Agent 2.3 | 120 | 40 | C11 exploratory pilot |
| HUMMBL Decision-0 | 120 | 40 | C11 exploratory pilot |

The earlier C10 same-record Decima and Decision-0 diagnostics remain preserved under `../c10/`; they are not silently reassigned to C11.
