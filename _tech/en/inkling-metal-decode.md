---
id: inkling-metal-decode
title: 2026-12-14 | Why Inkling’s Metal decode stalled in block 9
date: '2026-12-14'
lang: en
published: true
layout: article
maintenance: daily-research
source_type: tech
long_read: true
source_url: https://www.yuggupta.com/blog/inkling-metal
tags:
- inference-serving
- observability
summary: Removing duplicated LoRA weights barely moved decode speed on an M4 Pro.
  A tensor trace exposed a CPU fallback, and sharing normalized states shortened the
  wait for a complete rewrite.
translation_source: assistant
permalink: /tech/en/inkling-metal-decode/
published_at: '2026-12-14T08:35:24.747463+08:00'
updated_at: '2026-12-14T08:35:24.747463+08:00'
---
Inkling 2 Mini’s LoRA adapter stored the same input projection once for each of 128 experts. Running short message rewrites on a 24 GB M4 Pro, Yug Gupta stored it once per layer and skipped two all-zero blocks. The adapter shrank. Decode moved from 5.04 tokens/s on stock llama.cpp to 4.99. The trace offered a better explanation of the wait. On every token, an expert projection in block 9 had to finish on the CPU before the GPU could proceed.

## A file-level quantization label hid a tensor-level exception

The file carried an IQ1_S label, but the expert down-projection weights in block 9 used NVFP4. Each token selects eight experts, each projecting 1,152 activations back to 2,304 hidden channels. The operation is a matrix multiply indexed by expert ID. The Metal backend in llama.cpp b12649 did not support that combination of operation and format, so the scheduler assigned it to the CPU. The 182.25 MiB CPU buffer in the trace held weights for all 128 experts. Only eight participated per token. The buffer size therefore gives no measure of bytes transferred per token.

<a class="note-image-link" href="/assets/images/tech/inkling-metal-decode/inkling.png" target="_blank" rel="noopener" aria-label="The stock expert projection runs on the CPU and the patched projection runs on Metal, with eight and two graph segments respectively"><img src="/assets/images/tech/inkling-metal-decode/inkling.png" alt="The stock expert projection runs on the CPU and the patched projection runs on Metal, with eight and two graph segments respectively" loading="lazy"><span class="note-image-action">View original image ↗</span></a>

*On the upper path the GPU must wait for the CPU projection. The lower path keeps the projection on Metal, reducing the full execution graph from eight segments to two.*

The new dispatch checks shapes, strides and SIMD support before mapping output rows, expert routes and tokens onto Metal threadgroups. Four SIMD groups of 32 threads compute one row each, for 4,608 threadgroups across eight experts. Each lane unpacks a byte into two four-bit weights, multiplies by their corresponding activations and accumulates in FP32. One layout detail can silently corrupt the result. Within each group of 16 weights, GGUF packs positions zero and eight together, followed by one and nine. Reading adjacent activations yields a plausible dot product over the wrong columns. Gupta checked sampled rows against FP64 dot products using decoded checkpoint weights.

With the patch, the CPU buffer disappeared and the full graph shrank from eight segments to two. In isolation the new kernel took 127 microseconds, while MLX’s FP16 gather took 63. The relevant saving in this server came from replacing a synchronous CPU dependency in the existing execution path.

## Two queries can share a state and still choose different weights

Inkling’s depth attention reads hidden states from earlier layers. Two queries may score a state differently while consuming the same normalized version of it. Gupta changed the graph builder so consumers of the same state reuse one RMSNorm node. Queries that read the same set of states can also share the assembled tensor. The lookup is keyed by a graph tensor. Fresh values are still computed for each new token.

In single-token, single-query decode, the weighted sum can be the sole consumer of the softmax probabilities. Fusing both operations keeps probabilities in SIMD lanes and saves an intermediate write and read. Toggling only the depth changes in the same executable raised median decode from 7.77 to 12.17 tokens/s. All six complete short rewrites produced matching text, and median completion time fell from 4.12 to 3.71 seconds. That saved the user 410 ms, with prompt processing and reasoning still contributing to elapsed time.

## Which comparison produced the 2.4× figure?

The headline compares fixed-length decode on stock and fully patched builds. Both used the IQ1_S base, FP16 LoRA, a 4,096-token context and one request at a time. After warmup, each of three prompts ran twice with greedy decoding for 48 tokens. The stock median was 5.04 tokens/s and the patched median 12.17. The runs took place at different times with different power conditions and background loads. A later battery run reached 7.06 tokens/s. Four of six fixed-length generations matched token for token. The six matching finished rewrites in the depth toggle above came from a separate comparison.

A later change packed eight magnitudes into an integer. Across three alternating comparisons the isolated projection took 4–9% less time, with all 442,368 sampled outputs matching bit for bit. The 12.17 tokens/s figure predates that change. Gupta also tried DFlash 2 speculation. Sharing weight reads when draft tokens chose the same experts brought median rewrite time down from 5.06 to 4.87 seconds. Ordinary decoding took 4.82 seconds in that comparison. The trace locates a stall, fixed-length decode measures the hot path, and a complete reply captures prompt and verification work that can change which method wins.

Yug Gupta, published December 11 and updated December 12, 2026. [How I got Inkling 2 Mini to decode 2.4× faster on my Mac](https://www.yuggupta.com/blog/inkling-metal)
