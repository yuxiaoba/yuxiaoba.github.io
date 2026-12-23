---
id: ora-stateful-serving
title: 2026-12-23 | How SGLang keeps a long visual session consistent
date: '2026-12-23'
lang: en
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- inference-serving
summary: Ora ties replanning at 6 Hz to a target sequence at 30 Hz.
permalink: /tech/en/ora-stateful-serving/
translation_source: assistant-authored bilingual editorial notes
long_read: true
source_url: https://docs.sglang.io/cookbook/autoregressive/Amazon/Ora
published_at: '2026-12-23T12:21:41.366414+08:00'
updated_at: '2026-12-23T12:21:41.366414+08:00'
---
SGLang · 2026-12-22 (project announcement)  
[Amazon Ora](https://docs.sglang.io/cookbook/autoregressive/Amazon/Ora)

## Two clocks govern one update

Ora ties replanning at 6 Hz to a target sequence at 30 Hz. The model generates a five-token action chunk and a frozen decoder turns it into five successive targets. Replanning has about 166.7 ms, including camera input, visual prefill and occasional text reasoning. Converting median decoding time directly into a supported client count would miss those stages and the queue created when several clients submit together.

## What survives attention eviction?

A long session can accumulate over a million tokens. Keeping full-attention KV for every camera frame would exhaust the positional window. The native session interface distinguishes transient observations from retained reasoning turns, evicts selected full-attention pages and continues folding steps into 24 Gated DeltaNet recurrent states. The next transient turn reuses three-axis M-RoPE positions from the end of the retained prefix. Moving a text cursor alone cannot implement these semantics. Attention content, recurrence and positions each need their own treatment and must stay isolated by client.

## Testing eviction and isolation separately

Partial and full eviction were compared with an eager reference using explicit selective attention and continuous recurrence, matching greedy output on 16 of 16 checks. A separate deterministic B200 test compared solo execution with four or six concurrent clients and matched all 1,770 tokens. A 50-step soak examined latency drift with and without eviction. These tests distinguish agreement with a reference, interference between clients and accumulating cost over time. Bit-exact parity in deterministic mode does not establish the same guarantee for the default FP4 fast path.
