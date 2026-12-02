---
id: google-ironwood-moe-training
title: 2026-12-02 | Why reduction traffic becomes visible on 8,192 Ironwood chips
date: '2026-12-02'
lang: en
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- systems-reliability
summary: Strong scaling reduces the number of examples available to each device. Google's
  DeepSeek-V3 671B benchmark fixes the model, data, global batch and validation loss
  target. Each batch contains 16,384 sequences of 4,096 tokens, and the run stops
  at the first evaluation that reaches the target. The final configuration's 1.70
  minutes on 8,192 chips measures time to that benchmark target.
translation_source: assistant
permalink: /tech/en/google-ironwood-moe-training/
long_read: true
source_url: https://developers.googleblog.com/benchmarking-moe-training-on-ironwood-part-1-scaling-to-8k-chips/
published_at: '2026-12-02T08:46:35.365429+08:00'
updated_at: '2026-12-02T08:46:35.365429+08:00'
---
Strong scaling reduces the number of examples available to each device. Google's DeepSeek-V3 671B benchmark fixes the model, data, global batch and validation loss target. Each batch contains 16,384 sequences of 4,096 tokens, and the run stops at the first evaluation that reaches the target. The final configuration's 1.70 minutes on 8,192 chips measures time to that benchmark target.

Ran Ran, Vaibhav Singh, Matt Davidow, Nuojin Cheng, Shuning Jin, Suraj Kolla, Zhengxian He, Daniel Mandragona, Shuwen Fang · 2026-11-30 · [Benchmarking MoE Training on Ironwood, Part 1: Scaling to 8K Chips](https://developers.googleblog.com/benchmarking-moe-training-on-ironwood-part-1-scaling-to-8k-chips/)

## Keeping expert communication inside a small group

The Ironwood slice communicates within one ICI domain. Pure FSDP would gather many expert weights on every device while spreading each chip's tokens thinly across experts. The MaxText recipe combines a large weight-sharding axis with smaller expert groups. Tokens are gathered inside a group, devices execute their local experts and a reduce-scatter sends results back. Collective sizes stay fixed under routing imbalance. Chunking tokens limits intermediate activation storage and gives the compiler an opportunity to overlap one chunk's communication with another's expert computation.

## FP8 reduces communication as well as arithmetic

Quantizing weights and tokens before all-gather halves the bytes sent on those collectives. The router remains FP32 and the weight-gradient reduce-scatter remains BF16. In a 512-chip ablation at per-device batch one and expert parallelism 16, quantized collectives accounted for about two-thirds of the FP8 improvement. The run was communication-bound. Different sharding or batch sizes change the share of step time that arithmetic and communication occupy.

## Two scaling curves with different configurations

By 2,048 chips, gradient accumulation is down to one. Further doubling at fixed global batch cuts per-device batch from four to two and then one, shortening the compute available to hide reduce-scatter. The FSDP + EP track detailed here reached 3,736 tokens/s/chip and 42.8% EMFU at 2,048 chips, with 66% scaling efficiency at 8,192. The headline final configuration achieved 56% EMFU at 2,048 chips and 74% convergence scaling efficiency from 2,048 to 8,192. It also used a separate batch-split schedule. Assigning 56% to the documented FSDP + EP track would overstate what that recipe delivered.

<a class="note-image-link" href="/assets/images/tech/google-ironwood-moe-training/google-ironwood-moe-training.png" target="_blank" rel="noopener" aria-label="Per-device batch, gradient accumulation and the parallel mesh change with chip count."><img src="/assets/images/tech/google-ironwood-moe-training/google-ironwood-moe-training.png" alt="Per-device batch, gradient accumulation and the parallel mesh change with chip count." loading="lazy"><span class="note-image-action">View original ↗</span></a>

*Per-device batch, gradient accumulation and the parallel mesh change with chip count.*

## Where a 55-second first iteration enters the measurement

On 8,192 chips an early configuration spent about 55 seconds on its first step against about four seconds in steady state, largely waiting for the first batch. Files were assigned to hosts before shuffling, causing unnecessary reads. The team repartitioned 2,048 files into 16,384, letting hosts read only the shards their devices needed. Training and evaluation programs were compiled and exercised on synthetic data before timing. Real data was first read after the clock started. Startup and first-batch I/O therefore matter alongside steady-state token throughput for this short convergence benchmark.
