---
id: etched-inference
title: 2026年12月20日｜在 Etched 芯片上，内核优化该看哪条基线
date: '2026-12-20'
lang: zh
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- coding-agents
- inference-serving
summary: OpenAI 分别测量了新内核距估计上限的差距、已有预填充实现的增益，以及三个并发点的解码加速。
translation_source: assistant-authored Chinese and English
permalink: /tech/zh/etched-inference/
long_read: true
source_url: https://openai.com/index/faster-inference-with-etched/
published_at: '2026-12-20T08:39:29.798896+08:00'
updated_at: '2026-12-20T08:39:29.798896+08:00'
---
## 从一份芯片文档到可测的内核

一种新芯片刚获支持时，编程接口能说明如何表达运算，却不能直接告诉开发者，特定模型在这个算子上能跑多快。OpenAI 称 Etched 的架构及编程环境没有进入所用模型的训练数据。团队提供架构与编程模型文档，让模型为 Kimi-K3 的 Gated MLA 编写内核，再根据实际测量优化。这个实验同时有性能与数值两道验收条件，跳过一部分计算得到的速度本身没有意义。

28 小时后，该内核达到估计 roofline 的 97%，输出余弦相似度高于 0.999。这个分母是根据工作负载和芯片算力、内存带宽估计的性能上限。它衡量特定实现还剩多少理论空间，不能换算成整台推理服务器的利用率。余弦相似度约束输出向量的方向，仍允许数值存在差异。

## 已有人工优化后，长提示还能省多少

第二项实验换了起点。工程师和智能体已经优化过 Kimi-K3-2.8T 的实现，模型在这个基线上再工作 30 小时，单芯片 prefill 吞吐提高约 14.2%，余弦相似度仍高于 0.999。长提示要先经过 prefill 才能开始生成；这个指标直接衡量每块芯片处理输入的能力。它的基线和计时都与从零开发 Gated MLA 的实验不同，两项百分比不能相乘。

## 同一个解码改动要在多个并发点看

在 DeepSeek-V3.1 671B 的 decode 测试中，并发数为 1、16、256 时报告的增益依次为 27%、49%、116%，各点 KL 散度均不超过 0.015。另一个更窄的测试针对 Kimi KDA 解码内核，在并发 8 时比工程师基线快 21.25%。因此，选读这些结果时应先匹配模型、阶段、并发度与质量指标。报告没有给出生产请求的长度分布、排队时间或逐轮内核改动，最高并发点的增益尚不能预测某个服务的尾延迟。

<a class="note-image-link" href="/assets/images/tech/etched-inference/method.png" target="_blank" rel="noopener" aria-label="DeepSeek-V3.1 在三个并发点的解码速度增益 · 查看原图 ↗"><img src="/assets/images/tech/etched-inference/method.png" alt="DeepSeek-V3.1 在三个并发点的解码速度增益" loading="lazy"><span class="note-image-action">查看原图 ↗</span></a>

*并发从 1 增至 256 时，相对基线的解码增益由 27% 增至 116%。*

OpenAI · 2026-12-18 · [From better models to faster inference with Etched](https://openai.com/index/faster-inference-with-etched/)
