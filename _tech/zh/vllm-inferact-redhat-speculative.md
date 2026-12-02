---
id: vllm-inferact-redhat-speculative
title: 2026年12月2日｜为草稿模型单独分配 KV，投机解码才有架构选择
date: '2026-12-02'
lang: zh
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- inference-serving
summary: 一个擅长预测后续 token 的小模型，如果被迫复制目标模型的注意力结构，可能在长上下文里把省下的计算又花在缓存上。Inferact 与 Red
  Hat AI 描述了 Kimi K3.1 Pro 和 Muse Spark Open 两种草稿，以及 vLLM 为运行它们所做的缓存改动。
translation_source: assistant
permalink: /tech/zh/vllm-inferact-redhat-speculative/
long_read: true
source_url: https://vllm.ai/blog/2026-12-01-inferact-redhat-speculative-decoding
published_at: '2026-12-02T08:46:35.365429+08:00'
updated_at: '2026-12-02T08:46:35.365429+08:00'
---
一个擅长预测后续 token 的小模型，如果被迫复制目标模型的注意力结构，可能在长上下文里把省下的计算又花在缓存上。Inferact 与 Red Hat AI 描述了 Kimi K3.1 Pro 和 Muse Spark Open 两种草稿，以及 vLLM 为运行它们所做的缓存改动。

Helen Zhao and Zixi Qi · 2026-12-01 · [Inferact and Red Hat AI bring speculative decoding to Kimi K3.1 Pro and Muse Spark Open](https://vllm.ai/blog/2026-12-01-inferact-redhat-speculative-decoding)

## 七个提议可以推进几步

Kimi 的 DSpark 用五层稠密解码器并行提议七枚 token，Markov 头刻画候选之间的依赖，置信头估计接受可能性。每层只看最近 2,048 个位置。Muse 的 DFlash2 从目标模型五层取得隐藏状态，以局部动态卷积及候选选择器辅助起草。Kimi 在 GSM8K 的平均接受长度为 5.566，在 SPEED-Bench 编码任务为 4.16。这个指标包括验证器自身贡献的 token，分母是一次验证，不能直接读作比逐 token 解码快几倍。

## 把缓存分组的边界移到块表

Kimi 目标模型混合 69 层 KDA 与 24 层 MLA。旧规划器把草稿与目标一起规划，受同组层数和页宽约束，两者组合被分成 20 组。新规划器允许每个共享块表的组选择自己的分配策略、块大小和头布局。目标保留原有四组，滑窗 GQA 草稿单列第五组；超过窗口的历史不再占草稿显存。与使用 MLA 的预览草稿相比，同一预填充/解码分离部署能容纳的 KV token 分别增加 15% 和 19%。NIXL 连接器还要一并传送草稿组，才能让解码节点接续预填充产生的状态。

<a class="note-image-link" href="/assets/images/tech/vllm-inferact-redhat-speculative/vllm-inferact-redhat-speculative.png" target="_blank" rel="noopener" aria-label="新布局保留四个目标组，让草稿窗口在第五组独立管理。"><img src="/assets/images/tech/vllm-inferact-redhat-speculative/vllm-inferact-redhat-speculative.png" alt="新布局保留四个目标组，让草稿窗口在第五组独立管理。" loading="lazy"><span class="note-image-action">查看原图 ↗</span></a>

*新布局保留四个目标组，让草稿窗口在第五组独立管理。*

## 用负载曲线核对接受长度

Kimi 使用 vLLM 和 Dynamo，在 24 张 B300 分担预填充与解码、并发 64 时，报告总输出 3,064 token/s，交互速率 147 token/s。Muse 则在四张 B200 上，与相同的非投机基线比较，按十类数据、五档并发分别测量。其最大吞吐比为 3.53 倍，出现在关闭自适应验证的 SPEED-Bench RAG 单次测试。读这组结果应分别对齐模型、请求类型、卡数和并发；近百万输入上较高的草稿接受长度，只回答长上下文下预测还能否跟上目标模型。

## 同一个草稿在长输入与高并发下的两种表现

在 Muse 的 MRCR 八针任务里，输入从约 13.2 万到 104.4 万 token，合并统计的接受长度为 5.45，接近百万输入的组为 5.47。该实验用 NVFP4 验证器、七个提议、概率起草和块拒绝采样；这里比较的是草稿跟随目标分布的能力。另一个部署点使用 72 张 B300、并发 660，让 Kimi 达到每秒 19,371 个输出 token。将后一个总量除以前一个接受长度没有明确工程含义：模型、卡数、交互负载和验证策略均参与决定服务点。
