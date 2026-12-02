# Claims and Caveats

## Approved

- “Multiple decision specialties. One EvaluatorDPT model.”
- “EvaluatorDPT emits native YES/NO/TBD probabilities plus 38 raw Values and Emotion signals.”
- “EvaluatorDPT provides a managed API and integration-support path.”
- Use each measured result only with its dataset name and record count.
- Describe competitor results as same-record frozen-adapter tests or competitor-native diagnostics, as applicable.

## Required caveats

- Same-case competitor comparisons are exploratory and use reviewed multi-AI reference labels.
- Cross-model adapter results measure transfer under the stated adapter; they do not establish universal superiority.
- The 38.10% C10 result is **adapted JevBench accuracy**, not Macro-F1 or a native JevBench score.
- Strands was not successfully reproduced on the T4 environment.
- C10 model-selection metrics exclude runtime calibration, policy steering, feedback bias, and downstream decoding.
- The optional C10 38-to-3 runtime's 92.75% result is agreement with the frozen C10 Decision, not gold-label accuracy.
- V10/E28 raw signals are preserved, but they are not human-validated explanations.

## Do not claim

- EvaluatorDPT beats every competitor overall.
- 94.89% is universal accuracy or performance.
- EvaluatorDPT's adapted JevBench result is directly comparable with Strands' native published score.
- EvaluatorDPT is cheaper than freely downloadable open-source artifacts.
- Values and Emotion outputs independently prove why the model made a decision.

