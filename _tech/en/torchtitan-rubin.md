---
id: torchtitan-rubin
title: 2026-12-12 | Where TorchTitan’s fourfold training throughput comes from
date: '2026-12-12'
lang: en
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- systems-reliability
summary: Meta and NVIDIA report two distinct improvements on a pretraining workload
  modeled on Muse Spark Open. They first optimized TorchTitan on GB300, then moved
  to Vera Rubin and optimized again. The measurement is short-run, steady-state training
  throughput on one rack.
translation_source: assistant-authored paired Chinese/English reading notes
permalink: /tech/en/torchtitan-rubin/
source_url: https://pytorch.org/blog/meta-and-nvidia-accelerate-a-muse-spark-open-pretraining-workload-4x-on-vera-rubin-nvl72-with-torchtitan
long_read: true
published_at: '2026-12-12T08:47:42.816593+08:00'
updated_at: '2026-12-12T08:47:42.816593+08:00'
---
Meta and NVIDIA report two distinct improvements on a pretraining workload modeled on Muse Spark Open. They first optimized TorchTitan on GB300, then moved to Vera Rubin and optimized again. The measurement is short-run, steady-state training throughput on one rack.

## Coordinating expert traffic and weight sharding

Expert layers send tokens to the GPUs holding the relevant weights and return the results. TorchTitan combines FSDP2 sharding, context parallelism for long sequences and expert parallelism across 64 GPUs. Fused CuTe DSL kernels overlap communication with available computation and support dropless dispatch. The configuration uses rack-wide memory and NVLink bandwidth, while the expert distribution still determines how much work reaches the slowest device.

## Moving state across the CPU–GPU link

Offloading activations over NVLink-C2C reduces recomputation during the backward pass. Moving optimizer state to host memory also helps fit an 816B-parameter workload on one rack. The benefit depends on transfers finishing in time. Attention remains expensive on long sequences, and the recipe includes FlashAttention 4 with variable-length support. The system result incorporates more than an individual kernel or a low-precision peak.

<a class="note-image-link" href="/assets/images/tech/torchtitan-rubin/figure.png" target="_blank" rel="noopener" aria-label="View original"><img src="/assets/images/tech/torchtitan-rubin/figure.png" alt="The bars follow MXFP8 throughput from the initial GB300 recipe to optimized GB300 and then Vera Rubin." loading="lazy"><span class="note-image-action">View original ↗</span></a>

*The bars follow MXFP8 throughput from the initial GB300 recipe to optimized GB300 and then Vera Rubin.*

## The baseline also uses different routing

Measurements used 64 GPUs, 32K sequences and about 2.1 million tokens per step. Optimizing the initial GB300 MXFP8 recipe roughly doubled throughput on GB300, then Vera Rubin delivered about another doubling. The combined BF16 result was about threefold. The initial baseline used learned routing while optimized runs forced balanced routing. The MXFP8 fourfold result therefore compares complete recipes with different expert loads. A short steady-state run also leaves time to full training convergence unmeasured.

Meta, NVIDIA · PyTorch · 2026-12-10 · [Meta and NVIDIA Accelerate a Muse Spark Open Pretraining Workload 4× on Vera Rubin NVL72 with TorchTitan](https://pytorch.org/blog/meta-and-nvidia-accelerate-a-muse-spark-open-pretraining-workload-4x-on-vera-rubin-nvl72-with-torchtitan)
