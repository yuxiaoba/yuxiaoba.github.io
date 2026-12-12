---
id: astra-persistent-mode
title: 2026-12-12 | Task cost and long-running work with GPT-6.3 Astra
date: '2026-12-12'
lang: en
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- coding-agents
- agent-reliability
summary: 'Selecting a coding model involves three different quantities: token prices,
  cost per task and how long the environment may stay occupied. OpenAI’s Astra release
  reports benchmark costs per task alongside experiments that let the same model work
  on a problem for much longer.'
translation_source: assistant-authored paired Chinese/English reading notes
permalink: /tech/en/astra-persistent-mode/
source_url: https://openai.com/index/introducing-gpt-6-3-astra
long_read: true
published_at: '2026-12-12T08:47:42.816593+08:00'
updated_at: '2026-12-12T08:47:42.816593+08:00'
---
Selecting a coding model involves three different quantities: token prices, cost per task and how long the environment may stay occupied. OpenAI’s Astra release reports benchmark costs per task alongside experiments that let the same model work on a problem for much longer.

## Reading success and cost together

OpenAI reports 67.3% at $4.40 per task for Astra on Terminal-Bench 4.1, against 65.8% at $49.98 for Claude Fable 5.2 and 61.2% at $5.82 for Gemini 4 Neon. On the Vals Index v2.3 professional-work evaluation, Astra scored 71.7% at $15.94 and Gemini 69.8% at $7.36. The cost ordering changes with the workload even as Astra retains the higher score in those pairings.

## What a longer wall-clock budget buys

Persistent mode lets a single request continue across attempts beyond the usual duration of max effort. With up to 24 hours per problem on internal evaluations, research mathematics rose from 67.3% at max effort to 78.5%. KernelGen 1P, which tests correctness and performance on custom hardware, rose from 60.8% to 76.5%. These comparisons change the time budget. They show gains on selected hard tasks while leaving typical interactive latency and cost per task open.

## From token rates to a service budget

At launch the API rates per million tokens were $8 for input, $0.40 for cached input and $40 for output. Repeated reads of the same context are sensitive to cache hits, while generating code and retrying tests can accumulate output and environment occupancy. OpenAI also reports a 25% serving-speed increase over the previous generation in standard and fast modes. Tool waits and retries still affect the completion time of the whole agent program.

## Evaluating when a persistent agent should stop

The release also considers persistence alongside adherence to constraints. Allowing alternative approaches led to more completed tasks. When a constraint is itself part of the request, reaching the apparent goal by another route can be an error. This matters for programs operating independently for hours. Final-artifact success alone says little about whether the agent respected the authorized path. Benchmark score, cost and constraint adherence require separate measurements.

OpenAI · 2026-12-11 · [Introducing GPT-6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra)
