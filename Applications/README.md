# Interesting applications and capability discovery

The objective is not a list of AI products but exposure to surprising *working arrangements* of models, tools, data and people that could unlock new projects.

## Existing case populations

- [FKEN Cool Uses of AI](https://github.com/JadanPoll/FKEN.Ecosystem/tree/main/Resources/Surveys/Cool_Uses_Of_AI): the existing four-tier survey, covering routine workflows, useful builds, cross-domain unlocks and frontier research. Browse actual cases before adding new ones.
- [Mechanism landscape](https://github.com/JadanPoll/FKEN.Ecosystem/blob/main/Resources/Surveys/Cool_Uses_Of_AI/mechanisms.json): factor applications by what they actually do.
- [Tier 1 generating set](https://github.com/JadanPoll/FKEN.Ecosystem/blob/main/Resources/Surveys/Cool_Uses_Of_AI/Tier1_Generating_Set.json): compose transformations and orchestration capabilities rather than rediscovering vendor variants.
- [Workflow discovery sources](https://github.com/JadanPoll/FKEN.Ecosystem/blob/main/Resources/Surveys/Cool_Uses_Of_AI/Workflow_Discovery_Sources.json): community workflows, code, practitioner evidence and source populations.
- [Cross-domain AI-assisted project portfolio](https://github.com/JadanPoll/FKEN.Ecosystem/blob/main/Projects/Cross_Domain.AI_Assisted_Project_Portfolio.json): related practical projects.

## Seed investigations

| Working reference | Capability to understand | Small successor experiment |
|---|---|---|
| [Karpathy's llm.c](https://github.com/karpathy/llm.c) | Turn model training into an inspectable systems-programming workload. | Trace a training iteration down to kernel execution; compare with PyTorch. |
| [Aider](https://github.com/Aider-AI/aider) | Let an LLM modify an existing codebase while retaining inspectable diffs and feedback. | Repair a real defect in a small repository; compare with and without test feedback. |
| [LLM CLI](https://github.com/simonw/llm) | Compose multiple model providers with shell pipelines and structured data. | Transform a real local document collection with one interchangeable model interface. |
| [Sakana AI's AI Scientist](https://github.com/SakanaAI/AI-Scientist) | Compose experiment generation, execution, evidence and scientific writing. | Reproduce one small experiment loop and inspect whether failed runs alter subsequent choices. |
| [AlphaEvolve](https://deepmind.google/discover/blog/alphaevolve-a-gemini-powered-coding-agent-for-designing-advanced-algorithms/) | Search candidate programs using execution feedback rather than prose alone. | Improve a small algorithm against a held-out evaluator; compare against a non-LLM search baseline. |
| [WebLLM](https://github.com/mlc-ai/web-llm) | Execute a language model inside a browser rather than relying on an inference service. | Run a small supported model on a real device and distinguish downloads, local computation and failure modes. |
| [TransformerLens](https://github.com/TransformerLensOrg/TransformerLens) | Intervene on an actual model's internals rather than merely visualizing its output. | Test whether a specific activation intervention changes a predicted behavior. |

These references are entry points; the successor experiments have not been run. Applications need not be novel research papers: unusual practitioner workflows, hobby projects, technical demos, and clever uses of ordinary models are valuable if they disclose a transferable mechanism.

For each retained example, capture the original artifact, what actually worked, the constituent capabilities, important constraints, and a possible successor. Keep broad case records in FKEN; keep specific reproductions, code, results and failures here.
