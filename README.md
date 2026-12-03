# EvaluatorDPT

**Auditable Operational Decision Infrastructure for Governed AI Systems**

## EvaluatorDPT

**Multiple decision specialties. One EvaluatorDPT model.**

EvaluatorDPT accepts **Context + Objective** and returns native **YES / NO / TBD** probabilities plus 38 raw Values and Emotion signals. The selected checkpoint is frozen under SHA-256 `af18f48aff21aca944f52a68d7879df2932f3934231996bdf47b1cc952cc47d2`.

| Evidence | Result | Status |
|---|---:|---|
| New sealed EvaluatorDPT reasoning holdout | **89.64% Macro-F1** (900 records) | Verified |
| Paired improvement over prior checkpoint | **+17.66%**; 95% CI [14.74%, 20.66%] | Verified |
| Current reasoning retention | **95.83% Macro-F1** | Verified |
| Optional 38-to-3 runtime Decision agreement | **91.49% agreement** (3,795 records) | Verified |

The Macro-F1 results use the native Decision head. The optional runtime result is agreement with the frozen EvaluatorDPT Decision—not gold-label accuracy—and is excluded from base-model F1.

### Capability coverage

| Specialty | EvaluatorDPT | Status |
|---|---|---|
| Native governed reasoning | YES / NO / TBD plus family-separated skill results | Verified |
| Raw Values and Emotion evidence | Native V10 + E28 continuous outputs | Supported |
| Response judging | **100.00% Macro-F1** on 99 EvaluatorDPT sealed records | Verified |
| Numerical and temporal reasoning | **72.85% / 78.39% Macro-F1** | Capability enhancement |
| Broad typed selection and long-context equivalence | Additional development required | Planned — Capability enhancement |

The earlier prior checkpoint same-record Decima and Decision-0 diagnostics remain preserved as historical lineage evidence. The current EvaluatorDPT package adds a complete family-aligned table across EvaluatorDPT, Strands, Decima, and Decision-0 without filling unmeasured cells.

## Public Scope

This repository documents a production-oriented decision layer that:

- emits bounded decision distributions for governed routing
- separates model outputs from deployment-time control policy
- supports deferral, escalation, and fallback handling
- preserves auditable runtime decisions and policy versions
- exposes reproducible evaluation and documentation artifacts

The repository does not publish private theory drafts, internal naming systems, or unpublished framework materials.

## What the Release Demonstrates

| Capability | Status | Public description |
|---|---|---|
| Bounded decision output | Supported | Constrained YES / NO / TBD output suitable for governed routing |
| Uncertainty-aware routing | Supported | Supports defer / escalate behavior instead of forced automation |
| Policy-separable deployment | Supported | Runtime control can change without retraining the checkpoint |
| Confidence and calibration evidence | Verified | Supports operational review and threshold selection |
| Values and Emotion signals | Supported | Native V10 + E28 raw activations are preserved without thresholding away signal strength |

## Operational Positioning

EvaluatorDPT is intended for governed AI workflows such as:

- compliance and risk review
- moderation escalation
- enterprise approval routing
- human-in-the-loop triage
- controlled workflow gating

The central operational pattern is separation between model distribution and deployment policy. The checkpoint produces bounded outputs. A recorded runtime policy determines when to approve, reject, defer, or escalate. This design supports controlled automation while preserving auditability.

## Public Evidence Position

The repository records evaluation evidence for the selected current EvaluatorDPT research checkpoint. No model weights, configuration, or tokenizer artifacts are distributed here. The primary public claim is operational: bounded routing, governed fallback behavior, policy-separable deployment, and auditable decision handling.

Release-specific metrics, calibration summaries, ablations, and robustness notes are maintained under `evaluation/` and the model card.

## Repository Map

| Area | Location |
|---|---|
| Model card | `model_card/MODEL_CARD.md` |
| Evaluation summary | `evaluation/` |
| Current competitive evidence | `competitive-comparison/c11/` |
| Governance policy | `governance/` |
| Data schema | `data_schema/` |
| Reproducibility commands | `reproducibility/` |
| Dataset source notes | `docs/dataset/` |

## Public Release Notes

This repository is a curated public release. It is intended to show the operational model, evaluation artifacts, governance pattern, and reproducibility surface needed to understand and assess the released system without disclosing unpublished internal research materials.

## License

- Repository code and documentation: MIT, see `LICENSE`.
- Model artifacts are private and are not distributed from this repository.
- Training data is not redistributed in this repository. Source datasets remain governed by their original licenses and terms.
