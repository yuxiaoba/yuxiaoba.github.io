---
date: '2026-12-22'
published: true
layout: article
maintenance: daily-research
translation_source: assistant
writing_source: assistant
id: artificial-analysis-aa-agentperf-kimi-k31-2026-12
title: 2026-12-22 | How AA-AgentPerf compares three Kimi serving systems per megawatt
lang: en
source_type: tech
long_read: true
source_url: https://artificialanalysis.ai/hardware-inference-stack/datacenter
tags:
- inference-serving
summary: The two axes of an AA-AgentPerf curve count different things. One measures
  how much context a datacenter serves; the other measures the decode speed experienced
  by a request. The first Kimi K3.1 Pro results illustrate why a hardware comparison
  needs both a request-speed operating point and a definition of system power.
permalink: /tech/en/artificial-analysis-aa-agentperf-kimi-k31-2026-12/
published_at: '2026-12-22T12:20:11.594768+08:00'
updated_at: '2026-12-22T12:20:11.594768+08:00'
---
The two axes of an AA-AgentPerf curve count different things. One measures how much context a datacenter serves; the other measures the decode speed experienced by a request. The first Kimi K3.1 Pro results illustrate why a hardware comparison needs both a request-speed operating point and a definition of system power.

Artificial Analysis · 2026-12-21 · [AA-AgentPerf: Datacenter Inference Systems](https://artificialanalysis.ai/hardware-inference-stack/datacenter) · [First results](https://x.com/ArtificialAnlys/status/2135114583123935348)

### Replaying a growing coding session

The benchmark replays multi-turn coding trajectories with gaps for tool calls. Later turns bring back large prefixes. The system can prefill only new tokens if it retrieves reusable state in time. The published workload spans 1K–131K input tokens, averaging about 27K. Median output is about 150 tokens and P95 about 2K. Saturating a device with independent fixed-length requests would remove these reuse opportunities.

### Reading the two axes

Total throughput counts input and output, including input tokens served from KV cache, divided by accelerator power. It measures work served per megawatt of accelerators and does not include the full facility power bill. The default horizontal axis is the 25th percentile of request output speed, a rate roughly three quarters of requests met or exceeded. Timing starts after the first token, so a long initial wait will not appear on this axis.

### Comparing systems at a common operating point

At about 230 tokens/s per agent, the 40-GPU GB300 configuration reached about 20 million tokens/s/MW, around 1.25 times SN50+B200 and 2.3 times MI355X. It used disaggregated serving, NVFP4 and DFlash2. The heterogeneous system used 192 B200s for prefill and 128 SN50s for decode. At about 220 tokens/s it reached 17 million tokens/s/MW; decode alone at that point delivered about 1.6 times GB300's decode throughput per megawatt. The single eight-GPU MI355X node reached about 40 million tokens/s/MW when request speed dropped to 24 tokens/s. Scale, serving software, speculative decoding and operating point vary together. The comparison is informative about complete systems and explains how a decode-stage lead can coexist with lower overall throughput.
