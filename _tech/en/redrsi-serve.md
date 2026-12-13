---
id: redrsi-serve
title: 2026-12-13 | How RedRSI-Serve tests inference optimizations and revises its
  own workflow
date: '2026-12-13'
lang: en
published: true
layout: article
maintenance: daily-research
source_type: tech
long_read: true
source_url: https://github.com/redai-studio/RedRSI-Serve
tags:
- inference-serving
- self-improvement
- multi-agent
summary: Hot updates and numerical checks let a fixed solver test more engine changes
  within a time budget. A separate audit revises how specialists choose and evaluate
  their next change.
translation_source: assistant
permalink: /tech/en/redrsi-serve/
published_at: '2026-12-13T08:35:34.437990+08:00'
updated_at: '2026-12-13T08:35:34.437990+08:00'
---
How many meaningful changes can an agent test in five hours of inference tuning? A small kernel edit can entail reloading weights, capturing graphs and replaying traffic. The RedRSI Team treats the cost of validating a change as part of the optimization problem. It holds the solver model fixed. What learns across runs is the engineering process that assigns a bottleneck to a specialist, tests the proposed change and decides which experience to reuse.

## What changes in each loop

The inner loop runs specialists concurrently. A kernel agent follows a profile to a hot operator, a scheduling agent inspects queues and KV usage, and a communications agent examines cross-device overhead. Their proposals share an evaluation cluster. As one bottleneck clears, the coordinator reallocates roles. After expert computation improves, for instance, the next device slot may be better spent investigating indexing or graph capture. An ablation held the hot-swap runtime and concurrency of four constant. On Qwen-Next with eight H800s, fixed roles reached 1.40× baseline throughput and dynamic roles reached 1.44×. That modest gap isolates the incremental effect of reallocating roles.

<a class="note-image-link" href="/assets/images/tech/redrsi-serve/workflows.png" target="_blank" rel="noopener" aria-label="Open the dual-loop workflow diagram"><img src="/assets/images/tech/redrsi-serve/workflows.png" alt="Specialists submit patches to a verification runtime above, while an auditor uses traces to revise roles, stages and memory below" loading="lazy"><span class="note-image-action">View original ↗</span></a>

Follow an engine change to the evaluation hardware in the upper panel. The lower panel shows how completed trajectories change the next tuning run.

The outer loop has an auditor read trajectories and revise role selection, each specialist’s steps and hardware-specific memory. The rollback ledger reveals what the auditor learned. Version 3 removed the review stage and lost information about why trials failed. From the same starting point it reached 1.14× at a cost of 162.2 million tokens. The system reverted to version 1, which reached 1.51× with 28.6 million. Another rejected branch enforced a rigid proposal format that obstructed useful mixture-of-experts optimizations. The retained version 7 reached 2.49× in 20 rounds and 4.04× when extended to 100 rounds. The latter figure includes additional search time. Individual experience entries record hardware and prerequisites because a kernel’s benefit can reverse on a device with a different compute-to-bandwidth ratio.

## Keeping the work constant as throughput rises

The controller protects timers, traffic, reference outputs, model weights and decoding-length contracts. An agent can edit the engine but cannot shorten the task to improve its score. CPU checks and compilation for the next proposal overlap with evaluation of the current one. Short verification jobs get priority, while older jobs gain priority over time so expensive topology trials still get a turn.

The team records deterministic greedy outputs on the original engine and calibrates hardware noise by comparing single-request and batched execution. Candidates face a fresh check after prefix caches are flushed. Host-side scheduling changes must match reference tokens and bytes exactly. With a low-precision kernel or reordered collective reduction, a near tie can change one token and thereby the entire following sequence. In that case the system evaluates probability shifts at fixed reference positions, including tail deviations, so both engines see the same prefix. In the high-concurrency batch tests the final 910C configuration passed its calibrated tolerance with a mean shift of 0.0149. The final 950DT configuration matched byte for byte. The two outcomes provide different levels of assurance.

## Where the validation time goes

Batch limits and admission thresholds can refresh in about one second. Kernel or graph changes rebind the affected code across ranks and selectively recapture graphs in about ten seconds. A topology change requires a process reboot, but the new workers can reconnect to resident weights and reuse compiled artifacts in about thirty seconds. These are update costs. Including traffic evaluation, the report measures a complete trial at 23.9 seconds against 188.3 seconds with cold restarts. Under a wall-clock budget, less waiting buys measurements of proposals whose value would otherwise remain speculative.

## The denominators behind 4.73× and 19.2×

Controlled online-serving experiments used a frozen DeepSeek solver and matched the time budget across methods within each scenario, up to five hours. With Qwen-27B on eight H800s and SGLang 0.5.22, throughput rose from 1,069.6 to 5,059.3 tokens/s, or 4.73× the out-of-box starting point. Sequential optimization also reached 3.85× its own baseline. On vLLM 0.34.0 the full system went from 991.1 to 1,294.7 tokens/s, or 1.31×. On 16 Ascend 910Cs, DS-V4.1 reached 2.69× in controlled online serving and 4.46× in a separate high-concurrency batch experiment. The room for improvement depends on engine version, traffic and starting configuration.

A longer Qwen-VL run on 16 Ascend 950DTs processed multimodal requests averaging roughly 40K input tokens at native vision resolution. Across 160 rounds, 23 milestones passed verification. They included assigning 12 devices to prefill and four to decode, then reducing multimodal interprocess copying to enable two-request prefill batches. The final 9.60 QPS was 19.2× the minimally functioning configuration at 0.50 QPS and 3× the expert configuration at 3.20 QPS. Changing topology first altered the tensor shapes and spare memory available to subsequent kernels. That dependency explains both the value of a long search and the difficulty of transferring its largest multiplier to an already tuned service.

RedRSI Team, RAI Studio, December 11, 2026. [REDRSI-SERVE: A Trustworthy, High-Efficiency, and Self-Evolving Multi-Agent RSI System for Production LLM Serving](https://github.com/redai-studio/RedRSI-Serve/blob/main/docs/RedRSI-Serve_Technical_Report.pdf)
