# Operation

Move from using hosted assistants to owning increasingly large portions of the model stack.

| Practical objective | Starting point |
|---|---|
| Run an existing model locally | [Local inference](Local_Inference.md) |
| Train or modify a small model | [Training](Training.md) |
| Inspect model mechanisms | [TransformerLens](https://github.com/TransformerLensOrg/TransformerLens), [Transformer Explainer](https://github.com/JadanPoll/FKEN.Ecosystem/blob/main/Resources/STEM_Tools/AI.Transformer_Explainer.json) |
| Serve several concurrent requests | [vLLM](https://github.com/vllm-project/vllm), [inference systems](https://github.com/JadanPoll/FKEN.Ecosystem/blob/main/Domains/AI.Inference_Systems.json) |
| Evaluate behavioral reliability | [lm-evaluation-harness](https://github.com/EleutherAI/lm-evaluation-harness), representative task fixtures and held-out variants |
| Connect models to programs | [LLM CLI](https://github.com/simonw/llm), provider APIs, local HTTP endpoints and explicit tool execution |

Use an existing working implementation first. Preserve model identity, runtime revision, device, configuration, commands, input, observed output and consequential failures alongside each actual experiment. Report time to first token separately from decode throughput; distinguish model quality from system latency.

Do not require every experiment to use the same framework, model, device or harness. Add reusable code only when it eliminates repeated work. Start with the smallest real workload, then move to representative tasks.
