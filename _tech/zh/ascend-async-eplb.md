---
id: ascend-async-eplb
title: 2026年12月19日｜异步 EPLB 怎样搬动专家而不阻塞当前推理步
date: '2026-12-19'
lang: zh
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- inference-serving
summary: Ascend 把布局规划、权重搬迁和映射提交分开，避免迁移阻塞推理。
permalink: /tech/zh/ascend-async-eplb/
translation_source: assistant
editorial_status: source-checked
long_read: true
source_url: https://blog.vllm.ai/blog/2026-12-18-vllm-ascend-eplb
published_at: '2026-12-19T08:51:02.463797+08:00'
updated_at: '2026-12-19T08:51:02.463797+08:00'
---
Ascend 把布局规划、权重搬迁和映射提交分开，避免迁移阻塞推理。

## 负载变化比权重搬迁更快

一个推理步要等最慢的专家并行分片，平均利用率相同也可能有明显拖尾。Ascend 团队把负载均衡分为三条路径：数据面继续按当前映射推理；控制面汇总历史路由、计算新布局；搬运面异步准备目标专家。只有权重就绪才在步边界提交映射，旧缓冲区在不再被读取后释放。这样的提交顺序保证推理读取到的映射与权重版本一致。

## 规划与搬迁各自控制成本

STAIR 把观测窗口分成按时间排列的小段，估计负载的均值、波动和共同变化，并限制一次迁移的幅度，以免跟随短暂峰值反复交换。搬运使用 HIXL 单边传输，直接保留设备执行所需的 FRACTAL_NZ 布局，省去经 CPU 暂存、转换再恢复的路径。图执行还要求地址和执行次序稳定；融合门控与映射操作，是为了避免均衡器节省的等待又被每步路由开销吃掉。

默认情况下，STAIR 将时间窗压成 64 段，用均值加波动余量给各 rank 计风险。这样，两个平均调用量适中的专家若总是同涨同跌，放在一起也会被判为高风险。候选布局还要通过第二道检查：若平均或 p95 的峰均负载比恶化，就不提交。相较只追求新布局在一个统计窗口内最均匀，这个条件把改变布局本身的风险算了进去。



<a class="note-image-link" href="/assets/images/tech/ascend-async-eplb/figure.png" target="_blank" rel="noopener" aria-label="查看原图 ↗"><img src="/assets/images/tech/ascend-async-eplb/figure.png" alt="规划和权重搬迁在后台推进，就绪后才提交新的推理映射。" loading="lazy"><span class="note-image-action">查看原图 ↗</span></a>

*规划和权重搬迁在后台推进，就绪后才提交新的推理映射。*

## 八卡测试测到什么

在 8×A5、CANN 9.3.0、DeepSeek-V4.1-Flash 的 MXFP 与五 token MTP 设置下，作者固定 64 并发、16K 输入和 1K 输出，使用 DP8/TP1/EP8 与完整 decode 图。相对关闭 EPLB，启用 STAIR、HIXL 和八个冗余专家的部署，总吞吐从 9,784.3 升至 10,514.6 token/s，增幅约 7.5%。这是整套配置的端到端差值，不能将它全部归给某个融合算子；冗余专家的设备支持与显存代价也影响配置能否迁移。

原文 · Fuwei Tian · 2026-12-18 · [Don't Let One NPU Stall Your MoE Cluster: Inside vLLM Ascend's Async EPLB](https://blog.vllm.ai/blog/2026-12-18-vllm-ascend-eplb)
