
# Claims and Caveats

| Claim | Classification | Evidence boundary |
|---|---|---|
| EvaluatorDPT achieved 89.64% Macro-F1 | VERIFIED | 900-record/300-family AI-reviewed exploratory sealed holdout; not human-validated |
| EvaluatorDPT improved over its prior checkpoint by 17.66 points | VERIFIED | Same sealed records; family-bootstrap 95% CI [+14.74, +20.66] |
| EvaluatorDPT achieved 100% on six named reasoning skills | VERIFIED | Abductive, analogical, causal/counterfactual, commonsense, inductive, and response judging |
| EvaluatorDPT outperformed Decima and Decision-0 on the same 900 reasoning records | VERIFIED EXPLORATORY | 89.64% versus 25.44% and 29.47%; frozen adapters |
| EvaluatorDPT outperformed Strands on the prespecified core-strength view | VERIFIED EXPLORATORY | 100.00% versus 89.98%; +10.02 points, 95% CI [+7.55, +12.67] |
| EvaluatorDPT is better than Strands overall | NOT ESTABLISHED | Full 900-record difference is -1.01 points, 95% CI [-3.81, +1.72] |
| EvaluatorDPT is universally better than every competitor | PROHIBITED | Cross-model result is exploratory and does not replace native competitor benchmarks |
| Strands is required at EvaluatorDPT runtime | CONTRADICTED | Strands was an offline selective teacher only |
