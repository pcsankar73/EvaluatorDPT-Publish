# Architecture and Capability Matrix

| System | Architecture and output | Primary specialty | Delivery |
|---|---|---|---|
| **EvaluatorDPT S12C10** | BERT-base shared encoder; YES/NO/TBD + 10 Values + 28 Emotion signals | Governed reasoning, evidence sufficiency, policy decisions, explicit deferral | Managed REST/API; private weights |
| **Decima Agent 2.3** | 321M local decision model; calibrated probabilities over task options | Coding-agent gates, commands, secrets, routing | Public INT8 ONNX local runtime |
| **HUMMBL Decision-0 0.1.1** | ~71M DeBERTa-v2 classifier; allow/deny/escalate | Policy, evidence, task, and action governance | Public Hugging Face/Python runtime |
| **Strands Decider 2B Hobson v21** | Qwen3.5-2B LoRA + typed readout; yes/no, choice, score | Typed candidate selection, routing, ranking, and evaluation | Public CLI, Python, and local HTTP |

## EvaluatorDPT differentiator

EvaluatorDPT combines a bounded three-way Decision, 38 raw Values and Emotion signals, a governed runtime pattern, auditability, and a managed integration path in one model.

| Capability | EvaluatorDPT evidence | Status |
|---|---|---|
| Governed YES/NO/TBD reasoning | 94.89% Macro-F1 on the sealed C10 holdout | Verified |
| Command and read-only boundaries | 98.33% Macro-F1 on the 180-record same-case diagnostic | Verified |
| Evidence sufficiency and policy application | 100.00% Macro-F1 on the 120-record same-case diagnostic | Verified |
| Raw Values and Emotion signals | Native V10 + E28 continuous outputs | Supported |
| Optional calibrated runtime | 92.75% agreement with frozen C10 Decision across 3,795 records | Verified |
| Bounded routing and tool selection | 100.00% Macro-F1 on 90 reviewed C10 skill records | Verified |
| Native long-context and broad typed-selection equivalence | Additional work required | Planned — Capability enhancement |

Official competitor sources:

- <https://huggingface.co/amyrmahdy/decima-agent>
- <https://huggingface.co/hummbl-hf/decision-0>
- <https://huggingface.co/StrandsAgents/strands-decider-2B-hobson-v21>

