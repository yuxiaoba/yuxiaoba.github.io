---
date: '2026-12-17'
lang: en
published: true
layout: article
maintenance: daily-research
translation_source: assistant-authored bilingual notes
id: letta-swarm-harnesses
title: 2026-12-17 | How four parallel workers search for vLLM optimizations
source_type: tech
source_url: https://www.letta.com/blog/swarm-harness/
long_read: true
tags:
- multi-agent
- inference-serving
summary: Fresh contexts, shared memory and mixed models changed the optimizations
  found on an eight-B300 replay.
permalink: /tech/en/letta-swarm-harnesses/
published_at: '2026-12-25T08:47:23.970889+08:00'
updated_at: '2026-12-25T08:47:23.970889+08:00'
---
A single coding agent carries the hypotheses and failures of each attempt into the next. That history can prevent duplicate work and keep exploration on a narrow path. Letta compares single agents, homogeneous teams and mixed teams on a fixed inference-engine snapshot, measuring the speed of the engine they deliver.

## Give workers independent histories and a shared record

A coordinator assigns directions to four workers with fresh contexts and branches. A worker investigating communication need not carry every failed attention or expert-kernel experiment in its prompt. Workers exchange messages and record selected findings in a Git-backed shared memory filesystem. The coordinator can pass along validated leads while preserving room for independent exploration.

Communication is an engineering cost. A speedup is only actionable to another worker if the baseline and workload travel with it. Sharing every intermediate message would undermine independence. The article’s attempt histories distinguish retained and abandoned directions. They illustrate the authors’ explanation, while the comparison leaves parallel compute, shared memory and model diversity partly confounded.

## Measure the code on the same replay

Each run receives an eight-GPU B300 node and the same vLLM snapshot serving DeepSeek-V4.1-Flash. Workers can edit engine code while weights and precision stay fixed. The evaluator replays 170 AgentX requests, checking identical outputs and the absence of latency regressions. The reported speedup concerns decoding on the modified engine relative to the initial configuration.

After six hours, one Opus 5.5 agent delivered a 3.7% gain. Four Opus workers delivered 7.7%, four Gemini 4 Carbon workers 7.9%, and two workers of each type under an Opus coordinator 11.5%. At twelve hours the all-Opus team reached 11.7% against 5.0% for one Opus agent. There was one run per six-hour curve. Parallel workers also consume model calls concurrently, so equal elapsed time does not establish equal cost or the expected gain over repeated runs.

## Use parallel readers to form a persistent memory

In FrontierMemory v1.2 workers read different portions of past trajectories and consolidate findings for subsequent tasks. Letta Dream scored 82.2% with Fable 5.2, 73.3% with Gemini 4 Neon and 66.7% with Opus 5.5. This is evidence on another task with the same design question: which discoveries merit shared memory, and which tentative judgments should remain local? Its scores measure downstream use of memory and cannot serve as repeated trials of the vLLM optimization.

Letta · 2026-12-16 · [Swarm Harnesses](https://www.letta.com/blog/swarm-harness/)
