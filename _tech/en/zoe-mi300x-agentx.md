---
id: zoe-mi300x-agentx
title: 2026-12-14 | How fast can eight MI300Xs serve multi-turn DeepSeek sessions?
date: '2026-12-14'
lang: en
published: true
layout: article
maintenance: daily-research
source_type: tech
long_read: true
source_url: https://www.zyphra.com/our-work/optimizing-deepseek-v4.1-flash-on-amd-mi300x
tags:
- inference-serving
summary: At 128 concurrent sessions, Zyphra raised slow-tail generation speed from
  13.8 to 56.7 tokens/s with routing, replicas and caches held fixed. First-token
  delay sets a different limit as load rises.
translation_source: assistant
permalink: /tech/en/zoe-mi300x-agentx/
published_at: '2026-12-14T08:35:24.747463+08:00'
updated_at: '2026-12-14T08:35:24.747463+08:00'
---
How many conversations a node can carry and how quickly it answers each user are different questions. Zyphra replayed SemiAnalysis AgentX multi-turn coding sessions on DeepSeek-V4.1-Flash-1017. With 128 concurrent sessions on eight MI300Xs, 90% of requests reached at least 13.8 output tokens/s on stock vLLM. With the Zyphra Optimization Engine (ZOE), that threshold rose to 56.7. The 90th-percentile wait for the first token fell from 1.8 seconds to 0.7 seconds.

## Send the next turn back to its cached prefix

A coding agent may append very little text to a long conversation. Sending its next turn to a fresh replica can mean processing the history again. Zyphra first varied the partitioning of the node. In a 600-second replay at 32 sessions, replacing two four-GPU tensor-parallel replicas with four two-GPU replicas raised median generation speed from 106.3 to 148.8 tokens/s. Each replica received fewer arrivals. Steps that mixed fresh prompt processing with ongoing generation fell from 36% to 24% of wall time.

Splitting replicas also splits their caches. The llm-d router sends each conversation back to its replica and uses the longest previously seen prefix when a request has no session ID. In an hour-long test at 32 sessions, this raised prefix-cache hits from 83% to 97% against the previous cache-aware router. Another 96 GiB of host memory per GPU rank retains KV blocks evicted from device memory. At 128 sessions this tier served 30.6% of all prompt tokens. The final engine comparison therefore gives both stacks four two-GPU replicas, the same router and the same host cache. The 40% partitioning gain cannot be multiplied into the headline 4.1×.

<a class="note-image-link" href="/assets/images/tech/zoe-mi300x-agentx/zoe.png" target="_blank" rel="noopener" aria-label="Median and slow-tail per-user generation speeds for ZOE and vLLM across concurrency levels"><img src="/assets/images/tech/zoe-mi300x-agentx/zoe.png" alt="Median and slow-tail per-user generation speeds for ZOE and vLLM across concurrency levels" loading="lazy"><span class="note-image-action">View original image ↗</span></a>

*Read across each panel as sessions are added to one node. At the dotted line in the right panel, the two curves show the speeds that 90% of requests reach at 128 sessions.*

## Two ways to execute the same four-bit expert weights

DeepSeek stores its routed expert weights in MXFP4. MI300X has native FP8 matrix instructions and lacks a corresponding FP4 instruction. Stock vLLM expands the weights to 16 bits for the matrix product. ZOE converts them to FP8 in registers inside its fused expert kernel and feeds the matrix units directly. At TP=4 and 16 concurrent sessions, a 600-second screening run saw per-layer expert time at 24 token rows fall from about 326 to 100 microseconds. Median per-user generation rose from 55.9 to 102.8 tokens/s. Those measurements isolate the expert path under a lighter load than the final node comparison.

A long prefill and a short decode can also share a step. For prefill all-reduces of at least 8 MB, the team compressed the payload to INT6. A mixed step with 12K prefill tokens took 469 ms, down from 533 ms. Speculative decoding poses another scheduling choice. Verifying more draft tokens can advance a request further, at a higher verification cost. ZOE chooses the length using draft confidence and measured cost, then constrains the startup estimates against a reference curve for a two-GPU MI300X replica. Correcting the estimate alone raised slow-tail speed from 36.2 to 41.8 tokens/s in an hour-long replay at 192 sessions.

## Which changes preserve quality?

Communication time is directly visible. A small shift in model probabilities can take many generated steps to surface. Zyphra held the token sequence fixed and compared log probabilities for each lossy change. INT6 passed this test. More aggressive INT4 compression failed. For dense weights, an early conversion computed floating-point scales from block maxima and introduced rounding error. Shared power-of-two scales preserved checkpoint weight values exactly. The complete stack scored 240/240 on the authors’ AIME25 evaluation against 238/240 for stock vLLM. The task score complements the probability-level checks on individual changes.

## Why the team chose 128 sessions

At 128 sessions, the hour-long local replay sustained a slow-tail speed above 50 tokens/s per user and started 90% of requests in under a second. At 256 sessions, slow-tail generation still reached 37.5 tokens/s, but p90 time to first token reached 17 seconds. Under the report’s token prices, cache normalization and full-utilization assumption, estimated revenue increased from $5.57 to $7.82 per GPU-hour over the same interval. A busier node can earn more while making interactive users wait longer.

These single-node curves exclude client network latency and use the ROCm nightly build of vLLM 0.33.0rc1. For a different deployment, the comparable quantities are slow-tail speed and first-token latency at a given concurrency and cache configuration. The appendix’s kernel timings and short screening runs have different denominators and cannot be added to predict an integrated speedup.

Zyphra, December 11, 2026. [Optimizing DeepSeek-V4.1-Flash on AMD MI300X](https://www.zyphra.com/our-work/optimizing-deepseek-v4.1-flash-on-amd-mi300x)
