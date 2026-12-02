---
id: vllm-inferact-redhat-speculative
title: 2026-12-02 | Independent KV groups give draft models room to differ
date: '2026-12-02'
lang: en
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- inference-serving
summary: A draft model can predict several tokens cheaply yet waste the saving on
  an unnecessarily long cache. Inferact and Red Hat AI describe two drafts for Kimi
  K3.1 Pro and Muse Spark Open, together with the vLLM changes that let a draft choose
  its own attention architecture.
translation_source: assistant
permalink: /tech/en/vllm-inferact-redhat-speculative/
long_read: true
source_url: https://vllm.ai/blog/2026-12-01-inferact-redhat-speculative-decoding
published_at: '2026-12-02T08:46:35.365429+08:00'
updated_at: '2026-12-02T08:46:35.365429+08:00'
---
A draft model can predict several tokens cheaply yet waste the saving on an unnecessarily long cache. Inferact and Red Hat AI describe two drafts for Kimi K3.1 Pro and Muse Spark Open, together with the vLLM changes that let a draft choose its own attention architecture.

Helen Zhao and Zixi Qi · 2026-12-01 · [Inferact and Red Hat AI bring speculative decoding to Kimi K3.1 Pro and Muse Spark Open](https://vllm.ai/blog/2026-12-01-inferact-redhat-speculative-decoding)

## How far seven proposals advance generation

Kimi's DSpark uses five dense decoder layers to propose seven tokens in parallel. A Markov head models dependencies between candidates, and a confidence head estimates acceptance. Each layer sees a 2,048-token window. Muse's DFlash2 conditions on five target layers and adds local dynamic convolutions and a candidate selector. Kimi's mean acceptance length was 5.566 on GSM8K and 4.16 on SPEED-Bench coding. The count includes the verifier-contributed token and measures progress per verification step. Wall-clock speed also includes the cost of drafting and verification.

## Sharing a block table defines a cache group

Kimi's target mixes 69 KDA and 24 MLA layers. The older joint planner constrained group size and page layout, splitting the target and draft into 20 groups. Under the revised planner, layers sharing a block table form a group with its own allocation policy, block size and head layout. The target retains its four groups, and the sliding-window GQA draft gets a fifth. Draft KV stops growing beyond the window. Compared with the preview MLA draft, the same disaggregated deployment holds 15% more prefill KV tokens and 19% more decode KV tokens. Its NIXL connector also transfers the draft group so decode workers can continue from prefill state.

<a class="note-image-link" href="/assets/images/tech/vllm-inferact-redhat-speculative/vllm-inferact-redhat-speculative.png" target="_blank" rel="noopener" aria-label="The revised layout keeps four target groups and gives the draft window an independent fifth group."><img src="/assets/images/tech/vllm-inferact-redhat-speculative/vllm-inferact-redhat-speculative.png" alt="The revised layout keeps four target groups and gives the draft window an independent fifth group." loading="lazy"><span class="note-image-action">View original ↗</span></a>

*The revised layout keeps four target groups and gives the draft window an independent fifth group.*

## Checking acceptance against a serving curve

With vLLM and Dynamo distributing prefill and decode over 24 B300s at concurrency 64, Kimi delivered 3,064 output tokens/s in aggregate and a reported interactivity of 147 tokens/s. Muse was compared with the same non-speculative base across ten datasets and five concurrency settings on four B200s. Its largest throughput ratio, 3.53 times, came from a single SPEED-Bench RAG trial with adaptive verification disabled. Reading these figures requires matching the model, workload, GPU count and concurrency. High acceptance near a million input tokens separately establishes that the draft can still track the verifier on those inputs.

## Separating long-input agreement from high-concurrency capacity

On Muse's eight-needle MRCR workload, inputs ranged from about 132,000 to 1,044,000 tokens. Pooled acceptance length was 5.45, reaching 5.47 in the near-million group with an NVFP4 verifier, seven proposals, probabilistic drafting and block rejection sampling. This tests alignment with the target distribution. In a different deployment, Kimi produced 19,371 output tokens/s on 72 B300s at concurrency 660. Relating these figures requires accounting for different models, hardware, workloads and verification policies.
