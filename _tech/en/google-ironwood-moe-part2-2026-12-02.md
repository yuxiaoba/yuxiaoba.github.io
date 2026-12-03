---
id: google-ironwood-moe-part2-2026-12-02
title: 2026-12-03 | Ironwood interleaves microbatches to hide MoE communication
date: '2026-12-03'
lang: en
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- systems-reliability
summary: A DeepSeek-V3 expert computation waits for dispatched tokens, and the next
  layer waits for the results to combine. At 8,192 Ironwood chips each device processes
  only one sequence per step, leaving little computation in which to hide communication.
  Google's second report traces the idle intervals within a training layer.
translation_source: assistant-authored paired Chinese/English reading notes
permalink: /tech/en/google-ironwood-moe-part2-2026-12-02/
long_read: true
source_url: https://developers.googleblog.com/benchmarking-moe-training-on-ironwood-part-2-pursuing-peak-performance/
published_at: '2026-12-03T08:49:35.559369+08:00'
updated_at: '2026-12-03T08:49:35.559369+08:00'
---
A DeepSeek-V3 expert computation waits for dispatched tokens, and the next layer waits for the results to combine. At 8,192 Ironwood chips each device processes only one sequence per step, leaving little computation in which to hide communication. Google's second report traces the idle intervals within a training layer.

## Finding compute to overlap with two transfers

Higher expert parallelism reduces weights to gather per device but sends tokens across a larger group. Splitting the local batch creates two independent microbatch chains. While the first dispatches tokens, the second runs attention. While the second dispatches, the first computes its experts. One combine still remains at the end, so the schedule brings forward the first microbatch's next-layer attention and fetches its weights separately. At one sequence per device, the halves come from different sequences to preserve independence.

<a class="note-image-link" href="/assets/images/tech/google-ironwood-moe-part2-2026-12-02/overview.png" target="_blank" rel="noopener" aria-label="Interleaving covers one microbatch&#x27;s transfer with another&#x27;s compute, then fills the gap between layers."><img src="/assets/images/tech/google-ironwood-moe-part2-2026-12-02/overview.png" alt="Interleaving covers one microbatch&#x27;s transfer with another&#x27;s compute, then fills the gap between layers." loading="lazy"><span class="note-image-action">View original image ↗</span></a>

*Interleaving covers one microbatch's transfer with another's compute, then fills the gap between layers.*

## Preserving the schedule through compilation

A compiler that fuses the chains back together can erase the intended overlap. The team splits a forward layer into eight phases with optimization barriers between them, while XLA remains free to schedule and fuse within a phase. Token and weight transfers use different directions on the three-dimensional torus to avoid contending for the same links. The ideal steady-state overlap in the diagram does not imply equal chip efficiency at every scale.

## Saving activations for tokens that actually arrive

Worst-case allocation for dropless routing at EP=16 would size a local buffer at sixteen times average load. The team reuses a buffer sized at three times the average, looping if necessary. Measured runs never needed the loop. A shared activation bank across 58 MoE layers stores only valid rows at a running offset, bringing total capacity to the equivalent of 1.2 times average load per layer. Overflow can fall back to recomputation during the backward pass. Worst-case behavior remains covered while common-case HBM use falls.

## Per-chip throughput still changes with scale

Inside one ICI domain, DeepSeek-V3 671B pretraining reached target quality at 4,997, 4,790 and 3,689 tokens/s/chip on 2,048, 4,096 and 8,192 chips. Effective model FLOPs utilization was 57%, 55% and 45%. These figures include scheduling, buffer layout and fused-kernel changes together. Dependency analysis and profiling explain individual mechanisms, while the headline throughput belongs to the complete stack.

Kevin Wang, Jesse Lu, Caitlin Stanton, Daniel Mandragona · 2026-12-02 · [Benchmarking MoE Training on Ironwood, Part 2: Pursuing peak performance](https://developers.googleblog.com/benchmarking-moe-training-on-ironwood-part-2-pursuing-peak-performance/)
