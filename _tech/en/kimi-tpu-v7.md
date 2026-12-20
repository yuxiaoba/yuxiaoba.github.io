---
id: kimi-tpu-v7
title: 2026-12-20 | Finding the sparse-attention threshold across TPU chips
date: '2026-12-20'
lang: en
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- inference-serving
summary: Inferact combines exact distributed selection with prefix-aware placement
  and different parallel layouts for interactive and throughput-oriented serving.
translation_source: assistant-authored Chinese and English
permalink: /tech/en/kimi-tpu-v7/
long_read: true
source_url: https://inferact.ai/news/scaling-kimi-k3-1-pro-agentic-serving-on-tpu
published_at: '2026-12-20T08:39:29.798896+08:00'
updated_at: '2026-12-20T08:39:29.798896+08:00'
---
## Turn distributed ranking into a threshold search

In each of 24 Gated DSA layers, Kimi-K3.1-Pro selects the 2,048 highest-scoring positions for each query from a latent KV cache of up to a million tokens. Decode partitions that cache across ranks. Local ranks cannot determine membership in the global top set independently. GPU candidate and histogram schemes commonly rely on scatter and shared-memory atomic adds, both missing on the TPU TensorCore. Moving selection to another compute unit at every layer would add overhead.

Inferact converts scores to ordered 32-bit keys and bins them from the most significant bits downward. Each rank counts locally and exchanges counts. All ranks can identify the bin containing the 2,048th key from identical global totals, then refine it without a broadcast. With DCP16, the first round concentrates bins in the likely exponent window and resolves ten bits. Four more rounds resolve the remaining 22. Rows outside the window restart ordinary radix selection to preserve exactness.

<a class="note-image-link" href="/assets/images/tech/kimi-tpu-v7/method.png" target="_blank" rel="noopener" aria-label="Radix exchanges needed to resolve a 32-bit threshold · View original image ↗"><img src="/assets/images/tech/kimi-tpu-v7/method.png" alt="Radix exchanges needed to resolve a 32-bit threshold" loading="lazy"><span class="note-image-action">View original image ↗</span></a>

*Four bits per round take eight exchanges. An initial exponent window reduces the common path to five.*

One 32-bit vector add updates four eight-bit counters. A matrix operation produces cumulative counts, and remote DMA writes directly into double-buffered peer slots inside the megakernel. The common path takes five exchanges of about 5–6 microseconds each, down from eight. This saves fixed threshold-search overhead per row and layer. Attention still has to read the selected values.

## Decode groups can evict each other’s prefixes

The disaggregated service splits a decode slice into two attention data-parallel groups. Incoming KV from prefill formerly took the oldest free blocks, sometimes overwriting a prefix recently cached by the other group. The coordinator now prefers blocks the other group does not hold. Together with assignment and prompt-transfer changes, this raised the local prompt-token hit fraction from 31% to 75% and cut KV tokens loaded from prefill by 64%. These measurements describe data movement and reflect several changes beyond the selection kernel.

## Compare operating points at matched interactivity

On AgentX, an aggregated 16-chip server at concurrency one reached 471.7 tok/s/user at P90. The 80-chip setup used one prefill and three decode servers. At concurrency 260 it delivered 17,330.7 total tokens per second per chip at 122.5 tok/s/user P90. Connecting configurations produces a throughput–interactivity curve on which costs can be compared at equal user speed. At external prices of $1.21 per TPU v7 chip-hour and $1.86 per GB200 GPU-hour, the authors calculate 1.9–2.6 times the tokens per dollar over the overlapping range. Benchmark runs use prescribed draft acceptance lengths. The paper’s production plans leave bursts, structured output and cache offload under live traffic to future evaluation.

Inferact TPU Team · 2026-12-18 · [Kimi-K3.1-Pro on TPU v7: Scaling Agentic Serving to 80 Chips](https://inferact.ai/news/scaling-kimi-k3-1-pro-agentic-serving-on-tpu)
