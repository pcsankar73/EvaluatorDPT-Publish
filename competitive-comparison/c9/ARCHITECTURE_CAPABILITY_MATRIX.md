# Architecture and Capability Matrix

| System | Architecture and output | Primary specialty | Delivery |
|---|---|---|---|
| **EvaluatorDPT S12C9** | BERT-base shared encoder; YES/NO/TBD + 10 Values + 28 Emotion signals | Governed reasoning, evidence sufficiency, policy decisions, explicit deferral | Managed REST/API; private weights |
| **Decima Agent 2.3** | 321M local decision model; calibrated probabilities over task options | Coding-agent gates, commands, secrets, routing | Public INT8 ONNX local runtime |
| **HUMMBL Decision-0 0.1.1** | ~71M DeBERTa-v2 classifier; allow/deny/escalate | Policy, evidence, task, and action governance | Public Hugging Face/Python runtime |
| **Strands Decider 2B Hobson v21** | Qwen3.5-2B LoRA + typed readout; yes/no, choice, score | Typed candidate selection, routing, ranking, and evaluation | Public CLI, Python, and local HTTP |

## EvaluatorDPT differentiator

EvaluatorDPT combines a bounded three-way Decision, 38 raw Values and Emotion signals, a governed runtime pattern, auditability, and a managed integration path in one product model.

Candidate selection, tool routing, extraction, ordinal scoring, and long-context native equivalence remain planned capability enhancements. EvaluatorDPT should not be presented as already equivalent to every specialist interface.

Official competitor sources:

- <https://huggingface.co/amyrmahdy/decima-agent>
- <https://huggingface.co/hummbl-hf/decision-0>
- <https://huggingface.co/StrandsAgents/strands-decider-2B-hobson-v21>
