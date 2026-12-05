# Labs and frontier discovery

Follow research programs through the artifacts they produce, not just institutional names or headline models. The canonical [FKEN STEM Teams](https://github.com/JadanPoll/FKEN.Ecosystem/tree/main/Resources/STEM_Teams) and [People](https://github.com/JadanPoll/FKEN.Ecosystem/tree/main/Resources/People) shelves contain organizational and researcher records.

| Research program | Primary entry point | What to examine |
|---|---|---|
| OpenAI | [Research](https://openai.com/research/), [FKEN](https://github.com/JadanPoll/FKEN.Ecosystem/blob/main/Resources/STEM_Teams/AI.OpenAI.json) | New model capabilities, reasoning, evaluations, human–agent interfaces; distinguish published evidence from inaccessible internals. |
| Anthropic | [Research](https://www.anthropic.com/research), [Transformer Circuits](https://transformer-circuits.pub/) | Causal interventions, feature representations, agent behavior and evaluation design. |
| Google DeepMind | [Research](https://deepmind.google/research/) | Search and learning systems, scientific discovery, reasoning and multimodal agents. |
| Ai2 | [OLMo](https://allenai.org/olmo), [code](https://github.com/allenai/OLMo) | Training data, intermediate checkpoints, learning trajectories and post-training; unusually inspectable open-model research. |
| DeepSeek | [Repositories](https://github.com/deepseek-ai), [FKEN](https://github.com/JadanPoll/FKEN.Ecosystem/blob/main/Resources/STEM_Teams/AI.DeepSeek.json) | Mixture-of-experts, training efficiency, reasoning and infrastructure. |
| Qwen | [Repositories](https://github.com/QwenLM), [FKEN](https://github.com/JadanPoll/FKEN.Ecosystem/blob/main/Resources/STEM_Teams/AI.Alibaba_Qwen.json) | Model families, compact checkpoints, coding, multilingual and tool capabilities. |
| Prime Intellect | [Research](https://www.primeintellect.ai/), [FKEN](https://github.com/JadanPoll/FKEN.Ecosystem/blob/main/Resources/STEM_Teams/AI.Prime_Intellect.json) | Distributed training, RL environments and infrastructure. |
| Sakana AI | [Research](https://sakana.ai/), [FKEN](https://github.com/JadanPoll/FKEN.Ecosystem/blob/main/Resources/STEM_Teams/AI.Sakana_AI.json) | Evolution, model composition and automated scientific experiments. |
| EleutherAI | [Repositories](https://github.com/EleutherAI) | Open training, evaluation and interpretability tooling. |

## Independent builders and research communication

| Source | Discovery value |
|---|---|
| [Andrej Karpathy's repositories](https://github.com/karpathy), [X](https://x.com/karpathy), [website](https://karpathy.ai/) | Small executable models, training and inference systems, experiments that can be read or modified end to end. See [training](../Operation/Training.md). |
| [Nathan Lambert / Interconnects](https://www.interconnects.ai/), [FKEN](https://github.com/JadanPoll/FKEN.Ecosystem/blob/main/Resources/People/AI.Nathan_Lambert.json) | Follow post-training, open models, incentives and the changing research ecosystem. |
| [Simon Willison's weblog](https://simonwillison.net/), [GitHub](https://github.com/simonw) | Concrete experiments with model APIs, local models, structured outputs and tool use. |
| [François Chollet / ARC](https://arcprize.org/), [FKEN](https://github.com/JadanPoll/FKEN.Ecosystem/blob/main/Resources/People/AI.Francois_Chollet.json) | Generalization, abstraction and evaluation of unfamiliar tasks. |

## Finding developments worth investigating

Prefer release notes, papers, model cards, repositories, demos and researcher posts that link to primary artifacts. Useful feeds: [Hugging Face papers](https://huggingface.co/papers), [arXiv cs.CL](https://arxiv.org/list/cs.CL/recent), [arXiv cs.LG](https://arxiv.org/list/cs.LG/recent), [GitHub releases](https://github.com/). X is a discovery channel, not proof; use a source list of researchers and labs rather than trying to archive their entire timelines.

When something matters, record the date, primary source, what changed, why it opens a capability, and the smallest useful reproduction or investigation. Record it in the relevant section; do not maintain a second copy here. No automated news collection is configured.

Potential first investigations: trace a capability across OLMo intermediate checkpoints; reproduce a small open post-training experiment; contrast a public reasoning benchmark with held-out task variations. These are proposals, not completed results.
