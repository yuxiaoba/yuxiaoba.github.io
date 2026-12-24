---
id: bitsevolve-harmony
title: 2026-12-24 | How BitsEvolve tests a kernel change against a Scout investigation
date: '2026-12-24'
lang: en
published: true
layout: article
maintenance: daily-research
translation_source: assistant
tags:
- observability
- inference-serving
summary: A Scout investigation alternates model requests and tool calls. Datadog wanted
  its Harmony inference engine to keep slow investigations responsive while controlling
  GPU cost per generated token. BitsEvolve takes those service objectives into an
  agent-driven code optimization loop.
source_type: tech
long_read: true
source_url: https://www.datadoghq.com/blog/ai/building-high-interactivity-inference-stack-with-bitsevolve/
permalink: /tech/en/bitsevolve-harmony/
published_at: '2026-12-24T08:56:42.147583+08:00'
updated_at: '2026-12-24T08:56:42.147583+08:00'
---
A Scout investigation alternates model requests and tool calls. Datadog wanted its Harmony inference engine to keep slow investigations responsive while controlling GPU cost per generated token. BitsEvolve takes those service objectives into an agent-driven code optimization loop.

## Finding a delay on the investigation timeline

A long GPU kernel is an ambiguous target. Two kernels may overlap, the investigation may be waiting on a tool, and the next request may find most of its prefix in cache. The team records investigation, request, cache and kernel spans. It can also replay one MoE layer with realistic routing decisions. That gives a fast experiment whose result can be checked against the wait on the original timeline.

<a class="note-image-link" href="/assets/images/tech/bitsevolve-harmony/figure.png" target="_blank" rel="noopener" aria-label="View full image ↗"><img src="/assets/images/tech/bitsevolve-harmony/figure.png" alt="Subagents test local edits. The lead agent uses a loaded full-engine benchmark to decide which to combine." loading="lazy"><span class="note-image-action">View full image ↗</span></a>

*Subagents test local edits. The lead agent uses a loaded full-engine benchmark to decide which to combine.*

Layer 10 gives a concrete example. Two expert grouped GEMMs had a combined duration of 36.26 microseconds but finished in 24.54 microseconds with programmatic dependent launch. A candidate can shave microseconds off one GEMM and still extend the cycle by disturbing that overlap. Kernel hot reload lets the agents collect a new full-cycle trace on the same server. Weights, quantization and sampling settings stay fixed, and preserving the output distribution is an acceptance condition.

## Testing the integrated engine

A lead agent reads traces and dispatches competing ideas to subagents. They can change the engine and write microbenchmarks. The lead combines promising edits and measures complete decode cycles and end-to-end replays. Adaptive tree speculation illustrates the distinction. An early mistake in a linear draft wastes the rest of the chain. The tree can spend some of that budget on an early alternative and let the target verify a block. The team reports about 5% more decode throughput than a naive linear draft, a component result with a specific baseline.

The fork has a specific cost model. DSpark produces base logits for several positions together, then converts them into tokens with a lightweight sequential head. An alternative branch can reuse the base logits and rerun only the head. If the target rejects token two, work on the third position is useful only when the target’s replacement lands on the prepared alternative. The implementation couples randomness while preserving the required replacement distribution. Merely widening the tree would add verification work without guaranteeing an earlier token.

## When the slow span belongs to the waiting GPU

A replay of eight synthetic tokens across four GPUs put 23.9 microseconds in GPU 2’s reduction. Much of it was spent waiting for expert work on GPU 0. Assigning six experts to replicas on GPUs 1 and 2 shortened the reduction to 2.4 microseconds without editing that kernel. On full-model decode, dynamic assignment improved throughput over primary-only copies by 3.4% with one user and 4.7% with two.

Another imbalance lives inside a device. Even with a fixed verification batch of sixteen, routing to eighteen or nineteen distinct experts changes the tile count of the busiest thread block. Four warpgroups can share memory poorly when there are six tiles. Three groups handling two each free space for prefetch buffers without increasing the busiest group’s tile count. With nineteen experts, down-projection time fell 20% in a single-GPU microbenchmark. That local number cannot be added to the full-model replica result.

## What 200 tokens per second per user measures

For each request, Datadog divides total time including queueing, prefill and decode by output length. It takes the 90th percentile of those times per token, then inverts it. A short request with a long queueing delay can thus affect the result. On four B200s, Harmony met the Scout interactivity target at twice the concurrency of the previous managed endpoint. The team estimates 45% lower GPU cost per output token for that comparison. The public AgentX replay uses its own workload and token accounting. The two experiments answer different questions about workload transfer and cost.

Walid El bouchikhi, Guillaume Bertrand, Yash Gupta, Gabriel Schwab, Ani Ray, Julien Launay · 2026-12-23 · <a href="https://www.datadoghq.com/blog/ai/building-high-interactivity-inference-stack-with-bitsevolve/">Building the fastest, cheapest high-interactivity inference stack with BitsEvolve</a>
