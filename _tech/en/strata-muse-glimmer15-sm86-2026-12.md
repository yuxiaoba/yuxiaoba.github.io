---
id: strata-muse-glimmer15-sm86-2026-12
title: 2026-12-21 | How Strata advances several tokens per verification round on an
  RTX 3090
date: '2026-12-21'
lang: en
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- inference-serving
summary: Draft acceptance explains why a recurrence runs faster than code generation
  on the same card. Prompt processing dominates a long-context retrieval request.
long_read: true
source_url: https://github.com/alesha-pro/Strata/tree/muse-glimmer15-sm86
translation_source: assistant
permalink: /tech/en/strata-muse-glimmer15-sm86-2026-12/
published_at: '2026-12-21T08:37:50.701105+08:00'
updated_at: '2026-12-21T08:37:50.701105+08:00'
---
Strata fits the INT4 Muse Glimmer 1.5 30B target and its DFlash-2 assistant on one 24 GB RTX 3090. The reported 317.49 tokens/s comes from an integer recurrence. Two measurements explain the result: the cost of a verification round and the number of tokens that round delivers.

## What determines progress per round

The standalone runner verifies model files and repacks their matrices in memory. The single-card target uses the A8 path with FP32 accumulation. Under greedy generation the assistant proposes multiple tokens for the target to verify together. The CUDA 13 release build logged zero spill loads and stores across 195 compiler reports. Runtime throughput also depends on how often the drafts agree with the target.

With default settings, a C++ prompt took 24.692 ms per round and advanced 6.171 tokens on average, yielding 249.94 tokens/s. The recurrence took 24.966 ms per round and advanced 7.926 tokens. Nearly identical round times thus produced different decode rates. Positive-temperature sampling switches to serial target decoding, so changing sampling settings changes the execution path.

## The wait before decoding begins

A retrieval request asked for six values among 9,216 input tokens. One card returned all six and decoded at 284.00 tokens/s. Time to first token was 4.983 seconds out of 6.444 seconds total. For this short answer, most of the wait came before the first output. First-token timing includes setup and prefill. Total time excludes the initial weight load.

## Adding cards changes the numerical path

Two and four cards use mixed precision, with BF16 inputs for attention output and MLP down projections. The measurements used direct PCIe peer access. Across the three tasks the default engine matched all 16,051 output IDs against its predecessor when each topology was compared with its own reference. Reduction order can change across topologies. An intermittent rendering workload also affected the four-card release runs, complicating comparisons of kernel costs.

These results establish feasibility for a local interactive session. Each table entry covers one complete generation and the HTTP service handles one request at a time. Shared-service queueing and batching require different measurements.

alesha-pro · First Muse Glimmer branch implementation, December 19, 2026.  
[Strata · Muse Glimmer 1.5 30B on RTX 3090](https://github.com/alesha-pro/Strata/tree/muse-glimmer15-sm86)
