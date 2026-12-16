---
id: rsi-infra-transfer
title: 2026-12-16 | Testing which small-model optimizations transfer to multiple nodes
date: '2026-12-16'
lang: en
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- self-improvement
- inference-serving
summary: Searching for framework optimizations on a small setup saves accelerator
  time, but it can hide bottlenecks that do not exist until deployment grows. ResearchBoost
  measures direct transfer separately from further optimization at target scale, then
  builds a CPU-only environment to investigate the latter.
translation_source: assistant-authored paired Chinese/English reading notes
long_read: true
source_url: https://ai4ai-for-anything.github.io/blog/transfer-law/
permalink: /tech/en/rsi-infra-transfer/
published_at: '2026-12-16T08:48:36.747319+08:00'
updated_at: '2026-12-16T08:48:36.747319+08:00'
---
Searching for framework optimizations on a small setup saves accelerator time, but it can hide bottlenecks that do not exist until deployment grows. ResearchBoost measures direct transfer separately from further optimization at target scale, then builds a CPU-only environment to investigate the latter.

## Separate transfer from target-scale retuning

On H200s the authors optimize the smaller configuration, move the same changes to the larger one, then resume search. The four workload families cover RL training and inference, low-concurrency decoding, high-concurrency serving and 128K SFT. Shape-specialized kernels can leave their best operating range, while cross-node all-reduce, expert placement and optimizer offload can become new constraints. In one low-concurrency case a 2.55× speedup on 35B transferred as 1.26× on 122B, reaching 1.85× after further search. Counts of portable changes, absolute time saved and final speedup have different denominators.

<a class="note-image-link" href="/assets/images/tech/rsi-infra-transfer/figure.png" target="_blank" rel="noopener" aria-label="The bars separate small-scale tuning, direct transfer and target-scale retuning, each relative to its own baseline."><img src="/assets/images/tech/rsi-infra-transfer/figure.png" alt="The bars separate small-scale tuning, direct transfer and target-scale retuning, each relative to its own baseline." loading="lazy"><span class="note-image-action">View original ↗</span></a>

*The bars separate small-scale tuning, direct transfer and target-scale retuning, each relative to its own baseline.*

## Run the framework while substituting expensive operations

The team profiles H200 operators by shape, data type, stride and branch, and measures collective timing and driver memory costs. For collectives it takes the slowest rank per trial before computing the median across trials. The CPU container executes original SGLang or Megatron control code, preserving tensor shapes, branches and synchronization dependencies. Measured costs replace computation at operator boundaries. A framework change that adds synchronization or alters allocation order can therefore affect the estimate. Uncalibrated cases fail closed, work accounting checks the workload and a source-tree hash binds the final test to the submitted code.

## Measure candidate patches on hardware

The BS128, 16-GPU baseline simulation differed by 0.90%. In blind trials agents saw CPU-side component measurements, then their patches ran on hardware. Hierarchical communication plus EP8 reduced a 16-GPU inference time from 36.1 to 24.7 ms. A 128K SFT patch cut step time from 115.7 to 40.2 seconds, while its simulated time was 36.35 seconds, about 9.6% off. Fitting the baseline and predicting changed code are distinct tests. The Forge-v2 extension preserved bottleneck ratios in scaled configurations validated on one or two nodes. Thousand-GPU performance remains outside those observations.

ResearchBoost · Xu Huang · Author announcement on 2026-12-16 (Shanghai) · [Transfer Laws & CPU Emulation for RSI-Infra](https://ai4ai-for-anything.github.io/blog/transfer-law/)
