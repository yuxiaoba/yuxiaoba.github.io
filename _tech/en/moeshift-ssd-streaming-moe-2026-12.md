---
id: moeshift-ssd-streaming-moe-2026-12
title: 2026-12-21 | How MoEShift gets experts from SSD to Metal in time
date: '2026-12-21'
lang: en
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- inference-serving
summary: A 6,071-token prompt decoded at 37.94 tokens/s on a 24 GB M4 Pro. Phase-specific
  buffers and a demand-based expert cache explain what fits in the reported process
  footprint.
long_read: true
source_url: https://github.com/davide-troiani/moeshift
translation_source: assistant
permalink: /tech/en/moeshift-ssd-streaming-moe-2026-12/
published_at: '2026-12-21T08:37:50.701105+08:00'
updated_at: '2026-12-21T08:37:50.701105+08:00'
---
A sparse mixture-of-experts model uses only some of its experts at a time. A Mac can keep the rest on SSD, but generation may stall whenever the router selects an expert still on disk. MoEShift builds on llama.cpp-omni lookahead scheduling and makes separate memory decisions for prompt processing and generation.

## Prediction schedules reads and the router selects experts

The runtime arranges quantized expert weights into contiguous regions and reads likely experts ahead of demand, overlapping storage access with current-layer computation. A selected expert missing from memory still gets fetched on demand. This preserves both the router decision and the original quantized bytes. A wrong prediction costs I/O and potentially a stall. Prefetch alone earns no long-term cache credit, so repeated guesses cannot manufacture evidence of actual reuse.

## Different buffers for prompt processing and generation

Several prompt tokens in a microbatch can use the same expert. Prefill groups work by expert and uses a shared bank. Before switching phases the runtime drains reads and invalidates obsolete mappings. Decode uses smaller per-layer windows. The default packed Qwen4 configuration assigns 11 recent slots and 10 protected slots per layer. Each actual request adds a vote whether it hits or misses. Scores decay with a half-life of 32 updates, allowing frequently requested experts to survive temporary changes in demand.

## Reading the 2.89 GB measurement

The comparison used identical Qwen4-35B-A3B IQ3_XXS GGUF files on one 24 GB M4 Pro. On a 6,071-token prompt MoEShift reached 739.42 tokens/s in prefill and 37.94 in decode. macOS measured a lifetime peak inference-process footprint of 2.89 GB. Splash nearly matched its prefill at 738.79, decoded at 28.55 and peaked at 11.17 GB. BigMoeOnEdge decoded at 13.41 with a similar 2.88 GB footprint. Relaxing its budget raised decode to 26.47 at 8.34 GB. The memory allowance changes the baseline itself.

On the 83-token prompt MoEShift reached 64.68 tokens/s in prefill and 40.10 in decode at 2.79 GB peak. Each configuration ran each prompt once, sequentially, generating 512 tokens at temperature zero with thinking disabled and no prompt-cache hits. MoEShift disabled speculative decoding while Splash used its DFlash2 draft. The footprint measures the process. System-wide memory consumption and concurrent-service throughput are separate questions for this single-request local server.

davide-troiani · Engine comparison added to the project documentation on December 19, 2026.  
[MoEShift](https://github.com/davide-troiani/moeshift)
