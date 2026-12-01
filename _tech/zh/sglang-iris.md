---
id: sglang-iris
title: 2026年12月1日｜SGLang 如何在复用前缀时保住监测分数
date: '2026-12-01'
lang: zh
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- observability
- inference-serving
summary: 实时监测推理服务有两个不同的要求：分类器能否认出有害片段，以及在缓存命中、跳过计算时，服务端能否继续为每个请求提供分数。SGLang 与 Reflection
  的工程报告解释了后者为什么需要独立的状态管理。
translation_source: assistant
permalink: /tech/zh/sglang-iris/
long_read: true
source_url: https://www.lmsys.org/blog/2026-11-30-project-iris
published_at: '2026-12-01T08:45:49.665116+08:00'
updated_at: '2026-12-01T08:45:49.665116+08:00'
---
实时监测推理服务有两个不同的要求：分类器能否认出有害片段，以及在缓存命中、跳过计算时，服务端能否继续为每个请求提供分数。SGLang 与 Reflection 的工程报告解释了后者为什么需要独立的状态管理。

## 哪些监测可以留在服务卡上

无状态线性或 MLP 探针可以在服务 GPU 上直接对当前激活评分。有状态的 Iris Cyber Probe 还要沿 token 序列更新循环状态。SGLang 把逐 token 特征传给单独的评分进程，可以让它使用专属 GPU，也可以与引擎共用卡。这避免把所有探针历史都塞进服务端 KV 池，却增加了评分与生成不同步的可能：即使最后一个 token 已经生成，等待分数的客户端仍可能晚一些才收到结果。

另一项能力 Iris Content Guard 面向完整对话。原有 /v1/classify 假设每个输入只有一个标签分布，新模型需要逐 token 的多标签输出才能区分请求与回答、给出 14 类内容的分数。工程改动同时涉及返回结果的语义与预填充执行路径。对话分类适合复查，与逐 token 读取生成模型激活的实时探针承担不同工作。

<a class="note-image-link" href="/assets/images/tech/sglang-iris/overview.png" target="_blank" rel="noopener" aria-label="查看原图 ↗ 无状态监测就地计分，有状态路径将特征送往单独维护历史的评分进程。"><img src="/assets/images/tech/sglang-iris/overview.png" alt="无状态监测就地计分，有状态路径将特征送往单独维护历史的评分进程。" loading="lazy"><span class="note-image-action">查看原图 ↗</span></a>

*无状态监测就地计分，有状态路径将特征送往单独维护历史的评分进程。*

## 一次前缀命中也可能对应一次监测缺口

引擎的前缀树与评分器的主机内存各有逐出策略。如果评分器先丢掉某个前缀的循环状态，引擎却仍能命中相应 KV，后续请求就会跳过那段前缀的计算。评分器拿不到旧状态，也等不到对应激活再次经过。作者在有限预算里保护页边界和重复使用前缀的状态快照，减小两侧逐出顺序不同带来的缺口。

在四张 B300、并发 64、评分历史预算 8 GiB 的 AgentX 覆盖测试中，普通 LRU 出现 12,422 个缺失前缀分数的请求，另有 5 个因待处理队列溢出而缺分。采用受保护历史的那组为全部 30,635 个请求计分。该组客户端在后处理时内存不足，作者从带校验的原始日志统计覆盖。因此这组数据回答漏了多少分数，不能拿来比较吞吐。

## 第五张卡买到什么

另一组性能测试使用 Beam 1.0 NVFP4、TP4、DFLASH 2，输入 8,192 token、输出 1,024 token，并发 128。在一张服务卡上共置评分器，吞吐下降 4.81%；改用第五张专属 B300，下降 0.71%。后一配置若缓冲输出直到评分返回，P99 的额外完成等待仍有 0.349 秒。选择部署方式时，吞吐、额外硬件与分数到达时间是三个不同指标。有状态路径目前要求可使用完整注意力 KV 的 MHA/GQA 模型，MLA 的压缩潜变量缓存仍在其支持边界之外。

SGLang Team and Reflection · 2026-11-30 · [Safety monitoring in SGLang: Reflection's AI safety tools add activation monitors and per‑token content classification](https://www.lmsys.org/blog/2026-11-30-project-iris)
