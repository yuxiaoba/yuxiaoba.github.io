---
id: ultrafast-bench
title: 2026-12-12 | How Ultrafast-Bench grades an agent-built decode engine
date: '2026-12-12'
lang: en
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- coding-agents
- inference-serving
summary: What should a coding agent deliver after eight hours to show that it improved
  an inference engine? Ultrafast-Bench defines a single-stream decode task, gives
  agents the same starting point on a specified hardware target and separates iteration
  tools from final grading.
translation_source: assistant-authored paired Chinese/English reading notes
permalink: /tech/en/ultrafast-bench/
source_url: https://ultrafast-bench.github.io/
long_read: true
published_at: '2026-12-12T08:47:42.816593+08:00'
updated_at: '2026-12-12T08:47:42.816593+08:00'
---
What should a coding agent deliver after eight hours to show that it improved an inference engine? Ultrafast-Bench defines a single-stream decode task, gives agents the same starting point on a specified hardware target and separates iteration tools from final grading.

## What the agent can change

The DeepSeek-V4.1-Flash task starts from an unfused SGLang implementation on four Blackwell GPUs. Its Harbor environment freezes the runtime shell, tests and timer while permitting edits to seven computational blocks. Agents can change computation, memory access and communication under a common input–output contract. A single-stream target rules out amortizing launches or weight reads by raising batch size.

## Faster iteration with a separate final check

A resident engine avoids repeated weight loading, a compilation cache cuts rebuilds and a GPU queue lets coding continue during experiments. Tiered checks reject bad candidates early, while frozen snapshots and ABBA timing reduce drift. Final grading rebuilds from trusted copies, checks numerical behavior on held-out prompts and lengths and times the slowest rank. In the project example, attempts within the same window rose from 15 to 105. Faster feedback gives the model more chances to correct a mistake.

## What the 944 tokens/s comparison measures

The detailed report gives 944 tokens/s for the best eight-hour agent run and 1,056 for the human-expert implementation. Its 54 days span the first human commit to the comparison revision. That interval does not measure continuous engineering hours or establish an equivalent labor saving. The task measures single-stream decoding on a fixed model and hardware target. It can distinguish search efficiency and validation quality, while multi-user queueing, cache contention and tail latency require other workloads.

naive.ai · 2026-12 · [Ultrafast-Bench: Can agents build a 1000+ token/s runtime overnight, or even beat human SOTA in one day?](https://ultrafast-bench.github.io/)
