# EvaluatorDPT

**Auditable Operational Decision Infrastructure for Governed AI Systems**

## EvaluatorDPT S12C10

**Multiple decision specialties. One EvaluatorDPT model.**

EvaluatorDPT S12C10 accepts **Context + Objective** and returns native **YES / NO / TBD** probabilities plus 38 raw Values and Emotion signals. The selected checkpoint is frozen under SHA-256 `2bdd0772c545222e6961b463a9f3bfa4ebcb77e0d34aa16da1b0b9f79b8133b6`.

| Evidence | Result | Status |
|---|---:|---|
| Sealed C10 reasoning holdout | **94.89% Macro-F1** (900 records) | Verified |
| Fixed reasoning-retention suite | **95.17% Macro-F1** (600 records) | Verified |
| DS-L Decision/NLI evaluation | **77.52% Macro-F1** (44,597 records) | Verified |
| Optional 38-to-3 runtime Decision agreement | **92.75% agreement** (3,795 records) | Verified |

The three Macro-F1 results are native Decision-head evaluations. The optional 38-to-3 runtime result is agreement with the frozen C10 Decision—not gold-label accuracy—and is excluded from base-model F1.

### Capability coverage

| Specialty | EvaluatorDPT S12C10 | Status |
|---|---|---|
| Command governance and action boundaries | 98.33% Macro-F1 on a 180-record reviewed diagnostic | Verified |
| Evidence sufficiency and policy decisions | 100.00% Macro-F1 on a 120-record reviewed diagnostic | Verified |
| Explicit YES / NO / TBD decisions | Native three-class output | Supported |
| Raw Values and Emotion evidence | Native V10 + E28 outputs | Supported |
| Bounded routing and tool selection | 100.00% Macro-F1 on 90 reviewed C10 skill records | Verified |
| Cross-benchmark typed selection and long-context handling | Additional development required | Planned — Capability enhancement |

EvaluatorDPT is a bounded decision component for AI workflows that require reviewability, controlled automation, and explicit fallback behavior. It is built for governed operational settings where systems must expose uncertainty, preserve routing discipline, and support audit records at deployment time.

This public repository presents EvaluatorDPT as part of a broader approach to dependable AI operations: bounded outputs, versioned runtime control, deployment-time governance, and reproducible evaluation. The repository intentionally focuses on operational artifacts and public validation materials rather than unpublished internal research frameworks.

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

The repository records evaluation evidence for the selected S12C10 research checkpoint. No model weights, configuration, or tokenizer artifacts are distributed here. The primary public claim is operational: bounded routing, governed fallback behavior, policy-separable deployment, and auditable decision handling.

Release-specific metrics, calibration summaries, ablations, and robustness notes are maintained under `evaluation/` and the model card.

## Repository Map

| Area | Location |
|---|---|
| Model card | `model_card/MODEL_CARD.md` |
| Evaluation summary | `evaluation/` |
| Current competitive evidence | `competitive-comparison/c10/` |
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
