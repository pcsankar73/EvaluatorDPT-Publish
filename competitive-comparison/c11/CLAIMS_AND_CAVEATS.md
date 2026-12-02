
# Claims and Caveats

## Supported

- S12C11 reached **89.64% Macro-F1** on its sealed 900-record, 300-family exploratory holdout.
- On those same records, C11 improved over frozen C10 by **+17.66%**, with family-bootstrap 95% CI **[14.74%, 20.66%]**.
- C11 emits native YES/NO/TBD probabilities plus all 38 raw V10/E28 activations.
- The optional calibrated 38→3 runtime reached **91.49% agreement** with the frozen C11 Decision; this is not gold-label accuracy.

## Boundaries

- The sealed labels are AI-reviewed exploratory semantic labels, not independently validated human ground truth.
- The competitor matrix is family-aligned across different record sets; it is not one universal head-to-head benchmark.
- “Not measured” cells must remain unfilled unless a verified evaluation is completed.
- C11 model-selection F1 excludes calibrated runtime steering, runtime calibration, downstream decoding, feedback bias, and policy controls.
- The runtime preserves raw Decision and V10/E28 logits and remains excluded from base-model F1.
- Numerical, probabilistic, and temporal cases remain C11's weakest measured reasoning families.
