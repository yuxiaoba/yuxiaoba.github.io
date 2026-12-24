---
id: kernelbench-mega-audits
title: 2026-12-24 | How KernelBench qualifies a 64× decode result
date: '2026-12-24'
lang: en
published: true
layout: article
maintenance: daily-research
translation_source: assistant
tags:
- coding-agents
- inference-serving
summary: KernelBench Mega asks agents to optimize W4A16 Kimi linear decode on one
  RTX PRO 6000. Opus 5.6's published 64.22× is relative to the task's PyTorch baseline.
  The audit explains which runs qualify and why an apparently faster reading was discarded.
source_type: tech
long_read: true
source_url: https://kernelbench.com/mega
permalink: /tech/en/kernelbench-mega-audits/
published_at: '2026-12-24T08:56:42.147583+08:00'
updated_at: '2026-12-24T08:56:42.147583+08:00'
---
KernelBench Mega asks agents to optimize W4A16 Kimi linear decode on one RTX PRO 6000. Opus 5.6's published 64.22× is relative to the task's PyTorch baseline. The audit explains which runs qualify and why an apparently faster reading was discarded.

## Qualifying a timing result

The board requires sequential regrading on an idle GPU and a per-run review of kernel source and trace. Flagged runs remain visible on model pages but do not count toward rankings. The evaluator describes a 108× reading discarded after GPU contention slowed the baseline. Recording candidate time without the condition of its comparator would conceal that distinction.

## A wrong prediction must leave the answer intact

According to the evaluator, the candidate sought to keep non-expert weights in L2 and tested alternative placements of 2 MiB pages at startup to reduce cache-set conflicts. It also streamed predicted expert weights in advance. Prediction should change when data arrives, while the routing decision remains authoritative. Replacing predictor weights with noise left outputs bit-identical over 2,400 runs in the reported check. This tests the prediction path for those inputs and does not prove correctness over every workload shape.

## Reading across boards

Mega reports whole-decode speedup against its baseline. Raw CUDA tasks restrict higher-level DSLs and use hardware-roofline fractions or geometric mean milliseconds, depending on the task. Sonnet 5.6 passed all three raw CUDA tasks without improving on its 5.5 predecessor there. Model pages also disclose unlimited agent budgets. A best cell establishes an implementation found on the specified hardware. It cannot estimate the success rate under a fixed time or dollar budget.

Elliot Arledge · 2026-12-23 (result announcement) · <a href="https://kernelbench.com/mega">KernelBench Leaderboard — Audited GPU Kernel &amp; CUDA Benchmark</a>
