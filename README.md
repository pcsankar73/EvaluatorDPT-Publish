# EvaluatorDPT

**Auditable Operational Decision Infrastructure for Governed AI Systems**

## EvaluatorDPT S12C9

**Multiple decision specialties. One EvaluatorDPT model.**

EvaluatorDPT S12C9 accepts **Context + Objective** and returns native **YES / NO / TBD** probabilities plus 38 raw Values and Emotion signals. The selected checkpoint is frozen under SHA-256 `8050744b1333e2800a16f0e1a3b237e204938e0c2322fbdaed949bf9bb700df0`.

| Evidence | Result | Status |
|---|---:|---|
| Family-separated reasoning suite | **95.50% Macro-F1** (600 records) | Verified |
| New C9 challenge set | **59.13% Macro-F1** (604 records) | Verified |
| Values-and-emotions Decision alignment | **91.91% agreement** (3,795 records) | Verified |

The 91.91% result is agreement between the frozen 38-to-3 runtime and the model's own Decision output; it is not gold-label accuracy.

### Specialized strengths

| Specialty | EvaluatorDPT S12C9 | Status |
|---|---|---|
| Command governance and action boundaries | 98.33% Macro-F1 on the same 180 reviewed cases used for the Decima comparison | Verified |
| Evidence sufficiency and policy decisions | 100.00% Macro-F1 on the same 120 reviewed cases used for the Decision-0 comparison | Verified |
| Explicit YES / NO / TBD decisions | Native three-class output | Supported |
| Raw Values and Emotion evidence | Native V10 + E28 outputs | Supported |
| Candidate selection, routing, extraction and tool selection | JevBench-style skills remain below the specialized Strands result | Planned — Capability enhancement |

Decima and Decision-0 results are exploratory same-case comparisons. The JevBench adapter result is not a native-runtime equivalence claim.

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

The public release includes evaluation evidence for the currently released model lineage, but those numbers are supporting release artifacts rather than the main identity of the repository. The primary public claim is operational: bounded routing, governed fallback behavior, policy-separable deployment, and auditable decision handling.

Release-specific metrics, calibration summaries, ablations, and robustness notes are maintained under `evaluation/` and the model card.

## Repository Map

| Area | Location |
|---|---|
| Model card | `model_card/MODEL_CARD.md` |
| Evaluation summary | `evaluation/` |
| Governance policy | `governance/` |
| Data schema | `data_schema/` |
| Reproducibility commands | `reproducibility/` |
| Dataset source notes | `docs/dataset/` |

## Public Release Notes

This repository is a curated public release. It is intended to show the operational model, evaluation artifacts, governance pattern, and reproducibility surface needed to understand and assess the released system without disclosing unpublished internal research materials.

## License

- Repository code and documentation: MIT, see `LICENSE`.
- Model artifacts: CC BY-NC 4.0 for non-commercial research and evaluation use.
- Training data is not redistributed in this repository. Source datasets remain governed by their original licenses and terms.
