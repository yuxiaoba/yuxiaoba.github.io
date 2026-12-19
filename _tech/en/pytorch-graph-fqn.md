---
id: pytorch-graph-fqn
title: 2026-12-19 | Tracing CUDA graph hotspots back to PyTorch layers
date: '2026-12-19'
lang: en
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- observability
summary: Capture-time names and a post-run node-ID join preserve layer attribution
  across fusion and graph replay.
permalink: /tech/en/pytorch-graph-fqn/
translation_source: assistant
editorial_status: source-checked
long_read: true
source_url: https://pytorch.org/blog/performant-profiling-mapping-cuda-graph-kernels-to-fully-qualified-pytorch-layer-names/
published_at: '2026-12-19T08:51:02.463797+08:00'
updated_at: '2026-12-19T08:51:02.463797+08:00'
---
Capture-time names and a post-run node-ID join preserve layer attribution across fusion and graph replay.

## Why a replay loses layer names

In an eager trace, CPU operator ranges often identify the GPU kernels they launch. Inductor fuses operators, and CUDA graphs capture a sequence of launches for replay with one call. The original CPU launch events are absent on replay. Markers around Python calls cannot reliably attribute a long kernel inside that graph. A second eager run reveals layer names but can produce different kernels and fusion boundaries.

## Building the correspondence at capture

At compilation and graph capture, PyTorch preserves fully qualified module names and associates them with persistent CUDA 13.1 graph node IDs. Kernel events in the trace carry the same IDs, so attribution happens in a post-run join. A fused kernel can carry several layer names, preserving the many-to-one relationship. The mapping exists after warmup, allowing a later profiling window to be decoded without adding per-layer markers to each replay.



<a class="note-image-link" href="/assets/images/tech/pytorch-graph-fqn/figure.png" target="_blank" rel="noopener" aria-label="View full image ↗"><img src="/assets/images/tech/pytorch-graph-fqn/figure.png" alt="Graph node IDs connect replayed kernel events to model layers." loading="lazy"><span class="note-image-action">View full image ↗</span></a>

*Graph node IDs connect replayed kernel events to model layers.*

## Reading the annotated timeline

The example shows the same small convolutional network before and after attribution. Nsight Systems must record node-level events. A graph-level range alone contains no join key. The PyTorch profiler exposes the node ID in kernel activity events. The reported absence of additional runtime overhead concerns the offline attribution path. Compilation creates metadata and profiling itself still has costs. Layer names locate the responsible model code. Explaining memory, synchronization or compute bottlenecks requires timing and hardware evidence from the event.

Source · Alex Settle, Zeyuan “Faradawn” Yang · 2026-12-16 · [Performant Profiling: Mapping CUDA Graph Kernels to Fully Qualified PyTorch Layer Names](https://pytorch.org/blog/performant-profiling-mapping-cuda-graph-kernels-to-fully-qualified-pytorch-layer-names/)
