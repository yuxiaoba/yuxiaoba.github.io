---
id: specbench-agent-traffic
title: 2026-12-23 | SpecBench measures when a drafter crowds out prefix cache
date: '2026-12-23'
lang: en
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- inference-serving
summary: A short prompt reveals how many target-model steps a drafter saves, but misses
  the cost of a returning user bringing a long conversation back to the server.
permalink: /tech/en/specbench-agent-traffic/
translation_source: assistant-authored bilingual editorial notes
long_read: true
source_url: https://github.com/Infinity-AI-Institute/specbench
published_at: '2026-12-23T12:21:41.366414+08:00'
updated_at: '2026-12-23T12:21:41.366414+08:00'
---
Infinity · 2026-12-22 (project announcement)  
[SpecBench](https://github.com/Infinity-AI-Institute/specbench)

## Comparing decoders on the same session history

A short prompt reveals how many target-model steps a drafter saves, but misses the cost of a returning user bringing a long conversation back to the server. SpecBench replays multi-turn coding sessions of roughly 2K–32K tokens, with prefix caching enabled, using Qwen4-35B-A3B-FP8 on one B300. The baselines include speculation off, the model's native MTP head and three external DFlash2 drafters. Each sees the same recorded history from a different model, with no simulated think time. This controls the comparison while delimiting its resemblance to live interaction.

## Cache hits explain the reversal

For one user native MTP with three draft tokens delivered 532 output tokens/s against 350 without speculation. It remained 13% ahead at 128 users, then fell to 64% of baseline throughput at 256. DFlash2 accepted more tokens per step but left less cache for conversations. At 128 users, prompt-cache hits were 71% for baseline and MTP, versus 44–46% for the three DFlash2 variants. At 256 they were 61%, 23% and about 10%. Reprocessing evicted histories consumed the savings from decoding. Median first-token wait at that load rose from 0.2 s without speculation to 9.7 s for MTP and 15–16 s for DFlash2.

<a class="note-image-link" href="/assets/images/tech/specbench-agent-traffic/infinity-ai-specbench-2026-12.png" target="_blank" rel="noopener" aria-label="View original ↗"><img src="/assets/images/tech/specbench-agent-traffic/infinity-ai-specbench-2026-12.png" alt="As concurrency grows, the throughput advantage over decoding without speculation disappears." loading="lazy"><span class="note-image-action">View original ↗</span></a>

*As concurrency grows, the throughput advantage over decoding without speculation disappears.*

## What differences does the benchmark resolve?

Each point averages two server starts. The project treats differences below 4% as ties, including all differences between the three DFlash2 variants. Draft lengths of three for MTP and seven for DFlash2 were not tuned by load. Under a steady eight requests/s all methods kept up, yet baseline median TTFT was lower at 48 ms. Correctness also needs its own check. On this vLLM build even greedy baseline runs can differ token by token. A separate likelihood check found no excess of unlikely tokens under speculation, evidence for the verification path with less force than a proof of distributional equivalence.
