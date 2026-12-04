# EvaluatorDPT

**Auditable Operational Decision Infrastructure for Governed AI Systems**

## EvaluatorDPT

**Multiple decision specialties. One EvaluatorDPT model.**

EvaluatorDPT accepts **Context + Objective** and returns native **YES / NO / TBD** probabilities plus 38 raw Values and Emotion signals. The selected checkpoint is frozen privately; model weights and tokenizer artifacts are not distributed here.

| Current evidence | Result | Status |
|---|---:|---|
| Targeted quantitative, uncertainty and temporal evaluation | **77.67% Macro-F1** (900 records) | Verified exploratory |
| Paired improvement over the prior frozen checkpoint | **+14.80 points**; 95% CI [+12.01, +17.63] | Verified |
| Current reasoning benchmark | **96.33% Macro-F1** | Verified |
| Same-record cross-model reasoning reference | **90.29% Macro-F1** (900 records) | Verified exploratory |
| Optional 38-to-3 runtime Decision agreement | **92.99%** (3,795 records) | Verified |

The Macro-F1 results use the native Decision head. The optional runtime result is agreement with the frozen EvaluatorDPT Decision—not gold-label accuracy—and is excluded from base-model F1.

### Target reasoning skills

| Skill | Macro-F1 |
|---|---:|
| Numerical / quantitative | **71.59%** |
| Probabilistic uncertainty | **82.90%** |
| Temporal validity | **76.96%** |

The 900-record evaluation is an AI-reviewed exploratory reference, not independently human-validated ground truth.

### Capability coverage

| Specialty | EvaluatorDPT | Status |
|---|---|---|
| Native governed reasoning | YES / NO / TBD plus family-separated skill results | Verified |
| Raw Values and Emotion evidence | Native V10 + E28 continuous outputs | Supported |
| Quantitative, uncertainty and temporal decisions | **77.67% Macro-F1** on 900 targeted records | Verified exploratory |
| Evidence-based response judging | 100.00% on the established reasoning reference | Verified reference |
| Broad typed selection and long-context equivalence | Additional development required | Planned — Capability enhancement |

## Current Same-Record Cross-Model Reference

The current selected EvaluatorDPT checkpoint was scored on the established 900-record reasoning reference. Frozen competitor predictions were reused unchanged; no competitor inference was repeated.

| System | Macro-F1 on the established 900-record reference |
|---|---:|
| Strands Decider 2B | **90.65%** |
| EvaluatorDPT | **90.29%** |
| Decima Agent 2.3 | 25.44% |
| HUMMBL Decision-0 | 29.47% |

EvaluatorDPT minus Strands is **-0.36 points**, with a paired scenario-family bootstrap 95% interval of **[-3.03,+2.23]**. The systems are statistically unresolved overall on this reference. EvaluatorDPT reached 100% Macro-F1 on abductive, analogical, causal/counterfactual, commonsense, inductive, and response-judging families. This remains exploratory evidence and does not replace native competitor benchmarks.

## Public Scope

This repository documents a decision layer that:

- emits bounded decision distributions for governed routing
- separates model outputs from deployment-time control policy
- supports deferral, escalation, and fallback handling
- preserves auditable runtime decisions and policy versions
- exposes reproducible evaluation and documentation artifacts

The repository does not publish weights, private datasets, predictions, private theory drafts, internal naming systems, or unpublished framework materials.

## What the Release Demonstrates

| Capability | Status | Public description |
|---|---|---|
| Bounded decision output | Supported | Constrained YES / NO / TBD output suitable for governed routing |
| Uncertainty-aware routing | Supported | Supports defer / escalate behavior instead of forced automation |
| Policy-separable deployment | Supported | Runtime control can change without retraining the checkpoint |
| Confidence and calibration evidence | Verified | Supports operational review and threshold selection |
| Values and Emotion signals | Supported | Native V10 + E28 raw activations are preserved without thresholding away signal strength |

## Operational Positioning

EvaluatorDPT is intended for governed AI workflows such as compliance and risk review, moderation escalation, enterprise approval routing, human-in-the-loop triage, and controlled workflow gating. It is not a standalone decision authority.

## Repository Map

| Area | Location |
|---|---|
| Model card | `model_card/MODEL_CARD.md` |
| Evaluation summary | `evaluation/` |
| Established competitive evidence | `competitive-comparison/c11/` |
| Governance policy | `governance/` |
| Data schema | `data_schema/` |
| Reproducibility commands | `reproducibility/` |
| Dataset source notes | `docs/dataset/` |

## License

- Repository code and documentation: MIT, see `LICENSE`.
- Model artifacts are private and are not distributed from this repository.
- Training data is not redistributed here; source datasets remain governed by their original licenses and terms.
