---
id: muse-spark-hopper
title: 2026-12-09 | Where the fourfold Muse Spark throughput gain on Hopper came from
date: '2026-12-09'
lang: en
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- inference-serving
summary: How cache allocation, sequence parallelism and speculation change throughput
  and user speed on multi-turn OpenHands.
permalink: /tech/en/muse-spark-hopper/
translation_source: assistant
source_url: https://www.paradigm.xyz/writing/muse-spark-open-kernel-challenge-conclusion
long_read: true
published_at: '2026-12-09T08:42:43.454740+08:00'
updated_at: '2026-12-09T08:42:43.454740+08:00'
---
One forward pass of Muse Spark Open originally launched about 1,600 kernels on an eight-H200 node. Yet when Paradigm profiled the serving workload, the five computations in the single-GPU contest accounted for only about half of baseline execution time. Even reducing their cost to zero would roughly double overall speed. The roughly fourfold throughput gain in the four-week challenge came from changing how the service stored context, distributed work and scheduled requests together.

## Which cache pool fills first?

Muse Spark Open has 816B parameters, with 42B active per token. Of its 62 layers, 46 attend to a 2,048-token sliding window and 16 retain full context. Coding-agent prompts in the challenge could exceed 70,000 tokens. As a session grows, the full-attention layers need more history while the windowed layers have bounded history.

Each H200 has 141 GB of memory. Weights, activations and runtime buffers left about 30 GB for KV. Defaults tuned for 288 GB Blackwell GPUs assigned about 70% of that budget to the sliding-window pool. A long session could exhaust full-attention capacity while the other pool still had room. Resizing the pools for Hopper allowed more complete sessions to reside on the node and left space for parallel execution and expert balancing. Another loss appeared beyond GPU memory. Single-token pages enable precise prefix sharing, but adjacent destination slots in host RAM were still receiving many small PCIe copies. Submissions preserved logical page granularity and coalesced adjacent pages for transfer.

## Moving prefill and ongoing generation forward together

The baseline distributed attention heads across eight GPUs, but each held the entire token sequence during prefill. Normalization, routing and pooling therefore did redundant work. Splitting the sequence eliminates repetition but can add a copy and synchronization round. Entrants wrote routed tokens and expert outputs directly into neighboring GPU memory and projected available sequence slices while subsequent slices were in transit. The benefit depends on how much transfer can overlap useful work.

A second stall affects active users between batches. A long prefill can block requests already generating. Mixed chunks interleave decode with prefill, but the baseline fell back from DFlash2 speculation in that combination. Supporting both paths allowed ongoing sessions to continue verifying draft tokens. Persistent Hopper W4A16 expert kernels and fusion of operations including QK normalization, RoPE and SwiGLU also roughly halved launches per forward pass and reduced intermediate memory traffic. These are recurring techniques across leading entries. The results do not assign the full fourfold gain to any one change.

## Reading the 32-user result

On the same eight-H200 node with multi-turn OpenHands traffic, aggregate throughput at 32 users rose from about 12,700 to over 50,000 tokens/s per GPU against unmodified SGLang v0.5.23. Per-user speed rose from 28 to about 80 tokens/s. The first metric counts overall token processing and the second describes user-facing generation. Dividing one by concurrency does not recover the other. At one user, per-user speed rose from 234 to about 500 tokens/s. The official chart separately tracks gains incorporated into SGLang, which need to be distinguished from the fastest competition submissions.

<a class="note-image-link" href="/assets/images/tech/muse-spark-hopper/benchmark.png" target="_blank" rel="noopener" aria-label="Upstream SGLang gains in per-user speed vary with concurrency. · View original ↗"><img src="/assets/images/tech/muse-spark-hopper/benchmark.png" alt="Upstream SGLang gains in per-user speed vary with concurrency." loading="lazy"><span class="note-image-action">View original ↗</span></a>

*Upstream SGLang gains in per-user speed vary with concurrency.*

## What counted as a valid improvement

The single-GPU track accepted numerical differences within a tolerance. As automated submissions accumulated, the organizers found approximations that passed that check but whose effect on model quality would require further evaluation. In the serving track they required lossless changes, kept standings private during evaluation and reviewed leading patches with maintainers. The unit of evaluation became an engine path preserving behavior for a specific model, device and multi-turn workload. A different ratio of windowed layers, GPU capacity or concurrency distribution can change which resource fills first.

Paradigm · 2026-12-07 · [Muse Spark Open Kernel Challenge: Conclusion](https://www.paradigm.xyz/writing/muse-spark-open-kernel-challenge-conclusion)
