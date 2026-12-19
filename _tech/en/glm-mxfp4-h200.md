---
id: glm-mxfp4-h200
title: 2026-12-19 | Turning expert-weight savings into decode throughput on H200
date: '2026-12-19'
lang: en
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- inference-serving
summary: Expert compression, pre-communication quantization and draft KV rings change
  capacity and throughput on H200.
permalink: /tech/en/glm-mxfp4-h200/
translation_source: assistant
editorial_status: source-checked
long_read: true
source_url: https://lmsys.org/blog/2026-12-16-glm53-mxfp4-h200/
published_at: '2026-12-19T08:51:02.463797+08:00'
updated_at: '2026-12-19T08:51:02.463797+08:00'
---
Expert compression, pre-communication quantization and draft KV rings change capacity and throughput on H200.

## What the kernel computes after weight compression

Ant International compares FP8 and mixed-precision GLM-5.3-Flash deployments on H200. Expert weights are stored in MXFP4, expanded to FP8 for execution and multiplied by FP8 activations. Smaller resident weights create headroom, but unpacking or extra communication could consume the benefit. With four GPUs per stage and matched settings including KV and SSM precision, target-model GPU memory fell by 43.14% on prefill and 38.51% on decode.

## Removing duplicate preparation and unused reservations

MegaMoE combines expert dispatch, computation and result collection. Static placement samples prefill and decode load separately without redundant experts. For long inputs, KDA projection data is quantized before communication so receivers do not repeat the preparation. Decode has a second source of capacity. A draft model with windowed attention only needs recent positions, so a per-request KV ring reuses expired slots while keeping requests isolated. DPA4 divides attention by request to reduce synchronization on the tensor-parallel path.

The weight-expansion comparison explains why a local optimization remained optional. Multiple M tiles can expand the same expert during a long prefill. On TP4, pre-expanding all local experts or only the active experts delivered 51,438.99 and 51,388.24 input tokens/s respectively, both about 1.1% over no reuse. Both required a 1.6875 GiB temporary buffer per GPU and reduced target KV capacity by roughly 2.54%. The final deployment with two TP2 instances disabled reuse.



<a class="note-image-link" href="/assets/images/tech/glm-mxfp4-h200/figure.png" target="_blank" rel="noopener" aria-label="View full image ↗"><img src="/assets/images/tech/glm-mxfp4-h200/figure.png" alt="Logical positions increase while physical slots wrap within each request." loading="lazy"><span class="note-image-action">View full image ↗</span></a>

*Logical positions increase while physical slots wrap within each request.*

## Reading results by stage and deployment

The engineering report compares intermediate configurations with final deployments on the same resources. Final prefill input throughput rose 33.23%. Final decode reached 14,675 output tokens/s, 66.36% above the article’s baseline. Prefill includes the choice of instance layout. Decode includes gains from accommodating more concurrency. Adding the percentages or assigning either one to an individual FP4 multiply would change the comparison. Input length, concurrency and the prefill/decode split determine which result matters to a deployment.

Source · Zhongze Jiang, Zhenkun Yang, Yongxu Ai, Kaixin Shen, Jingtong Wu, Jiangming Yang, Chunmao Zhu · 2026-12-16 · [Efficient GLM-5.3-Flash-MXFP4 Serving on H200: Turning Memory Savings into Throughput](https://lmsys.org/blog/2026-12-16-glm53-mxfp4-h200/)
