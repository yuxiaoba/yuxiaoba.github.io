---
id: qvac-grid
title: 2026-12-19 | How QVAC Grid shortens host work between GPU steps
date: '2026-12-19'
lang: en
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- inference-serving
summary: How native scheduling, CUDA graphs and precompiled kernels affect single-stream
  and concurrent decoding.
permalink: /tech/en/qvac-grid/
translation_source: assistant
editorial_status: source-checked
long_read: true
source_url: https://qvac.tether.io/blog/qvac-grid-under-the-hood
published_at: '2026-12-19T08:51:02.463797+08:00'
updated_at: '2026-12-19T08:51:02.463797+08:00'
---
How native scheduling, CUDA graphs and precompiled kernels affect single-stream and concurrent decoding.

## The scheduler has a deadline every step

Autoregressive decoding advances a few tokens per step. Even a fast kernel can leave the GPU idle if the host is late selecting the next batch. QVAC Grid reimplements SGLang’s scheduler, memory pools and prefix cache in C++ on LibTorch. At startup it selects measured defaults for the model and GPU, including cache capacity, memory budget and the batch shapes to capture as CUDA graphs. These choices make the frequently executed path repeatable.

## Keeping compilation outside the serving process

Supported architectures have precompiled kernel packages. A separate process handles runtime compilation. A captured batch shape replays the step with one host submission, while other shapes execute operation by operation. The CPU can launch a new batch before finishing host-side processing of the previous results. Kernel fusion and selection for long prompts add further changes. A comparison with another engine therefore includes scheduling, kernel choices, graph coverage and overlap alongside language-runtime overhead.

The experiment controls two other variables that matter for interpretation. All three DeepSeek engines used DSpark and prefix caching was disabled. KV capacity was matched on H100. The 16K comparison therefore avoids differing prefix-hit rates, but cannot establish the winner for a multi-turn service with a long shared system prompt. Single-user generation speed and total tokens produced by a node at fixed concurrency have separate denominators.

## Single-stream speed and aggregate decode throughput

The DeepSeek-V4.1-Flash comparison starts all users together with 16,384 input and 1,024 output tokens per request. On eight B300s a single user received 509 output tokens/s, compared with 270 for vLLM 0.35.0 and 195 for the specified SGLang nightly. At 64 concurrent users on eight H100s, Grid delivered 7,568 aggregate output tokens/s, 24% and 39% above those engines. Weight formats differ between H100 and B300. Synchronized starts and fixed output lengths also leave the waiting-time tail of mixed live traffic unmeasured.

Source · Thomas Blanc · 2026-12-18 · [QVAC Grid Under The Hood: A C++ Engine With No Python In The Serving Process](https://qvac.tether.io/blog/qvac-grid-under-the-hood)
