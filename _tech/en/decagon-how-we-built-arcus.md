---
id: decagon-how-we-built-arcus
title: 2026-12-04 | How Arcus trains customer agents against stateful tools
date: '2026-12-04'
lang: en
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- agent-reliability
- inference-serving
summary: When a customer asks to activate a card, the agent must establish authorization
  and determine whether a previous tool call already changed the account.
translation_source: assistant
permalink: /tech/en/decagon-how-we-built-arcus/
long_read: true
source_url: https://decagon.ai/blog/how-we-built-arcus
published_at: '2026-12-04T08:52:44.287550+08:00'
updated_at: '2026-12-04T08:52:44.287550+08:00'
---
When a customer asks to activate a card, the agent must establish authorization and determine whether a previous tool call already changed the account. Decagon puts those dependencies into Arcus training environments. A conversation is judged against the applicable procedure, the tool record and what the agent ultimately tells the customer.

## Give actions observable consequences

An episode starts with an isolated simulated company state. Activating a card changes what a subsequent lookup returns, and tool fixtures can introduce controlled failures. The team reviews conversations alongside policies and tool evidence to distinguish model mistakes from simulator problems. Recurring conditions, such as acting on stale information after a correction or retrying an unconfirmed operation, become new scenarios.

Each training group contains eight full interactions. Deterministic checks cover requirements visible in execution records, while a model grades criteria that depend on meaning. Group rewards are centered without dividing by their standard deviation, which could magnify judge noise in near-uniform groups. Token losses are averaged across the batch so that individual errors in long failed conversations are not diluted by extra per-conversation normalization. Turn-level adjustments supplement episode rewards. A later self-distillation stage targets unstable turns: the student generates in its ordinary context, while a teacher with a hint supplies distributions on prefixes the student actually visits.

## Align asynchronous rollouts with training

Waiting for the longest conversation can leave devices idle. SGLang rollouts overlap with Megatron training, so some samples come from older policies. NVFP4 routed experts can also produce probabilities differing from the training engine. The system preserves tokens and expert routing, applies the same top-p mask in the trainer, and clips importance weights to bound the influence of extreme samples. Score centering addresses residual systematic drift. These corrections target the gap between the policy that generated the data and the probabilities used to update it.

## Two latency measurements on one chart

The 100 adherence-bench tasks use synthetic companies disjoint from training. All models share a minimal loop, policy catalog and tools. Each task has five fresh trials. A pass requires at least one exercised criterion and success on all applicable criteria. Arcus passed 378 of 500 trials, or 75.6%. Gemini 4 Carbon reached 86.4% in the same table. Arcus occupies a different point in the quality, estimated cost and latency trade-off.

<a class="note-image-link" href="/assets/images/tech/decagon-how-we-built-arcus/figure.webp" target="_blank" rel="noopener" aria-label="View original ↗"><img src="/assets/images/tech/decagon-how-we-built-arcus/figure.webp" alt="Benchmark points use estimated latency. The pale star substitutes latency measured in a separate production configuration." loading="lazy"><span class="note-image-action">View original ↗</span></a>

*Benchmark points use estimated latency. The pale star substitutes latency measured in a separate production configuration.*

The benchmark estimates $0.0107 per task and a 1.55-second median response, the latter from generated tokens and inference rates. A separate production configuration uses custom speculative drafters and lower concurrency, delivering a measured end-to-end p50 of 800 ms. The pale star pairs that production latency with the benchmark pass rate. Those coordinates come from different workloads, an important distinction when judging suitability for live customer support.

Decagon · 2026-12-03 · [How we built Arcus: Scaling RL for production customer agents](https://decagon.ai/blog/how-we-built-arcus)
