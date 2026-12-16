---
id: vllm-all-reduce-trace
title: 2026-12-16 | Why a vLLM trace made all-reduce look 30 times too slow
date: '2026-12-16'
lang: en
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- observability
- inference-serving
summary: On a single eight-MI355X node serving gpt-oss-120b at TP8, the trace charged
  much of prefill to QuickReduce. Early ranks spent milliseconds inside the collective.
  The last rank passed through in 0.17 ms. The asymmetry was the clue.
translation_source: assistant-authored paired Chinese/English reading notes
long_read: true
source_url: https://vllm.ai/blog/2026-12-15-when-the-trace-blamed-all-reduce
permalink: /tech/en/vllm-all-reduce-trace/
published_at: '2026-12-16T08:48:36.747319+08:00'
updated_at: '2026-12-16T08:48:36.747319+08:00'
---
On a single eight-MI355X node serving gpt-oss-120b at TP8, the trace charged much of prefill to QuickReduce. Early ranks spent milliseconds inside the collective. The last rank passed through in 0.17 ms. The asymmetry was the clue.

## Estimate the time needed to move the bytes

For a 4,096-token prefill chunk, the AMD team estimated about 39 MB of two-pass BF16 traffic. At 150–240 GB/s the transfer component should take 0.16–0.26 ms. A profiler range also includes time waiting for other ranks. Arrivals differed by 7.81 ms. That gap pointed upstream of the collective and was too large for a modest link-bandwidth improvement to remove.

<a class="note-image-link" href="/assets/images/tech/vllm-all-reduce-trace/figure.png" target="_blank" rel="noopener" aria-label="Differences between per-rank blocking times on the left dwarf the transfer estimate on the right."><img src="/assets/images/tech/vllm-all-reduce-trace/figure.png" alt="Differences between per-rank blocking times on the left dwarf the transfer estimate on the right." loading="lazy"><span class="note-image-action">View original ↗</span></a>

*Differences between per-rank blocking times on the left dwarf the transfer estimate on the right.*

## Follow the last rank back to the host

Some shapes replayed a captured HIP graph. Others fell back to eager execution, requiring the CPU to submit a longer sequence of kernels. Host contention interrupted submission and left 130–160 ms gaps across the GPUs. A subsequent blocking collective concentrated the arrival skew into one conspicuous range. Switching affected paths to AITER kernels and widening graph capture made launches more consistent. A new profile then exposed W4A8 grouped MoE GEMM as the device bottleneck.

## Reprofiling changes the layout decision

Decode and prefill presented different GEMM shapes. After retuning, the team found that tensor parallelism shortened the local contraction dimension to 720 at TP4 and 360 at TP8. Padding for a swizzled MX-scale layout could outweigh its access benefit. Plain strided layout won 23 of 28 TP4/TP8 configurations, and swizzling was up to 19% slower in some decode-heavy tests. One choice governs both weight loading and the kernel argument so the layouts agree.

## Attribute application gains to the full stack

The sweep crossed two request shapes, four parallelism degrees and seven concurrency levels. A previously published baseline covered 32 configurations. Across comparable decode-heavy and prefill-heavy groups, final geometric-mean throughput ratios were 1.63× and 1.48×. They include host dispatch, graph coverage and GEMM changes. Per-rank timing, physical traffic and the second profile explain why the optimization target changed.

AMD Team · 2026-12-15 · [When the Trace Blamed All-Reduce: Checking a Profiler Against Physical Bounds in vLLM](https://vllm.ai/blog/2026-12-15-when-the-trace-blamed-all-reduce)
