---
id: cloudflare-tepd
title: 2026-12-24 | Cloudflare moves tokenization and vision encoding ahead of prefill
date: '2026-12-24'
lang: en
published: true
layout: article
maintenance: daily-research
translation_source: assistant
tags:
- inference-serving
summary: Even with prefill and decode separated, a load balancer can send a long prompt
  to a GPU that lacks its prefix. Workers AI scales tokenization, vision encoding,
  prefill and decode independently. The critical change is that the router knows the
  token IDs before choosing a prefill GPU.
source_type: tech
long_read: true
source_url: https://blog.cloudflare.com/tepd-disaggregation/
permalink: /tech/en/cloudflare-tepd/
published_at: '2026-12-24T08:56:42.147583+08:00'
updated_at: '2026-12-24T08:56:42.147583+08:00'
---
Even with prefill and decode separated, a load balancer can send a long prompt to a GPU that lacks its prefix. Workers AI scales tokenization, vision encoding, prefill and decode independently. The critical change is that the router knows the token IDs before choosing a prefill GPU.

## Looking up a prefix before choosing a GPU

A CPU service produces token IDs. The router uses them to find reusable blocks and select a prefill GPU. A local hit avoids a remote cache transfer, and a cached prefix covering an image can eliminate encoding altogether. QuALITY has several questions per article, making that reuse measurable. Across five validation-set replays at concurrency 48, GPU cache hits rise from 58.2% to 87.3% and the share of prompt tokens fetched from Mooncake falls from 33.2% to 5.0%. Median TTFT stays unchanged.

<a class="note-image-link" href="/assets/images/tech/cloudflare-tepd/figure.png" target="_blank" rel="noopener" aria-label="View full image ↗"><img src="/assets/images/tech/cloudflare-tepd/figure.png" alt="The router uses token IDs and cache information to choose a prefill worker and decide which images need encoding." loading="lazy"><span class="note-image-action">View full image ↗</span></a>

*The router uses token IDs and cache information to choose a prefill worker and decide which images need encoding.*

The router reproduces vLLM’s chained page hash from token IDs, image identifiers and the preceding page hash, then finds the longest contiguous cached prefix. GPU and host-memory pages belong to particular prefill pods. Distributed Mooncake pages are available across pods. In a staging test a remote read itself took only 8 ms at the median, but requests needing a read took 486 ms from arrival to scheduling, versus 11 ms for local hits. The remote path waited four to five scheduler steps instead of one. A routing cost based solely on network transfer time would miss most of the difference.

## Giving incoming images a request lifetime

Independent encoders can deliver embeddings before a request is scheduled. Each prefill GPU reserves a 4 GiB buffer. If a multi-image request times out waiting for the last image, embeddings already received can occupy the buffer indefinitely. The team's fix releases them at request termination unless another live request still needs them. In the multipage document experiment, four additional single-H200 encoders help TEPD reach 4.2× PD request throughput at concurrency 32, or 3.1× per active GPU. Reporting both ratios exposes the contribution of additional hardware.

The directory is eventually consistent. A prefix can be evicted after the router decides to skip encoding its image. A prefill pod that discovers a missing embedding fails promptly so the load balancer can retry against a newer cache view. On the normal path the encoder sends embeddings directly to GPU memory with per-image transfer IDs. The router sends tokens, image positions and IDs in parallel. Text pages can begin loading while images are in flight, provided retry and cleanup cover the races introduced by that overlap.

## Counting images as well as cached tokens

A replay of 512 multipage document questions used four to six pages per question, eight output tokens and three trials at concurrency 4, 16 and 32. Both architectures reused 99.36% of input tokens, so text-cache hits alone could not explain the throughput difference. At concurrency 32 TEPD encoded 278 images against 1,485 on the old path, and could process remaining images in parallel. At concurrency four the throughput ratio was 2.3×, growing under heavier load. The reported cache metric counts tokens while the queued resource may be a vision encoder.

## Production latency and the cost of remote tokenization

Across the production cutover, p95 TTFT drops from 10.31 to 4.96 seconds and prompt throughput rises 24.2%. Traffic mix and fleet size varied between windows. A controlled million-token test at 4.5 requests per second shows a cost hidden by the aggregate. Two remote tokenizer replicas raise median TTFT from 1.01 to 1.43 seconds versus local tokenization. One replica spends 10 ms tokenizing on average and 73 ms converting IDs to JSON. Whether disaggregation pays depends on what earlier routing saves downstream.

Kaushik Chatterjee, Kevin Flansburg · 2026-12-23 · <a href="https://blog.cloudflare.com/tepd-disaggregation/">Beyond prefill-decode: scaling open-weight multimodal LLMs with TEPD disaggregation</a>
