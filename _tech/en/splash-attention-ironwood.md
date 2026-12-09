---
id: splash-attention-ironwood
title: 2026-12-09 | From HBM copies to on-chip fusion in Splash Attention on Ironwood
date: '2026-12-09'
lang: en
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- inference-serving
summary: Xprof reveals slice and layout costs. Across 20 configurations, default and
  tuned geometric mean speed reached 0.98× and 1.15× the custom kernel.
permalink: /tech/en/splash-attention-ironwood/
translation_source: assistant
source_url: https://developers.googleblog.com/optimizing-splash-attention-with-jax-and-xla-on-ironwood-tpu-v7x/
long_read: true
published_at: '2026-12-09T08:42:43.454740+08:00'
updated_at: '2026-12-09T08:42:43.454740+08:00'
---
On a single Ironwood TPU, the initial JAX causal-attention forward pass took 8,196 microseconds against 2,954 for the specialized Splash kernel. Google used Xprof to trace part of the gap to what looked like a simple block slice. On the device it produced an intermediate tensor written to high-bandwidth memory and read back. Five rounds of changes brought the JAX path to 2,691 microseconds. Moving an operation across a loop boundary changed which levels of memory the data visited.

## Why a logical slice generated a write and a second read

Splash tiles Q, K and V and skips blocks fully excluded by the mask. For each active block it updates the running row maximum, normalization sum and output accumulator without writing the full score matrix to high-bandwidth memory (HBM). Google chose a layout-sensitive single-chip configuration with batch one, Q and KV length 4,096, blocks of 1,024 and 128 heads. Head dimensions of 192 for QK and 128 for V fit awkwardly against the native 256×256 matrix unit tiles.

Initially K and V were sliced in the outer loop, and the Q slice also sat outside the conditional that checked the mask. The consuming contractions lived inside the inner loop and branch. XLA could not fuse the address computation through those boundaries. Each tile was read, written to a temporary in HBM and read again by the contraction. The team moved slicing immediately before the contractions and changed how XLA propagated entry layout constraints. DMA could then fetch a window directly from its HBM address into on-chip VMEM. Time fell to 4,090 microseconds. That result includes a compiler change as well as the Python restructuring.

## Physical layout made the difference between a direct multiply and a shuffle

The next bottleneck followed the multiplication of attention probabilities by V. With the head dimension contiguous, the compiler selected a path that transposed data across lanes for every tile. Xprof showed heavy XLU activity. Making the query dimension contiguous preserved the logical tensor but enabled a direct matrix-multiply lowering. Latency fell to 3,565 microseconds. The layout hint describes physical storage while leaving the mathematical axes in place.

The team then specified fusion boundaries and window sizes to control how much data entered VMEM at a time, and increased asynchronous buffering so DMA of later windows could overlap computation on the current one. Buffer depth competes for on-chip storage, so depth and tile size interact. On this configuration the relative speed rose from 0.83× the specialized baseline to 0.86× after buffering and 0.91× after window tuning.

## Crossing parity required eliminating a second QK multiply

The original fusion structure computed QK twice to derive the row maximum and probabilities. The team restructured online softmax to scale logits relative to a pre-block reference with a numerical fallback, and moved running rescaling outside the fusion. One pass could now produce probabilities, the row maximum and row sum. Blocks strictly below the causal diagonal took an unmasked fast path. Moving small rescaling factors out of the fusion relieved VMEM pressure enough for five-stage buffering. Together these changes cut time from 3,263 to 2,691 microseconds, or 1.10× the specialized implementation’s speed.

## What transferred across shapes

Across 20 causal configurations with varying batch sizes, sequence lengths, head counts and dimensions, the authors measured geometric mean relative speed of 0.98× with default settings and 1.15× after tuning buffering and windows. High-level matrix expressions can therefore coexist with explicit choices about layout and movement. The measurements also reveal the tuning cost. Settings that worked for one shape did not determine performance across the suite. These are forward-attention timings on Ironwood. KV management, batching and end-to-end service latency would add different costs.

<a class="note-image-link" href="/assets/images/tech/splash-attention-ironwood/benchmark.png" target="_blank" rel="noopener" aria-label="Default and tuned ratios vary by shape, with parity marking equal latency. · View original ↗"><img src="/assets/images/tech/splash-attention-ironwood/benchmark.png" alt="Default and tuned ratios vary by shape, with parity marking equal latency." loading="lazy"><span class="note-image-action">View original ↗</span></a>

*Default and tuned ratios vary by shape, with parity marking equal latency.*

Google · 2026-12-08 · [Optimizing Splash Attention with JAX and XLA on Ironwood (TPU v7x)](https://developers.googleblog.com/optimizing-splash-attention-with-jax-and-xla-on-ironwood-tpu-v7x/)
