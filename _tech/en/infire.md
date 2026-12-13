---
id: infire
title: 2026-12-13 | How Infire hands a KV cache between GPU servers
date: '2026-12-13'
lang: en
published: true
layout: article
maintenance: daily-research
source_type: tech
long_read: true
source_url: https://blog.cloudflare.com/open-sourcing-infire/
tags:
- inference-serving
summary: An early reservation on the decode server lets prefill write directly into
  GPU memory. Cloudflare measures phase throughput and production tail latency in
  separate settings.
translation_source: assistant
permalink: /tech/en/infire/
published_at: '2026-12-13T08:35:34.437990+08:00'
updated_at: '2026-12-13T08:35:34.437990+08:00'
---
A long prompt can slow requests that are already streaming tokens. Prefill concentrates work on processing the input, while decode repeatedly reads state from memory to advance one token at a time. Cloudflare’s Rust inference engine, Infire, puts the phases on separate machines. That leaves a practical problem. How can the second machine resume at exactly the right position after the first processes the prompt just once?

## Why the phases use different topologies

Moving from Llama 4 Scout to Kimi K2.5 required support for routing a token to multiple experts and for a different cache layout. Kimi’s multi-head latent attention stores a compact KV representation and a positional key for each position. Kimi K2.7 Code retained a compatible architecture, so loading its weights accomplished much of the port. Engineers guided agents through kernel edits and benchmark runs. For prefill they also interleaved requests, allowing an upstream pipeline stage to start the next input while a downstream stage was still working on the previous one.

In the disaggregated configuration, prefill and decode each have a dedicated eight-H200 machine. Prefill uses four-way tensor parallelism across two pipeline stages (TP4/PP2). Decode uses eight-way tensor parallelism in a single stage (TP8/PP1). The router can share a node. Capacity can thus grow independently for input-heavy or output-heavy traffic. Different sharding arrangements also mean the sender needs to learn where the receiver expects to find its state.

## The receiver supplies addresses before the first token changes hands

The router assigns a request ID and sends the input to both servers. Prefill processes the prompt and samples the first output token. Meanwhile, decode tokenizes the input independently to work out how many pages to reserve. Infire preallocates GPU cache pages and registers them for RDMA at startup. Decode can therefore send the addresses, valid token counts and layout for its destination shards while the other machine is still computing.

<a class="note-image-link" href="/assets/images/tech/infire/handoff.png" target="_blank" rel="noopener" aria-label="Open the Infire handoff diagram"><img src="/assets/images/tech/infire/handoff.png" alt="The router dispatches the request, decode supplies the destination, and the KV cache flows back from prefill" loading="lazy"><span class="note-image-action">View original ↗</span></a>

The two arrows in opposite directions carry different things. Destination information travels first. The prompt’s KV state follows.

The request ID pairs the two operations. Prefill checks the prompt length, a digest of the ordered token IDs and layout compatibility. This prevents a cache that occupies valid memory but represents a different input from reaching decode. Mooncake Transfer Engine then writes directly between the two GPUs’ memories over RDMA. The receipt includes the first generated token ID. Prefill releases its local pages, and decode emits the first token and continues from the second. If the destination never arrives, completed pages are retained for up to 300 seconds. The implementation supports FP8 cache transfers and relies on private networking between servers.

## What the throughput and latency measurements capture

Workers AI benchmarked Kimi K2.7 Code in an isolated, production-like environment on machines with eight H200s each. At higher concurrency, Infire delivered up to about 44% more prefill throughput and about 14% more decode throughput than SGLang 0.5.18. The separate curves show where each advantage appears as concurrency increases. Adding their peaks would give a misleading estimate of request speedup.

Cloudflare separately reports that p90 time per token fell to roughly one-third of its previous value after Workers AI moved production traffic to disaggregated serving. This measures a change in deployment architecture. The handoff itself also has a cost that varies with input length and link utilization. For scale, the author estimates a BF16 cache at about 4.50 GB for 8K tokens and 144 GB for 256K. Even with eight fully utilized 400 Gb/s links the latter would take an ideal 360 milliseconds to move. Infire’s actual FP8 format halves the sizes and ideal times. Network contention still consumes time before decode can proceed.

## How long does a fast engine stay current?

Cloudflare released Infire under Apache 2.0 as a reference implementation and chose community engines for new deployments. Moving from K2.5 to K2.7 Code had reused an architecture. K3.1 Pro, released while the team was writing, changed attention, parameter count and data types together. Even when agents do some of the porting, engineers still review, validate and monitor the changes. For tasks that alternate between model calls and tools, a single phase’s token rate also explains only part of user-visible latency. Infire documents which operations can overlap, which state has to agree at the boundary, and why maintaining that topology across model generations carries its own cost.

Sven Sauleau, Cloudflare, December 11, 2026. [Open-sourcing Infire: Lessons from building an inference engine in Rust](https://blog.cloudflare.com/open-sourcing-infire/)
