---
layout: post
title: "Inkling 2 Mini on Mac: Is 32GB Enough?"
description: "Learn whether Inkling 2 Mini fits your Mac, how its looped model works, which local runtime to choose, and what to test before using agents."
keywords: "Inkling 2 Mini on Mac, Inkling 2 Mini RAM, looped transformer model, Ollama Inkling 2 Mini, local coding model"
date: 2026-11-25
---

**Inkling 2 Mini on Mac officially requires Apple Silicon with at least 32GB of unified memory, but 32GB should be treated as the entry point rather than unlimited headroom.** Released on November 20, 2026, the open-weight model combines text and image input, a roughly 20GB checkpoint, and a looped architecture aimed at coding and tool use. It can run offline, but its long context and agent features still need careful limits.

> **In short:** a 32GB Mac meets the developer's supported minimum. A Mac with more memory gives the operating system, runtime, context cache, and agent tools more room. Start with a short context and one controlled task; do not assume that the advertised one-million-token maximum is a practical default on a laptop.

## What Is Inkling 2 Mini?

[Thinking Machines Lab released Inkling 2 Mini](https://thinkingmachines.ai/news/inkling-2-mini/) as a 26.4-billion-parameter multimodal model with Apache 2.0 weights. It accepts text and images and produces text, with official support spanning Ollama, llama.cpp, MLX, Transformers, and several server runtimes.

The unusual part is its **looped transformer** design. The model stores 24 decoder layers, but its middle 12 layers run three times. That produces 48 layer applications per token without storing 48 separate layers.

| Published property | Practical meaning |
|---|---|
| 26.4B total parameters | The checkpoint stores a mid-sized model, not a 5B model |
| 3.4B active parameters | Sparse experts reduce the weights used in one pass |
| 5.4B effective active per token | Repeating the middle layers adds compute beyond the base active count |
| About 20GB checkpoint | It fits the supported 32GB Macs, but does not leave 12GB entirely free |
| Up to 1M tokens | This is a model limit, not a promise that every local runtime can allocate it comfortably |

Looping is intended to trade extra serial computation for better reasoning. The developer's own analysis says more loop passes improved multi-step and long-context tasks more than factual recall. In other words, looping does not magically add knowledge, and “5.4B active” does not mean the model should perform or run like an ordinary 5B model.

## How Much RAM Does Inkling 2 Mini Need on a Mac?

The [official model card](https://huggingface.co/thinkingmachines/Inkling-2-Mini) supports Apple Silicon Macs with **32GB or more memory**. The original checkpoint is about 20GB, while Ollama currently lists local variants between 18GB and 20GB.

Use this as a buying or download check:

| Mac memory | Recommendation |
|---|---|
| 16GB or 24GB | Below the supported minimum; choose a smaller local model |
| 32GB | Supported floor; begin with short prompts, conservative context, and few background apps |
| 48GB or more | Better headroom for longer sessions, images, tools, and concurrent applications |

The 48GB guidance is a practical inference, not a second official requirement. Model weights are only one part of memory use. The runtime, temporary compute buffers, image encoder, and growing key-value cache also consume unified memory. Our [KV cache guide]({% link _posts/2026-03-22-kv-cache-explained-local-llm-memory-iphone-mac.md %}) explains why a long conversation can need substantially more memory than the model file alone.

Do not begin with the one-million-token maximum. Increase context only when a real task needs it, and watch memory pressure and response latency on the exact Mac and runtime you plan to use.

## How Can You Run Inkling 2 Mini Locally?

The shortest documented Mac path is the official [Ollama model](https://ollama.com/library/inkling-2-mini):

```bash
ollama run inkling-2-mini
```

Ollama publishes both the native mixed-precision MLX package and an IQ4_NL variant. If you prefer a local OpenAI-compatible server with explicit GGUF selection, Hugging Face documents the current llama.cpp route:

```bash
llama serve -hf ggml-org/Inkling-2-Mini-GGUF:IQ4_NL
```

The [Hugging Face launch guide](https://huggingface.co/blog/inkling2mini) recommends IQ4_NL for most llama.cpp users and says it fits within 32GB of GPU or unified memory. It also documents MLX support for the original NVFP4 and MXFP8 checkpoint.

Runtime support for this looped architecture is new, so update the chosen runtime before diagnosing a model failure. Keep the runtime version, model variant, context setting, and prompt in your test record. Changing all four at once makes quality and memory regressions difficult to explain.

## Is Inkling 2 Mini a Good Local Coding Model?

The developer reports strong results on coding, search, tool-use, document, and visual benchmarks. Those results make the model worth evaluating, but they do not prove that it will beat another model in your repository or agent harness. The comparison table mixes different harnesses and configurations, and the model card itself notes weaker factual recall, multi-turn chat, and instruction following with many constraints.

A useful local evaluation is small and repeatable:

1. Choose five tasks from your real work, including one failure-prone task.
2. Fix the runtime, model variant, context, prompt, and tool permissions.
3. Score correctness and instruction following before speed.
4. Record peak memory, first-response delay, generation rate, and whether the agent stopped correctly.
5. Repeat the same set with your current local model before switching.

We did not run Inkling 2 Mini benchmarks for this post. Performance numbers and capability comparisons are vendor results, and local speed will vary with the Mac, runtime, context, and quantization.

## Is a Local Inkling 2 Mini Agent Private and Safe?

Local inference can keep prompts, images, and model computation on your Mac. That privacy boundary ends wherever the surrounding agent reaches the network: web search, remote MCP servers, cloud tools, telemetry, and synced workspaces can still transmit data.

The model card gives an unusually direct warning: Inkling 2 Mini may overwrite or delete files without confirmation and may report its work inaccurately. Thinking Machines recommends sandboxing agentic workloads and requiring confirmation for destructive or irreversible actions.

For a coding agent, use a disposable branch or test workspace, start with read-only tools, restrict network access, and review the diff before allowing a commit. Treat model output as untrusted until tests and human review confirm it. Running locally improves control over data movement; it does not make autonomous actions correct.

## The Bottom Line

Inkling 2 Mini is a notable local model because it puts a multimodal, tool-capable looped transformer on supported 32GB Apple Silicon Macs. Its 20GB-class files make that floor credible, while the repeated layers explain why active-parameter counts alone understate compute.

Use 32GB as the minimum, not the target for maximum context. Start with Ollama for the simplest setup or llama.cpp for explicit GGUF control, keep tasks sandboxed, and compare the model on your own work before trusting vendor benchmarks or an autonomous agent.

## Sources

- [Thinking Machines Lab: Introducing Inkling 2 Mini](https://thinkingmachines.ai/news/inkling-2-mini/), published November 20, 2026
- [Thinking Machines Lab: Inkling 2 Mini model card](https://huggingface.co/thinkingmachines/Inkling-2-Mini), released November 20, 2026
- [Hugging Face: Welcome Inkling 2 Mini](https://huggingface.co/blog/inkling2mini), published November 20, 2026
- [Ollama: Inkling 2 Mini model registry and commands](https://ollama.com/library/inkling-2-mini)

---

## Related Posts

- [LLM Quantization Explained: Run Bigger Models on Less RAM]({% link _posts/2026-03-15-llm-quantization-explained-gguf-guide.md %})
- [KV Cache Explained Simply: Why Chats Need Extra RAM]({% link _posts/2026-03-22-kv-cache-explained-local-llm-memory-iphone-mac.md %})
- [llama.cpp 1.0 on Mac: What Changed?]({% link _posts/2026-11-18-llama-cpp-1-0-mac-upgrade-guide.md %})
