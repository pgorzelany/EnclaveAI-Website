---
layout: post
title: "Dhīr 2B on Mac: Offline Indic AI Guide"
description: "Run Dhīr 2B on Mac for private English and Indic reasoning, choose a 1.3 GB or 2.2 GB GGUF, and learn what to validate before local deployment."
keywords: "Dhīr 2B on Mac, offline Indic AI, local Indian language model, Dhīr 2B Think, llama.cpp Mac"
date: 2026-12-16
---

**Dhīr 2B on Mac brings local reasoning to English and ten Indian languages in a 1.3 GB 4-bit GGUF.** The new Think checkpoint has a 16,384-token context window and can run through a documented llama.cpp fork without sending prompts to a hosted model. It is an unusually small option for private Indic-language experiments, but its benchmarks are vendor-run and its current Mac setup is not yet a one-click upstream path.

> **In short:** try Dhīr 2B Think when Indian-language reasoning, offline operation, or a small download matters more than broad factual knowledge. Start with the 1.3 GB Q4_K_M file, test it in every language and script you need, and keep a larger model or human review path for difficult and consequential work.

## What Is Dhīr 2B Think?

Dhīr 2B Think is a 2.03-billion-parameter reasoning model from ZenteiQ. It supports English plus Hindi, Gujarati, Tamil, Bengali, Kannada, Malayalam, Marathi, Odia, Punjabi, and Telugu. The model writes a working draft inside a `<think>` block before returning its final answer, although ZenteiQ warns that this trace can contain errors and is not a faithful explanation of the model's internal computation.

The checkpoint builds on the original Dhīr 2B model, which was pretrained from random initialization in India rather than adapted from another developer's foundation model. The [technical report](https://arxiv.org/abs/2612.09052) documents more than six trillion pretraining tokens, a custom 131,072-entry tokenizer, a 16K context extension, and post-training for instructions and tool use. The weights and official GGUF conversions use the Apache 2.0 license.

That provenance is useful, but it does not make the model universally “sovereign.” ZenteiQ controlled the weights, tokenizer, training pipeline, and checkpoint lineage, while the training itself used rented Google Cloud TPU v6e hardware in Mumbai. Local deployment gives an operator control over inference; it does not remove every external dependency from training or software distribution.

## Can Dhīr 2B Run Locally on a Mac?

