---
id: sglang-wide-beams
title: 2026-12-12 | How SGLang shares prompt reads across wide beam search
date: '2026-12-12'
lang: en
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- inference-serving
summary: Generative retrieval must return many valid catalog items for one request.
  Beams share a long prompt and diverge over short output IDs. Treating them as independent
  requests rereads the same context, while checking catalog validity through Python
  at every step leaves gaps between GPU operations.
translation_source: assistant-authored paired Chinese/English reading notes
permalink: /tech/en/sglang-wide-beams/
source_url: https://www.lmsys.org/blog/2026-12-11-sglang-generative-retrieval
long_read: true
published_at: '2026-12-12T08:47:42.816593+08:00'
updated_at: '2026-12-12T08:47:42.816593+08:00'
---
Generative retrieval must return many valid catalog items for one request. Beams share a long prompt and diverge over short output IDs. Treating them as independent requests rereads the same context, while checking catalog validity through Python at every step leaves gaps between GPU operations.

## Moving catalog constraints into decoding

SGLang treats a beam group as a scheduling unit within a request, enabling continuous batching across widths. Trie-Head uses catalog-ID prefixes to select valid successors on the GPU while preserving full-vocabulary scores. Beams remain comparable even when prefixes have different numbers of valid continuations. The catalog ships as a model-side file, avoiding retraining and per-token Python callbacks.

## Handling the common prefix separately

LinkedIn’s shared-context attention groups up to 128 beams in a tile, streams common prompt keys and values once, and serves each beam’s query from that read. The short, divergent suffixes receive separate treatment. Wide beams and long prompts amplify the avoided memory traffic. Reducing CPU launch gaps is a separate optimization. The report distinguishes current synchronization improvements from beam CUDA Graph support planned for the next release.

<a class="note-image-link" href="/assets/images/tech/sglang-wide-beams/figure.png" target="_blank" rel="noopener" aria-label="View original"><img src="/assets/images/tech/sglang-wide-beams/figure.png" alt="The left panels sweep concurrency. The right panels show admissible request rates at a fixed p95 budget." loading="lazy"><span class="note-image-action">View original ↗</span></a>

*The left panels sweep concurrency. The right panels show admissible request rates at a fixed p95 budget.*

## Capacity at a fixed tail-latency target

On one H200 at a 1.2-second p95 target, Hiring Assistant sourcing rose from 6 to 24 requests/s and qualification retrieval from 3 to 28. This measures admissible load at a latency budget. The separate 66.9% reduction concerns mean latency with next-release CUDA Graphs on a B300, a 0.6B model and one request in flight. It cannot be added to the H200 capacity gains. The results isolate catalog filtering, prompt bandwidth and launch overhead as different deployment considerations.

## Why constrained search keeps the full-vocabulary normalizer

Renormalizing over only legal continuations could artificially lift a beam with a single legal successor. Trie-Head retains the needed active-codebook scores while streaming the full-vocabulary normalizer, and the team checks them against dense scoring. Attention has a related merge step. It computes shared-prefix and per-beam suffix attention separately, then combines their online-softmax statistics. Both optimizations depend on preserving the meaning of the original score.

NVIDIA and the SGLang team · 2026-12-11 · [Generative Retrieval in SGLang: Production-Scale Constrained Beam Search](https://www.lmsys.org/blog/2026-12-11-sglang-generative-retrieval)
