---
id: ascend-async-eplb
title: 2026-12-19 | Moving MoE experts without blocking the current inference step
date: '2026-12-19'
lang: en
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- inference-serving
summary: Placement planning, weight transfer and mapping commits run on separate paths
  on Ascend.
permalink: /tech/en/ascend-async-eplb/
translation_source: assistant
editorial_status: source-checked
long_read: true
source_url: https://blog.vllm.ai/blog/2026-12-18-vllm-ascend-eplb
published_at: '2026-12-19T08:51:02.463797+08:00'
updated_at: '2026-12-19T08:51:02.463797+08:00'
---
Placement planning, weight transfer and mapping commits run on separate paths on Ascend.

## When load changes faster than weights can move

An inference step waits for its slowest expert-parallel shard. Equal average utilization can still hide severe step-level tails. The Ascend implementation splits balancing into three paths. Inference continues on the active mapping, the control plane builds a new placement from routing history, and the movement plane prepares the destination weights. The mapping commits at a step boundary once weights are ready. Old buffers are released after readers finish. The ordering keeps the visible mapping consistent with the resident weight version.

## Controlling planning and transfer costs

STAIR divides the observation window into chronological bins, estimates mean load, variation and co-movement, and limits migration so a short spike does not cause repeated reshuffling. HIXL one-sided transfers preserve the native FRACTAL_NZ layout, avoiding a CPU staging and conversion round trip. Graph execution also requires stable addresses and ordering. Fusing gating with mapping keeps per-step routing overhead from consuming the waiting time saved by a better placement.

By default STAIR compresses the window into 64 chronological bins and scores each rank with a mean plus a variability allowance. Two moderately popular experts can therefore be a risky pair if they peak together. A second check rejects a candidate when either mean or p95 peak-to-average imbalance regresses. A good average over one observation window alone is insufficient to justify migration.



<a class="note-image-link" href="/assets/images/tech/ascend-async-eplb/figure.png" target="_blank" rel="noopener" aria-label="View full image ↗"><img src="/assets/images/tech/ascend-async-eplb/figure.png" alt="Planning and movement run in the background before the ready mapping commits." loading="lazy"><span class="note-image-action">View full image ↗</span></a>

*Planning and movement run in the background before the ready mapping commits.*

## What the eight-device test measured

On eight A5 devices with CANN 9.3.0, the team tested DeepSeek-V4.1-Flash with MXFP and five-token MTP. The run used 64 concurrent requests, 16K input, 1K output, DP8/TP1/EP8 and full decode graphs. Against EPLB disabled, the configuration with STAIR, HIXL and eight redundant experts raised total throughput from 9,784.3 to 10,514.6 tokens/s, about 7.5%. This is a whole-configuration delta. It does not isolate a fused operator, and support and memory for redundant experts vary across hardware.

Source · Fuwei Tian · 2026-12-18 · [Don't Let One NPU Stall Your MoE Cluster: Inside vLLM Ascend's Async EPLB](https://blog.vllm.ai/blog/2026-12-18-vllm-ascend-eplb)
