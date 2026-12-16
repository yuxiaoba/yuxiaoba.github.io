---
id: hyperloom-radeon
title: 2026-12-16 | How Hyperloom validates an unattended serving optimization
date: '2026-12-16'
lang: en
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- coding-agents
- inference-serving
summary: 'On Ryzen AI Max+ 395, serving throughput rose from 111.4 to 304.4 tokens/s.
  Better settings and better kernels could both explain it. AMD’s Hyperloom session
  included a useful control: retain the tuned framework and configuration, restore
  the original kernels, then measure the server again.'
translation_source: assistant-authored paired Chinese/English reading notes
long_read: true
source_url: https://rocm.blogs.amd.com/software-tools-optimization/hyperloom-radeon/README.html
permalink: /tech/en/hyperloom-radeon/
published_at: '2026-12-16T08:48:36.747319+08:00'
updated_at: '2026-12-16T08:48:36.747319+08:00'
---
On Ryzen AI Max+ 395, serving throughput rose from 111.4 to 304.4 tokens/s. Better settings and better kernels could both explain it. AMD’s Hyperloom session included a useful control: retain the tuned framework and configuration, restore the original kernels, then measure the server again.

## Measure headroom on the target server

A session benchmarks stock vLLM, tries a recipe from a nearby configuration, then profiles kernel time and distance from compute or bandwidth ceilings with TraceLens. Unknown device ceilings are measured locally. An orchestrator schedules experiments, the coordinator runs benchmarks, and a critic weighs retention decisions. Candidate changes range from batching, attention backends and precision choices to framework source patches. KernelForge rewrites hot GPU code. A local kernel win must survive whole-server throughput and quality checks.

<a class="note-image-link" href="/assets/images/tech/hyperloom-radeon/figure.png" target="_blank" rel="noopener" aria-label="Each cycle measures the server before retaining a change. Time and measured headroom govern another cycle."><img src="/assets/images/tech/hyperloom-radeon/figure.png" alt="Each cycle measures the server before retaining a change. Time and measured headroom govern another cycle." loading="lazy"><span class="note-image-action">View original ↗</span></a>

*Each cycle measures the server before retaining a change. Time and measured headroom govern another cycle.*

## Follow two successive bottlenecks

For Qwen3.5-35B-A3B-GPTQ-Int4, two-token MTP speculation and quantizing the draft LM head brought a stage measurement to 190.2 tokens/s. Rewriting int4 fused-MoE and GDN decode kernels took it to 275.4. With time and measured headroom remaining, a second cycle changed the draft, expert dispatch and a skinny W4A16 GEMM. Three interleaved A/B rounds then measured stock against all accumulated changes at 111.4 versus 304.4 tokens/s. The intermediate and confirmatory runs have separate baselines.

## Restore the old kernels to measure their contribution

The tuned framework with original kernels still achieved 195.7 tokens/s. In that ablation the rewrites delivered 304.6, a 55.6% increment. Both layers contributed to the final 2.73× result. Across 20-hour unattended sessions covering four devices and 12 workloads, throughput at 15 concurrent requests ranged from 1.12× to 2.73× stock, with a 1.63× median. Single-user speed is a different metric, with a minimum gain of 1.03×. The winning precision, backend and kernel choices varied with workload, so a transferred recipe still needs measurement on its destination.

Mehdi Saeedi, Chaojun Hou, Mark Wevers, Zhenyu Gu, Emad Barsoum · 2026-12-15 · [Hyperloom on AMD Radeon GPUs and Ryzen AI Max](https://rocm.blogs.amd.com/software-tools-optimization/hyperloom-radeon/README.html)
