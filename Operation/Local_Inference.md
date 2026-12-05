# Running LLMs locally

Goal: obtain useful output from an actual local model, then understand the memory, runtime and device boundaries rather than merely installing a chatbot.

FKEN: [on-device project](https://github.com/JadanPoll/FKEN.Ecosystem/blob/main/Projects/AI.Open_Source_Model_On_Device.json), [surrounding project landscape](https://github.com/JadanPoll/FKEN.Ecosystem/blob/main/Projects/AI.Open_Source_Model_On_Device.Survey.json), [model-selection survey](https://github.com/JadanPoll/FKEN.Ecosystem/blob/main/Resources/Surveys/AI.HF_Local_Open_Weight_Models_2026.json).

## Choose the execution route

| Environment | Starting implementation | Important distinction |
|---|---|---|
| Browser / iPadOS Safari | [WebLLM](https://webllm.mlc.ai/docs/user/get_started.html) | WebGPU-backed browser execution. Check adapter availability, supported model and memory; browser support alone does not imply successful inference. |
| Native iOS/iPadOS development | [llama.cpp SwiftUI sample](https://github.com/ggml-org/llama.cpp/tree/master/examples/llama.swiftui) | Native app route, not something iSH automatically exposes. Building the sample requires an appropriate Apple development toolchain. |
| iSH | [iSH](https://github.com/ish-app/ish), [llama2.c](https://github.com/karpathy/llama2.c) | Emulated x86 Linux userland; start with a tiny CPU-only workload. Expect constraints; do not assume native GPU access. |
| Desktop/remote shell | [llama.cpp](https://github.com/ggml-org/llama.cpp), [Ollama](https://github.com/ollama/ollama) | Native CPU or available accelerator; remote shell is not device-local inference. |
| NVIDIA GPU server | [vLLM](https://github.com/vllm-project/vllm) | Serving and concurrency rather than the smallest single-user device. |

## First practical experiment: browser inference on the actual device

1. Open the [official WebLLM project](https://github.com/mlc-ai/web-llm) and its examples. Try a small model supported by its current catalog. Check available storage and download size before fetching weights.
2. On the target browser, inspect whether WebGPU exists and whether requesting an adapter succeeds. In a JavaScript console on a secure origin:

```js
(async () => {
  const adapter = await navigator.gpu?.requestAdapter();
  console.log({ webGPU: !!navigator.gpu, adapter: !!adapter,
    limits: adapter ? { maxBufferSize: adapter.limits.maxBufferSize,
      maxStorageBufferBindingSize: adapter.limits.maxStorageBufferBindingSize } : null });
})().catch(console.error);
```

3. Load the chosen model and send a known short prompt and a real personal workflow prompt. Observe download time, loading errors, first-token delay, decode speed and whether a second prompt works.
4. After weights are loaded, disconnect networking and generate a fresh prompt in the same session. Record whether inference continues; a page reload is a separate test of cached assets and initialization.
5. If it fails, discriminate unsupported adapter, weight download, memory allocation, model compatibility, shader compilation or page termination. Try a smaller model only when evidence indicates resource pressure.

This experiment has not been executed on the target iPad. A successful adapter probe alone is not proof of model execution.

## Desktop baseline

Build llama.cpp following its [build guide](https://github.com/ggml-org/llama.cpp/blob/master/docs/build.md), obtain a compatible GGUF model from a primary model card or trusted conversion, then use:

```sh
./build/bin/llama-cli -m /path/to/model.gguf -p "Explain a cache miss in two sentences." -n 64
./build/bin/llama-bench -m /path/to/model.gguf
```

Check the selected revision's help for flags and backend options. Record the actual backend rather than assuming requested acceleration occurred.

## Investigations once inference works

- With the same model, how much does increasing context length change memory and prefill time?
- Does quantization sacrifice ability on the tasks I care about, or mostly change low-value output variation?
- Can my own application use the same local inference engine through a stable API?
- When does offloading to a remote device improve total time to useful output enough to justify the dependency?
