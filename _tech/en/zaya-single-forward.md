---
id: zaya-single-forward
title: 2026-12-12 | How ZAYA verifies one draft and proposes the next in one pass
date: '2026-12-12'
lang: en
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- inference-serving
summary: Starting a new draft only after checking the last one reads weights and KV
  again. ZAYA1.5-8B-Diffusion uses the same weights for causal verification and masked
  diffusion drafting. The challenge for vLLM is to prepare useful next candidates
  before it knows how much of the current draft will survive.
translation_source: assistant-authored paired Chinese/English reading notes
permalink: /tech/en/zaya-single-forward/
source_url: https://vllm.ai/blog/2026-12-10-zaya1.5-8b-diffusion
long_read: true
published_at: '2026-12-12T08:47:42.816593+08:00'
updated_at: '2026-12-12T08:47:42.816593+08:00'
---
Starting a new draft only after checking the last one reads weights and KV again. ZAYA1.5-8B-Diffusion uses the same weights for causal verification and masked diffusion drafting. The challenge for vLLM is to prepare useful next candidates before it knows how much of the current draft will survive.

## Why one request needs eight rows and a canvas of sixteen

Eight causal rows carry a committed anchor and the previous seven drafts. Sixteen mask positions attend to confirmed context and to one another, excluding drafts that may be rejected. Once verification determines the accepted length and commits a new token, the runtime slices the corresponding seven positions from the canvas for the next draft. Different acceptance outcomes change the slice while sharing the same forward pass.

## Restoring draft dependence while reading KV once

Parallel mask predictions can be individually plausible yet unlikely as a sequence. A small Markov head adds a rank-256 bias conditioned on the previous token, then samples the seven candidates in order. Attention serves the 24 rows with their different masks from one KV read per layer. On selected agentic and reasoning prompts the single-pass design averaged 3.2 accepted tokens per step. Double-forward accepted 5.4, at the cost of a second full pass. Acceptance per step alone omits that read.

## Concurrency changes the payoff

On one GB300, throughput against autoregressive decoding of the same model reached 2.2× at one request and 1.7× at 128 requests. A separate result covers 649 multi-step tool tasks in EnterpriseOps-Gym. On matched GB200 hardware the benchmark finished 3.1× faster at the same task score. The concurrency sweep measures serving throughput. The second comparison measures time to complete a particular task suite.

## Accepted tokens per forward pass track the cost more closely

Dividing 5.4 accepted tokens by the two forward passes gives 2.7 per pass, below 3.2 for single-forward. The winner still depends on hardware utilization. On Blackwell with up to 32 requests, joint attention uses the TensorRT-LLM path in FlashInfer. Above that level it switches to FlashAttention 4 with per-request KV splits to keep a long request from holding up a step. Different backends make acceptance length insufficient to predict the throughput curve across devices.

Zyphra and Inferact · 2026-12-10 · [ZAYA1.5-8B-Diffusion on vLLM: Drafting and Verifying in One Forward Pass](https://vllm.ai/blog/2026-12-10-zaya1.5-8b-diffusion)
