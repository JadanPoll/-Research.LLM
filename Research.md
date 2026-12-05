# Understanding and engineering language models — research landscape

Initial survey, 2026-12-04. Existing notes contain a Jane Street GitHub link without further scope. Provisional direction: model mechanisms, inference systems and empirical evaluations; preserve the unexplained reference rather than inventing its meaning.

## 1. Research, working implementations and knowledge ecosystems

| Source | What to investigate |
|---|---|
| [Attention Is All You Need](https://arxiv.org/abs/1706.03762) | Transformer architecture. |
| [Transformer Circuits](https://transformer-circuits.pub/) | Mechanistic interpretability research. |
| [TransformerLens](https://github.com/TransformerLensOrg/TransformerLens) | Activation inspection and intervention. |
| [nanoGPT](https://github.com/karpathy/nanoGPT) | Minimal training implementation. |
| [vLLM](https://github.com/vllm-project/vllm) | Serving, batching and memory management. |
| [llama.cpp](https://github.com/ggml-org/llama.cpp) | Local inference and quantization. |
| [lm-evaluation-harness](https://github.com/EleutherAI/lm-evaluation-harness) | Reproducible evaluation. |
| [Jane Street GitHub](https://github.com/janestreet) | Existing repository note; intended connection unresolved. |

These are research entry points, not claims that every implementation has been inspected or reproduced. Pin versions and read primary sources before relying on specific results.

## 2. Investigation possibility landscape

| Territory | Generative question |
|---|---|
| Mechanism | How can a model copy a pattern from earlier tokens even when it has never seen that particular sequence during training? |
| Causality | Can changing one internal activation change a model's answer in the predicted direction without disrupting unrelated behavior? |
| Inference | Why does generating the next token often become memory-bandwidth-bound even when the accelerator has abundant arithmetic throughput? |
| Quantization | Which weight or activation errors actually cause a model to fail a task after compression? |
| Evaluation | How can we distinguish genuine problem-solving from benchmark leakage or superficial pattern matching? |
| Training | What changes when a tiny transformer learns a new algorithm rather than memorizing a dataset? |
| Agent systems | When does tool access improve an agent's actual success rather than merely increase its generated reasoning? |

## 3. First discriminating experiment

Train or inspect a small accessible model on a synthetic sequence task with held-out lengths and patterns. Compare behavior, activation interventions and a simple baseline; report whether the proposed mechanism generalizes. Do not infer frontier-model internals from this small experiment.

## 4. How to extend this research

Start from existing functioning implementations and concrete phenomena. Follow [Operational2](https://github.com/JadanPoll/FKEN.REA_CaseStudies/blob/main/Operational2.md), [Operational2B](https://github.com/JadanPoll/FKEN.REA_CaseStudies/blob/main/Operational2B.md) and [Operation2Bminor](https://github.com/JadanPoll/FKEN.REA_CaseStudies/blob/main/Operation2Bminor.md). Record evidence, assumptions, failed alternatives and reproducible artifacts. Questions should be recognizable as belonging to this project, non-obvious and curiosity-generating; do not turn the survey into a generic topic inventory. No experiments have been executed as part of this initial survey.
