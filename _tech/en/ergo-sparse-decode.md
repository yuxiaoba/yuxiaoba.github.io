---
id: ergo-sparse-decode
title: 2026-12-23 | Which expert weights can Ergo skip during decoding?
date: '2026-12-23'
lang: en
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- inference-serving
summary: Routing already sends each token to a subset of experts.
permalink: /tech/en/ergo-sparse-decode/
translation_source: assistant-authored bilingual editorial notes
long_read: true
source_url: https://vllm.ai/blog/2026-12-22-ergo-activation-sparsity
published_at: '2026-12-23T12:21:41.366414+08:00'
updated_at: '2026-12-23T12:21:41.366414+08:00'
---
Roberto L. Castro · 2026-12-22  
[Exploiting Activation Sparsity in Amazon Ergo](https://vllm.ai/blog/2026-12-22-ergo-activation-sparsity)

## Which reads can zeros eliminate?

Routing already sends each token to a subset of experts. Ergo adds a second source of sparsity inside each selected expert. Squared ReLU makes 84–97% of the inputs to its down projection exactly zero. If every token assigned to the expert in this step is zero in a channel, the kernel can skip reading that weight row without changing the result. There is no pruning threshold or retraining. The bytes saved depend on the union of active channels across the expert's tokens, so high sparsity for an individual token does not determine batch-level savings.

## Why can reading more bytes finish sooner?

On Hopper a separate step builds each expert's active-row list, and software dequantization lets the kernel pack rows from different scale groups. Blackwell has native block-scaled arithmetic, but the scale layout must match the tensor core's block structure. Skipping empty rows alone does not pack active rows from different groups together. Re-encoding weights at load time makes that packing possible. On B300 at batch 16, the eight-bit sparse path read 82 MB per step versus 45 MB for four-bit sparsity, yet sent about 10,000 rather than 33,000 rows to the tensor cores. The dense path read 146 MB. Memory traffic and useful tensor-core work tell different parts of the story.

## When does dense execution regain the lead?

On B200 AgentX coding traffic, decode speed per user improved by 7–10% at four to 32 concurrent sessions. Random prompts produced a separate peak of 16%. More tokens routed to one expert enlarge the union of active rows while list construction and packing still cost time. The prototype defaults to dense execution above 64 tokens per step, counting draft tokens. Raising that threshold exposed the crossover: on random requests with 1,024 input and 1,024 output tokens, dense execution pulled ahead between 96 and 128 concurrent requests. The dispatch threshold counts tokens in a step, while the experiment varies concurrent requests.
