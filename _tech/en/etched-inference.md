---
id: etched-inference
title: 2026-12-20 | Which baseline matters for a kernel on Etched silicon?
date: '2026-12-20'
lang: en
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- coding-agents
- inference-serving
summary: OpenAI measures a new kernel against an estimated ceiling, an existing prefill
  implementation against its tuned baseline, and decode gains at three concurrency
  levels.
translation_source: assistant-authored Chinese and English
permalink: /tech/en/etched-inference/
long_read: true
source_url: https://openai.com/index/faster-inference-with-etched/
published_at: '2026-12-20T08:39:29.798896+08:00'
updated_at: '2026-12-20T08:39:29.798896+08:00'
---
## From architecture documentation to a measurable kernel

A programming interface tells developers how to express an operation. It says much less about how fast that operation can run for a particular model. OpenAI says Etched’s architecture and programming environment were absent from its models’ training data. Given their documentation, the models built a Kimi-K3 Gated MLA kernel and used measured feedback to optimize it. The experiment includes both performance and numerical acceptance criteria.

After 28 hours the kernel reached 97% of an estimated roofline with output cosine similarity above 0.999. The denominator is a workload-specific ceiling derived from compute and memory-bandwidth limits. It measures headroom for that kernel. Whole-server utilization has a different denominator, and angular agreement between output vectors still allows numerical differences.

## Prefill gains after an engineering team has already tuned the code

The second experiment starts with a Kimi-K3-2.8T implementation already optimized by engineers and agents. After 30 more hours, per-chip prefill throughput improved by about 14.2% with cosine similarity above 0.999. Long prompts spend time in this phase before generation can begin. This measurement addresses input-processing capacity. Its baseline and clock are distinct from those of the from-scratch MLA experiment, so combining the two percentages would be misleading.

## Decode gains change with concurrency

For DeepSeek-V3.1 671B, reported decode gains were 27%, 49% and 116% at concurrency 1, 16 and 256 respectively, with KL divergence at or below 0.015 in each case. A narrower Kimi KDA decode-kernel test gained 21.25% over its engineering baseline at concurrency eight. Matching model, phase, concurrency and quality metric is essential to interpreting these results. The report gives neither a production request-length distribution nor queueing measurements or a change-by-change kernel trace. The largest decode gain therefore gives little basis for predicting an endpoint’s tail latency.

<a class="note-image-link" href="/assets/images/tech/etched-inference/method.png" target="_blank" rel="noopener" aria-label="DeepSeek-V3.1 decode speed gains at three concurrency levels · View original image ↗"><img src="/assets/images/tech/etched-inference/method.png" alt="DeepSeek-V3.1 decode speed gains at three concurrency levels" loading="lazy"><span class="note-image-action">View original image ↗</span></a>

*The measured gain over baseline rises from 27% at concurrency one to 116% at concurrency 256.*

OpenAI · 2026-12-18 · [From better models to faster inference with Etched](https://openai.com/index/faster-inference-with-etched/)
