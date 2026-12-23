---
layout: post
title: "Muse Glimmer 1.5 on Mac: Local Coding Guide"
description: "Learn which Muse Glimmer 1.5 files fit a Mac, how to start a local coding server, what Meta's benchmarks show, and how to contain agent risk."
keywords: "Muse Glimmer 1.5 on Mac, local coding model, Muse inference Apple Silicon, private coding agent, Muse Glimmer 1.5 RAM"
date: 2026-12-23
---

**Muse Glimmer 1.5 on Mac is a 30-billion-parameter local coding and agent model aimed at Apple Silicon systems with 32GB or more unified memory.** Meta released it on December 18, 2026 with Apache 2.0 weights, an optimized Mac runtime, and 4-bit checkpoints. It can work offline, but its million-token context, multimodal inputs, and tool access should be enabled deliberately rather than treated as free defaults.

> **In short:** use Meta's `muse-inference` package for the simplest supported Mac setup. Start with the default text-only INT4 checkpoint, a modest context, and read-only tools. A 32GB Mac is a credible entry point; more memory gives the runtime, vision encoder, development tools, and operating system safer headroom.

## What Is Muse Glimmer 1.5?

[Meta describes Muse Glimmer 1.5](https://research.meta.ai/blog/muse-glimmer-1-5) as a dense multimodal model built for coding and multi-step agent work on local hardware. It accepts text, images, and video and produces text. The model card lists about 29.6 billion parameters, including a 1.8-billion-parameter perception encoder, and a context limit above one million tokens.

The release is open-weight rather than a hosted-only service. Meta publishes the full BF16 model, trained INT4 and NVFP4 variants, DFlash-2 speculative-decoding assistants, a GGUF package, and pre-exported ExecuTorch artifacts. All released artifacts are under Apache 2.0.

| Release property | Practical meaning on a Mac |
|---|---|
| Dense 30B architecture | Every generated token uses the full language model, unlike a sparse MoE |
| INT4 checkpoint | The practical Apple Silicon option; much smaller than the 59.6GB BF16 files |
| DFlash-2 assistant | A separate 1.9GB drafter can propose tokens for faster verified decoding |
| Text, image, and video input | Vision is optional in the simple Mac setup; audio is not supported |
| 1M+ model context | A technical ceiling, not the context size every task should allocate |

This is not merely Muse Glimmer 1.0 with a larger parameter count. Meta kept the same overall model size and architecture, then retrained it for stronger coding, tool use, long context, and more efficient reasoning.

## How Much Memory Does Muse Glimmer 1.5 Need on a Mac?

Meta's [quantization and deployment guide](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B/blob/main/GETTING_STARTED.md) lists the GGUF model and optional DFlash-2 drafter at **17.4GB plus 1.9GB**. Its release post reports about 22.1GiB for INT4 weights plus a one-million-token 4-bit KV cache, excluding roughly 2.5–3.5GiB of runtime compute and activation buffers.

That math explains why Meta lists 32GB M4 and M5 Macs as supported targets. It does not mean every 32GB system has unlimited working memory after loading a million-token session.

| Unified memory | Practical recommendation |
|---|---|
| 16GB or 24GB | Below Meta's listed Mac target; choose a smaller model instead |
| 32GB | Viable entry point for INT4 text use; begin with conservative context |
| 48GB or more | Better room for vision, longer context, IDEs, tools, and background apps |
| 64GB or more | More comfortable for sustained agent work and large repositories |

The 48GB and 64GB rows are practical guidance, not additional Meta requirements. Context consumes memory, and local agents also run compilers, test suites, browsers, and indexers. Our [KV cache guide]({% link _posts/2026-03-22-kv-cache-explained-local-llm-memory-iphone-mac.md %}) explains why the advertised context limit and a sensible working context are different numbers.

Start with the smallest context that covers the files needed for the task. Retrieval, targeted file selection, and repository maps are usually better than inserting an entire codebase into every prompt.

## How Do You Run Muse Glimmer 1.5 on Mac?

Meta's [muse-inference repository](https://github.com/meta-models/muse-inference) requires Apple Silicon, macOS 26.2 or newer, and Python 3.11 or newer. The shortest documented path uses `uv` and starts a local HTTP server:

```bash
uv venv --python 3.12 .venv
source .venv/bin/activate
uv pip install muse-inference
muse-inference pull glimmer_1_5
muse-inference serve
```

The default Apple Silicon download is text-only. That is a useful first configuration for coding because it avoids loading a vision component you may not need. If the task genuinely requires screenshots or images, Meta documents an explicit vision variant:

```bash
muse-inference pull glimmer_1_5 --variant metal-int4-text-vision
muse-inference serve
```

The server exposes a local OpenAI-compatible endpoint and supports tool calling and multiple sessions. Meta also documents direct integrations with coding agents including Pi, Oh My Pi, Hermes Agent, and OpenCode.

The ecosystem is still settling. Meta's getting-started guide says upstream engine changes were in progress at release and warns not to expect optimal speed until those changes land. If you choose llama.cpp instead, use the official GGUF files and a build that contains the required Glimmer 1.5 attention, vision, and KV-cache support. The broader [llama.cpp 1.0 Mac guide]({% link _posts/2026-11-18-llama-cpp-1-0-mac-upgrade-guide.md %}) covers version pinning and runtime acceptance checks.

## Is Muse Glimmer 1.5 Fast on Apple Silicon?

Meta reports **55.6 tokens per second at 128 input tokens** and **45.8 tokens per second at 128K input tokens** on an M5 Max. Those batch-size-one decode figures use DFlash-2, with acceptance rates averaged from reasoning and agent benchmark traces. They are vendor measurements, not results from an independent Enclave AI test.

The distinction matters because local speed depends on at least five variables:

- Mac chip and memory bandwidth;
- selected checkpoint and KV-cache precision;
- prompt and populated context length;
- reasoning effort, from `low` through `xhigh`;
- whether DFlash-2 accepts enough proposed tokens for the workload.

Meta recommends `high` or `xhigh` reasoning effort for complex coding and agent tasks. Higher effort may improve task completion while increasing latency and output volume. Test the setting on real repository work rather than choosing it from a benchmark headline.

## What Do Meta's Coding Benchmarks Actually Prove?

The model card reports strong results, including 74.1 on DeepSWE v1.1 and 34.9 on Terminal-Bench 4.1. Meta also publishes a separate [evaluation methodology report](https://research.meta.ai/static/muse-glimmer-1-5-evaluation-methodology) describing model settings, task harnesses, judges, and which results came from Artificial Analysis or internal runs.

These numbers support one narrow conclusion: Muse Glimmer 1.5 is worth evaluating as a local coding agent. They do not prove that it will outperform another model in your repository, with your tools, permissions, prompts, and acceptance tests. Meta notes that its harnesses were not specifically tuned for third-party comparison models and may not show those models at their best.

A useful local evaluation should fix the model variant, context, reasoning effort, prompt, and tool set. Then score a small set of real tasks for correctness, test pass rate, unwanted changes, time to completion, and peak memory. Our [Inkling 2 Mini evaluation checklist]({% link _posts/2026-11-25-inkling-2-mini-mac-ram-guide.md %}) provides a comparable procedure for another 32GB-class local coding model.

We did not run Muse Glimmer 1.5 benchmarks for this post. All performance and benchmark results above are Meta-reported and should be reproduced on the exact Mac and workflow before adoption.

## Is a Local Muse Coding Agent Private and Safe?

Local inference can keep prompts, source files, images, and model computation on the Mac. That boundary changes as soon as the agent uses web search, remote tools, cloud issue trackers, telemetry, package registries, or synced workspaces. “Local model” describes where inference runs, not every place an agent can send data.

Tool access also turns model mistakes into actions. Meta's model card warns that multi-step reasoning can still fail and recommends human confirmation for irreversible operations. For coding work:

1. Start in a disposable branch or isolated worktree.
2. Grant read-only access before write access.
3. Keep secrets and production credentials outside the agent's environment.
4. Require confirmation for deletion, deployment, messages, and external writes.
5. Review the diff and run tests before accepting a change.
6. Log the runtime version, checkpoint, context, and tool permissions with results.

Open weights give developers control and auditability, but model-level safeguards can be modified or removed. Local execution improves control over data movement; it does not guarantee correct code, safe tool calls, or zero network traffic.

## The Bottom Line

Muse Glimmer 1.5 is a credible new option for local coding on a 32GB-or-larger Apple Silicon Mac. Its official INT4 artifacts, simple local server, multimodal support, and Apache 2.0 license make it unusually deployable for a dense 30B agent model.

Begin with text-only `muse-inference`, short context, and restricted tools. Treat Meta's memory and speed results as a starting hypothesis, then measure correctness, memory pressure, and stop behavior on your own repository before expanding context or permissions.

## Sources

- [Meta: Muse Glimmer 1.5 — Pushing the Frontier of Local Agentic Models](https://research.meta.ai/blog/muse-glimmer-1-5), published December 18, 2026
- [Meta: Muse Glimmer 1.5 model card](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B), released December 2026
- [Meta: Muse Glimmer 1.5 getting-started and checkpoint guide](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B/blob/main/GETTING_STARTED.md)
- [Meta: muse-inference local runtime](https://github.com/meta-models/muse-inference)
- [Meta: Muse Glimmer 1.5 evaluation methodology](https://research.meta.ai/static/muse-glimmer-1-5-evaluation-methodology)

---

## Related Posts

- [Inkling 2 Mini on Mac: Is 32GB Enough?]({% link _posts/2026-11-25-inkling-2-mini-mac-ram-guide.md %})
- [KV Cache Explained Simply: Why Chats Need Extra RAM]({% link _posts/2026-03-22-kv-cache-explained-local-llm-memory-iphone-mac.md %})
- [llama.cpp 1.0 on Mac: What Changed?]({% link _posts/2026-11-18-llama-cpp-1-0-mac-upgrade-guide.md %})
