---
id: kimi-k31-rubin
title: 2026-12-12 | How Kimi K3.1 Pro increases throughput at matched interactivity
date: '2026-12-12'
lang: en
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- inference-serving
summary: Higher aggregate throughput can come from admitting more requests even as
  each person waits longer. The vLLM team compares Kimi K3.1 Pro across two NVL72
  generations along a throughput–interactivity curve, tracing the result to how the
  serving stack uses compute and memory at each load.
translation_source: assistant-authored paired Chinese/English reading notes
permalink: /tech/en/kimi-k31-rubin/
source_url: https://vllm.ai/blog/2026-12-10-kimi-k31-pro-vera-rubin
long_read: true
published_at: '2026-12-12T08:47:42.816593+08:00'
updated_at: '2026-12-12T08:47:42.816593+08:00'
---
Higher aggregate throughput can come from admitting more requests even as each person waits longer. The vLLM team compares Kimi K3.1 Pro across two NVL72 generations along a throughput–interactivity curve, tracing the result to how the serving stack uses compute and memory at each load.

## Different layouts for prefill and decode

Low-concurrency prefill uses TP8 and DCP8 to spread a request across devices. At higher load, data parallelism lets each GPU process whole requests in dense layers while the expert layers communicate. Plain DEP8 must hold about 180 GiB of expert shards plus 68 GiB of dense weights and runs out of room under load. DWDP shards the dense weights too, freeing 58 GiB per prefill GPU. Decode chooses separately, widening parallelism per step at low concurrency and using a hybrid data- and tensor-parallel layout at high concurrency.

## Balance step time and pool spare HBM

Synchronized expert layers wait for the slowest rank. Equal new-token counts can take different times when contexts differ. Dynamo routes with context in mind and the vLLM scheduler estimates a per-step time budget, scheduling long prompts last. In a DEP16 in-server A/B, the share spent waiting for the busiest rank fell from 30.0% to 24.5% and prefill throughput rose 10%–14%. Spare HBM joins Mooncake’s global KV pool. At C2176 it added 2,752 GiB, or 15% beyond host capacity, with a 95.5% prefix hit rate over the measured hour.

<a class="note-image-link" href="/assets/images/tech/kimi-k31-rubin/figure.png" target="_blank" rel="noopener" aria-label="View original"><img src="/assets/images/tech/kimi-k31-rubin/figure.png" alt="Compare the curves at the same horizontal position to read throughput per GPU at matched interactivity." loading="lazy"><span class="note-image-action">View original ↗</span></a>

*Compare the curves at the same horizontal position to read throughput per GPU at matched interactivity.*

## Reading the 8.08× point on the curve

On SemiAnalysis AgentX, at 238 tokens/s per user, Vera Rubin NVL72 served 103.5K tokens/s per GPU, up to 8.08× GB300 NVL72. Peak throughput of 175.8K tokens/s per GPU and single-request speed of 885 tokens/s belong to different operating points. For a latency-constrained service, the relevant comparison is the vertical separation at its interaction target. The two endpoints cannot be combined into a single configuration.

## Why decode changes layout as load rises

In the layout sweep the crossover was about 1.5 requests per GPU. Below it, TP16 plus DCP16 spread weights and history across devices. At a quarter request per GPU or less that layout beat the data-parallel layouts by 2–3.5×. Above the crossover, DP8 with TP4 and DCP4 inside each group and wider expert parallelism won. The threshold comes from a step-time curve for this model and hardware.

NVIDIA, Inferact, and the vLLM Team · 2026-12-10 · [Optimizing Kimi K3.1 Pro on NVIDIA Vera Rubin: Up to 8× the Throughput of GB300](https://vllm.ai/blog/2026-12-10-kimi-k31-pro-vera-rubin)
