# Training and modifying LLMs

A progression through working implementations, from mechanisms that fit in one's head to real training systems. Choose the cheapest surface that exposes the phenomenon; do not train a large model merely to learn a mechanism.

| Implementation | Operational contact |
|---|---|
| [micrograd](https://github.com/karpathy/micrograd) | Backpropagation and an inspectable scalar computation graph. |
| [microgpt](https://github.com/karpathy/microgpt) | Minimal language model training and generation; inspect parameters, loss, gradients and sampled tokens. |
| [nanoGPT](https://github.com/karpathy/nanoGPT) | Compact PyTorch transformer training; historical reference. [FKEN record](https://github.com/JadanPoll/FKEN.Ecosystem/blob/main/Resources/Repositories/AI.nanoGPT.json). |
| [nanochat](https://github.com/karpathy/nanochat) | Tokenizer, pretraining, post-training, evaluation and chat in one project; meaningful full runs depend on compute. [FKEN record](https://github.com/JadanPoll/FKEN.Ecosystem/blob/main/Resources/Repositories/AI.nanochat.json). |
| [llama2.c](https://github.com/karpathy/llama2.c) | Compare PyTorch training with a small C inference implementation. |
| [llm.c](https://github.com/karpathy/llm.c) | Inspect C/CUDA training, memory layout and GPU kernels against a reference. |
| [OLMo](https://github.com/allenai/OLMo) | Study actual training data, checkpoints, configuration and evaluations rather than reproducing a full expensive pretraining run. |
| [Open Instruct](https://github.com/allenai/open-instruct) | Inspect post-training datasets and methods; compare instruction-following changes under controlled conditions. |

## First run: change a tiny model and observe learning

Use microgpt or a small nanoGPT configuration. Read its current instructions and pin a revision. Run the reference configuration before editing. Prepare a small corpus with repeated structure and reserve held-out examples.

- Record initial and final loss plus generated samples with fixed evaluation prompts.
- Compare against a simple frequency or n-gram baseline, not only the untrained model.
- Change one consequential variable (context length, training data composition or model capacity). Compare held-out behavior, not just training loss.
- Trace one forward/backward update in the implementation. Check whether the proposed explanation predicts the observed change.
- Keep runtime, random seed, data split, exact command and failure logs.

A small model learning its corpus does not establish reasoning or generalization. A second investigation could inspect checkpoints from an actual open model or compare a C/CUDA training iteration with a PyTorch implementation at matched inputs. No training experiments have yet been executed in this repository.