Yes. ZenteiQ publishes three official [Dhīr 2B Think GGUF builds](https://huggingface.co/zenteiq-ai/Dhir-2B-think-GGUF), each with a checksum:

| Build | Model file | Published use |
|---|---:|---|
| Q4_K_M | 1.3 GB | Small-memory Macs, mobile, and edge devices |
| Q8_0 | 2.2 GB | Closer agreement with the BF16 reference |
| BF16 | 4.1 GB | Uncompressed reference build |

Those figures cover model weights, not the complete application. ZenteiQ estimates another 0.11 MB per context token before runtime overhead. At the full 16,384-token window, that formula adds about 1.8 GB for the context cache; an 8-bit cache can reduce that portion. macOS, llama.cpp, and the host application also need memory, so file size alone is not a safe hardware requirement.

The official card says Dhīr support has not yet merged into upstream llama.cpp. Its current quick start therefore uses ZenteiQ's `dhir-support` branch:

```bash
git clone -b dhir-support https://github.com/zenteiq-research/llama.cpp
cd llama.cpp
HF_UI_VERSION=b12230 cmake -B build
cmake --build build -j --target llama-server llama-cli

./build/bin/llama-cli \
  -hf zenteiq-ai/Dhir-2B-think-GGUF:Q4_K_M \
  --jinja
```

The first launch downloads the model, so that step requires a network connection. After the weights and dependencies are present, disconnect the network and confirm the exact application still works before describing a workflow as offline. The `--jinja` option is required because the chat template opens and closes the reasoning block correctly.

We did not run the model or benchmark a Mac for this article. The commands, memory figures, and quality results above come from ZenteiQ's current model cards. The upstream [llama.cpp Mac build guide](https://github.com/ggml-org/llama.cpp/blob/master/docs/build.md#metal-build) documents Metal as enabled by default, but a project fork can lag upstream fixes, so record the commit you build and review changes before updating.

### Should You Choose Think or the Original Dhīr 2B?

ZenteiQ publishes both a non-thinking Dhīr 2B checkpoint and Dhīr 2B Think. The Think version can spend thousands of additional tokens on a working draft, which may be useful for multi-step mathematics, code, or tool selection but wasteful for short extraction, translation, and classification tasks.

Do not assume the longer answer is the better answer. Run the same task set with thinking enabled and disabled, then compare final-answer accuracy, latency, memory, and failure modes. If the direct mode meets the acceptance threshold, its shorter output is the simpler deployment choice. The model card supports disabling thinking through the chat-template setting `enable_thinking=false`.

## Why Is Dhīr Different from a General Multilingual Model?

Dhīr focuses its tokenizer and training on eleven named languages rather than advertising very broad language coverage. This can reduce the number of tokens needed to represent Indic scripts. In the technical report, an average Tamil test sentence used 48.2 Dhīr tokens versus 66.9 with OpenAI's `o200k_base` tokenizer.

That is a tokenizer-efficiency result, not proof of better answers. Fewer tokens can preserve more useful text inside a fixed context and reduce decoding steps, but output quality still depends on training data, task, prompt, and quantization. The report also says the advantage does not extend to unsupported Indian languages or romanized text.

Compared with [Tiny Aya's wider 70-language focus]({% link _posts/2026-02-28-cohere-tiny-aya-multilingual-local-ai-iphone.md %}), Dhīr is the narrower choice. It is most interesting when the required language is one of its ten Indian languages and the task benefits from explicit reasoning, tool selection, or a compact local footprint.

## What Do the Dhīr 2B Benchmarks Actually Show?

ZenteiQ's [Think model card](https://huggingface.co/zenteiq-ai/Dhir-2B-think) reports strong results for its size on Bengali and Telugu grade-school mathematics and on deciding when to call a tool. It also reports an 87.8 IFEval instruction-following score and 75.9 on single-turn BFCL v3 function calling.

The same tables reveal the boundaries. Dhīr trails several peers on knowledge-heavy tests, and its multi-turn BFCL v3 score is only 9.0. ZenteiQ explicitly recommends grounding answers in supplied text and keeping human oversight for consequential decisions.

All of the Think results are from ZenteiQ's internal evaluation suite, using BF16, one sampled answer per prompt, and up to 8,192 new tokens. They are useful vendor evidence, not independent validation and not measurements of the Q4 file on a Mac. The GGUF card separately reports that Q4_K_M selected the same next token as BF16 91% of the time across its test corpus; that does not mean 91% task accuracy.

## How Should You Evaluate Dhīr 2B on Mac?

Use the model for a narrow workflow before treating it as a general assistant:

1. **Define the exact language mix.** Include native script, spelling variants, code-switching, and romanized input your users actually produce.
2. **Compare thinking on and off.** Reasoning can help multi-step tasks, but it adds latency, memory pressure, and long output. Evaluate final answers, not the plausibility of the hidden draft.
3. **Test the deployed quantization.** Compare Q4_K_M and Q8_0 on the same prompts; the smaller file may change answers even when aggregate quality looks close.
4. **Ground factual work.** Provide the relevant document in the prompt or use local retrieval, then measure unsupported claims, omissions, and citation accuracy.
5. **Exercise tool failures.** Reject malformed arguments, limit permissions, and require confirmation before writes, payments, messages, or other consequential actions.
6. **Audit the complete data path.** Check model downloads, application analytics, logs, crash reports, synced folders, tools, and cloud fallback—not only inference.
7. **Pin and update the fork deliberately.** Track the llama.cpp commit, model checksum, runtime flags, and acceptance results until Dhīr support reaches the upstream release you use.

Our [GGUF quantization guide]({% link _posts/2026-03-15-llm-quantization-explained-gguf-guide.md %}) explains why smaller files need quality testing, while the [llama.cpp 1.0 Mac guide]({% link _posts/2026-11-18-llama-cpp-1-0-mac-upgrade-guide.md %}) covers runtime pinning and upgrade checks.

## Is Dhīr 2B Private by Default?

Local llama.cpp inference can keep prompts and generated text on the Mac. That is a meaningful privacy advantage for translation, document assistance, and low-connectivity workflows. It is not a guarantee about the surrounding application.

The model download contacts Hugging Face, and any connected tools can send data elsewhere. A local server exposed beyond loopback also needs authentication and network controls. For sensitive work, verify offline behavior, bind the server narrowly, minimize logs, and test with synthetic data before introducing real records.

## The Bottom Line

Dhīr 2B Think is a credible small-model experiment for English and ten Indian languages: official 1.3 GB and 2.2 GB GGUF files, a 16K context window, explicit reasoning, and an Apache 2.0 release make it accessible on a Mac.

Its best use is bounded, grounded, and measured. The current llama.cpp fork adds maintenance work, the published benchmarks are vendor-run, and knowledge-heavy or multi-turn tasks expose clear weaknesses. Start with Q4_K_M for fit, compare Q8_0 for quality, and keep human review or a stronger model available when errors matter.

## Sources

- [ZenteiQ: Dhīr 2B and Dhīr 5B MoE](https://zenteiq.ai/dhir/)
- [ZenteiQ technical report: Dhīr—Sovereign Compact Foundation Models](https://arxiv.org/abs/2612.09052), published December 5, 2026
- [ZenteiQ: Dhīr 2B Think model card](https://huggingface.co/zenteiq-ai/Dhir-2B-think)
- [ZenteiQ: Dhīr 2B Think GGUF model card](https://huggingface.co/zenteiq-ai/Dhir-2B-think-GGUF)
- [India Ministry of Electronics and IT: IndiaAI Mission Dhīr release](https://www.pib.gov.in/PressReleseDetailm.aspx?PRID=2332315&lan=&lang=2&reg=48), published November 3, 2026
- [llama.cpp build documentation for macOS and Metal](https://github.com/ggml-org/llama.cpp/blob/master/docs/build.md#metal-build)

---

## Related Posts

- [Tiny Aya: 70 Languages Running Locally on iPhone and Mac]({% link _posts/2026-02-28-cohere-tiny-aya-multilingual-local-ai-iphone.md %})
- [LLM Quantization Explained: Run Bigger Models on Less RAM]({% link _posts/2026-03-15-llm-quantization-explained-gguf-guide.md %})
- [llama.cpp 1.0 on Mac: What Changed?]({% link _posts/2026-11-18-llama-cpp-1-0-mac-upgrade-guide.md %})
