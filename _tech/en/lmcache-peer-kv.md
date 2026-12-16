---
id: lmcache-peer-kv
title: 2026-12-16 | When fetching a KV cache hit takes longer than recomputing
date: '2026-12-16'
lang: en
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- inference-serving
summary: The same roughly 7,000-token gpt-oss-20b prompt hit the same remote KV cache.
  Over TCP, fetching produced the first token 1.6× faster at eight concurrent requests,
  yet lost to recomputation at 24. Prefix length was unchanged. The costs after the
  lookup had moved.
translation_source: assistant-authored paired Chinese/English reading notes
long_read: true
source_url: https://blog.lmcache.ai/en/2026/12/15/p2p-peer-or-recompute/
permalink: /tech/en/lmcache-peer-kv/
published_at: '2026-12-16T08:48:36.747319+08:00'
updated_at: '2026-12-16T08:48:36.747319+08:00'
---
The same roughly 7,000-token gpt-oss-20b prompt hit the same remote KV cache. Over TCP, fetching produced the first token 1.6× faster at eight concurrent requests, yet lost to recomputation at 24. Prefix length was unchanged. The costs after the lookup had moved.

## Lookup, network and device copy each take time

A peer hit must locate the data, transfer it to local host memory and copy it to the GPU. The estimate adds lookup time to bytes divided by effective bandwidth for each copy. Each transfer gets only its share of the link. Readers can contend at the holder’s egress, and several holders can converge on one reader’s ingress. The alternative also changes with load. For Qwen3-8B at about 7,000 tokens, recomputation rose from 0.22 seconds with one request to 2.87 seconds with 32.

<a class="note-image-link" href="/assets/images/tech/lmcache-peer-kv/figure.png" target="_blank" rel="noopener" aria-label="A peer hit has three components. Network copy and recomputation move the break-even point."><img src="/assets/images/tech/lmcache-peer-kv/figure.png" alt="A peer hit has three components. Network copy and recomputation move the break-even point." loading="lazy"><span class="note-image-action">View original ↗</span></a>

*A peer hit has three components. Network copy and recomputation move the break-even point.*

## Equal token counts can mean different byte counts

Abdullah Yousaf tested four attention layouts on two eight-H200 nodes with vLLM 0.32.0 and NIXL/UCX, sweeping roughly 1,200–30,000 tokens and one to 32 in-flight requests. Full-attention layers retain the entire prefix, while window layers transfer only the final window. Their crossover points can differ at the same prompt length. In one 24-request Qwen3-8B test, peer hits took 9.7 seconds at the median and 19.1 seconds at the slow end, against 1.3–1.4 seconds to recompute. A better hit rate can therefore accompany worse time to first token.

## Where to make the decision

Every tested RDMA peer hit beat recomputation, by 4.4–6.2× at the heaviest load. On TCP, bytes per token and link sharing both mattered. The measured LMCache version fetched every peer hit. The author considers a per-request comparison inside LMCache or rules supplied by an external controller informed by topology and measurements. The former can react to current load. The latter centralizes policy but reacts only when rules change. The study reached four peers, and confirming the active transport is essential to interpreting its measurements.

Abdullah Yousaf · 2026-12-15 · [When Loading KV Cache From a Peer Beats Recomputing It](https://blog.lmcache.ai/en/2026/12/15/p2p-peer-or-recompute/)
