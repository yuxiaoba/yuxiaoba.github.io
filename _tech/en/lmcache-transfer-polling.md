---
id: lmcache-transfer-polling
title: 2026-12-24 | Why a completed KV load can miss a scheduling step
date: '2026-12-24'
lang: en
published: true
layout: article
maintenance: daily-research
translation_source: assistant
tags:
- inference-serving
- observability
summary: An LMCache change targets an interval that's easy to miss. KV data may be
  available while the vLLM scheduler still considers the request blocked. For someone
  waiting on a first token, notification delay is as real as transfer time.
source_type: tech
long_read: true
source_url: https://github.com/LMCache/LMCache/pull/7450
permalink: /tech/en/lmcache-transfer-polling/
published_at: '2026-12-24T08:56:42.147583+08:00'
updated_at: '2026-12-24T08:56:42.147583+08:00'
---
An LMCache change targets an interval that's easy to miss. KV data may be available while the vLLM scheduler still considers the request blocked. For someone waiting on a first token, notification delay is as real as transfer time.

## How a completion misses a step

The old multiprocess connector checked for finished loads just after the worker queued that step's GPU work. A load completing during the GPU computation missed the check. The scheduler could learn about it one or two steps late. Load completion, worker observation and scheduler notification are distinct events. Byte counts and link bandwidth alone cannot account for the last interval.

## Checking again before returning step output

The PR uses a new vLLM connector hook. While a load is pending, the worker checks again after GPU work finishes, before sending step output. The existing interface reports each completion once. This is the only extra check on the default single-GPU uni executor. The mp executor can also poll every 0.4 ms between steps, a branch outside the experiment. LMCache's multiprocess connector and vLLM's mp executor are independent choices.

## Which requests saved 50 milliseconds

The author used one L40S, vLLM 0.35.0rc1 and Qwen2.5-7B-Instruct with dummy weights. After warming 40 sessions, the same follow-ups with 8K–30K prompts ran at 1 QPS in off/on/on/off order. For requests that loaded from LMCache, mean worker observation time changed only from 83 to 80 ms. Mean scheduler observation dropped from 132 to 80 ms, and median TTFT from 265 to 215 ms. Other requests showed no consistent direction, while mean inter-token latency stayed at 30.5–30.7 ms. The comparison localizes the gain to notification timing. Multi-GPU throughput with real weights remains a separate question.

theminjunchoi · 2026-12-14 · <a href="https://github.com/LMCache/LMCache/pull/7450">[MP] Let vLLM poll for finished transfers between steps</a>
