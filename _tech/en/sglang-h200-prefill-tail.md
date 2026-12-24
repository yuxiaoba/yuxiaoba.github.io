---
id: sglang-h200-prefill-tail
title: 2026-12-24 | What SGLang still waits for after a long prefix hits
date: '2026-12-24'
lang: en
published: true
layout: article
maintenance: daily-research
translation_source: assistant
tags:
- inference-serving
summary: Ant International pairs a four-GPU prefill instance with a four-GPU decode
  instance on eight H200s. At a target prefix hit rate of 93%, preparing the remaining
  rows, rereading keys during verification and waiting for cache metadata all become
  measurable parts of the request.
source_type: tech
long_read: true
source_url: https://www.lmsys.org/blog/2026-12-23-deepseek-v41-flash-h200-1p1d
permalink: /tech/en/sglang-h200-prefill-tail/
published_at: '2026-12-24T08:56:42.147583+08:00'
updated_at: '2026-12-24T08:56:42.147583+08:00'
---
Ant International pairs a four-GPU prefill instance with a four-GPU decode instance on eight H200s. At a target prefix hit rate of 93%, preparing the remaining rows, rereading keys during verification and waiting for cache metadata all become measurable parts of the request.

## Capturing the prefill tail

After a long prefix hits, the remaining row count still varies. At startup the prefill worker captures CUDA graphs for supported tail sizes. It selects a bucket at request time and refreshes valid rows and global positions. Request-dependent attention and KV metadata updates run at eager breaks, with eager execution available for unmatched shapes. On the decode side, several DSpark verification queries read the same history. Eligible rows reuse a key tile unpacked once while retaining independent causal limits and selections.

<a class="note-image-link" href="/assets/images/tech/sglang-h200-prefill-tail/figure.png" target="_blank" rel="noopener" aria-label="View full image ↗"><img src="/assets/images/tech/sglang-h200-prefill-tail/figure.png" alt="A matching tail bucket refreshes valid rows for graph replay. Other shapes use eager execution." loading="lazy"><span class="note-image-action">View full image ↗</span></a>

*A matching tail bucket refreshes valid rows for graph replay. Other shapes use eager execution.*

The tail experiment also exposes an attribution problem. Eight workloads ran on each of three fresh deployments for 10,752 timed requests. Relative to baseline, the configuration also pinned the random seed and KV capacities and enabled request timing. Repeated gains across workloads therefore cannot all be attributed to graph capture. In the decode indexer, sharing a key tile saves repeated reads while each query retains its own visible history. Sharing the selections as well would change the attention computation.

## Overlapping the handshake with computation

Prefill can begin before decode supplies destination addresses and its cached-prefix length. If computation wins the race, only the send waits. Decode can restore reusable blocks missing locally from Mooncake while prefill sends the remaining suffix. In a separate two-host AgentX replay at concurrency 96 this overlap reduces median TTFT by 9.36% and mean TTFT by 4.80% against the already optimized engine.

## Matching cache work across runs

The appendix documents a measurement failure. In earlier runs targeting 50% and 70% hits, flushing the router did not clear worker caches, so warm-up blocks survived. The authors keep those comparisons separate from the 93% rerun. At each concurrency for the latter, they check the input-length sequence and newly computed token count across three runs apiece for six configurations. A cache dashboard alone could hide the difference between faster computation and simply doing less work.

Sections 3–5 rotate configuration order between rounds. A decode transfer failure prompted a full redeployment and replacement runs. Those details also leave room for intermediate regressions: a combined end-to-end improvement does not imply that every intermediate stage improved TTFT at every load.

## Reading the combined result

The single-host experiment holds the eight-GPU layout and 93% target hit rate fixed. Across four concurrency levels, tail graphs, FP8 index scoring and fused Hopper kernels together cut mean end-to-end latency by 21.05–24.12%. At concurrency 32 it falls from 3,882.58 to 2,976.02 ms. GSM8K accuracy moves from 1,277/1,319 to 96.89% in one evaluation per configuration. This supports comparable performance on that test, with limited power to establish numerical equivalence. The two-host transfer comparison has a different baseline and its percentage cannot be added to the single-host result.

Bofeng Jiang, Bingjia Wang, Siyuan Chen, Jincong Chen, Xiangxiang Gao, Yongxu Ai, Kaixin Shen, Jingtong Wu, Chunmao Zhu, Jiangming Yang · 2026-12-23 · <a href="https://www.lmsys.org/blog/2026-12-23-deepseek-v41-flash-h200-1p1d">Optimizing DeepSeek‑V4.1‑Flash on H200 with SGLang PD Disaggregation — Part II</a>
