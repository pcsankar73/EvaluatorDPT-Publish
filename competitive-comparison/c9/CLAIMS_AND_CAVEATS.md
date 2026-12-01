# Claims and Caveats

## Approved

- “Multiple decision specialties. One EvaluatorDPT model.”
- “EvaluatorDPT emits native YES/NO/TBD probabilities plus 38 raw Values and Emotion signals.”
- “EvaluatorDPT provides a managed API and integration-support path.”
- Use each measured result only with its dataset name and record count.
- Describe reciprocal competitor results as frozen-adapter same-record tests, not native competitor benchmark scores.

## Required caveats

- Same-case competitor comparisons are exploratory and use multi-AI reference labels.
- Cross-model adapter results measure transfer under the stated adapter; they do not establish universal superiority.
- The 37.66% C9 result is **JevBench-adapted**, not a native JevBench score.
- The 91.91% 38→3 result is agreement with C9's Decision output, not gold-label accuracy.
- Strands was not successfully reproduced on the T4 environment.
- V10/E28 raw signals are preserved, but native hard-threshold F1 remains limited.

## Do not claim

- EvaluatorDPT beats every competitor overall.
- 95.50% is universal accuracy.
- EvaluatorDPT is cheaper than freely downloadable open-source model artifacts.
- Values and Emotion outputs are human-validated explanations.
