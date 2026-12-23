---
id: specbench-agent-traffic
title: 2026年12月23日｜SpecBench 实测草稿模型何时挤掉前缀缓存
date: '2026-12-23'
lang: zh
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- inference-serving
summary: 一次短提示能显示草稿与验证合并后省下多少次目标模型调用，却看不到返回用户带着长历史再次请求时要付什么成本。
permalink: /tech/zh/specbench-agent-traffic/
translation_source: assistant-authored bilingual editorial notes
long_read: true
source_url: https://github.com/Infinity-AI-Institute/specbench
published_at: '2026-12-23T12:21:41.366414+08:00'
updated_at: '2026-12-23T12:21:41.366414+08:00'
---
Infinity · 2026-12-22（项目公告）  
[SpecBench](https://github.com/Infinity-AI-Institute/specbench)

## 把同一段会话交给不同解码器

一次短提示能显示草稿与验证合并后省下多少次目标模型调用，却看不到返回用户带着长历史再次请求时要付什么成本。SpecBench 回放约 2K–32K token 的多轮编码会话，打开前缀缓存，在同一块 B300 上运行 Qwen4-35B-A3B-FP8。对照组包括关闭推测解码、使用自带 MTP 头，以及三种外部 DFlash2 草稿模型。各方案收到相同的历史；历史来自另一个模型的实录，轮次之间也没有模拟人的思考时间。这使负载容易比较，同时限定了它与自然交互的相似程度。

## 吞吐反转前，先看缓存命中

只有一个用户时，原生 MTP 以三个草稿 token 达到每秒 532 个输出 token，关闭推测为 350。到 128 用户，MTP 仍比基线快 13%；到 256 用户则只剩基线的 64%。DFlash2 每步接受的 token 更多，却给会话留下更少缓存。在 128 用户时，不推测和 MTP 的提示缓存命中率都是 71%，三种 DFlash2 已降到 44%–46%；256 用户时分别为 61%、23% 和约 10%。服务端重新处理被逐出的历史，消耗掉之前在解码上赢来的时间。高并发时首 token 等待的中位数也从基线 0.2 秒升至 MTP 的 9.7 秒和 DFlash2 的 15–16 秒。

<a class="note-image-link" href="/assets/images/tech/specbench-agent-traffic/infinity-ai-specbench-2026-12.png" target="_blank" rel="noopener" aria-label="查看原图 ↗"><img src="/assets/images/tech/specbench-agent-traffic/infinity-ai-specbench-2026-12.png" alt="随并发增加，各草稿方案相对关闭推测解码的吞吐优势逐渐消失。" loading="lazy"><span class="note-image-action">查看原图 ↗</span></a>

*随并发增加，各草稿方案相对关闭推测解码的吞吐优势逐渐消失。*

## 基准能分辨多小的差异？

每个点取两次服务器启动的平均值，项目将 4% 以内视为并列；三种 DFlash2 之间的差异全在这个范围。MTP 的草稿长度为三，DFlash2 为七，都没有逐负载调优。固定每秒八个请求时各方法均可跟上，首 token 中位延迟却是关闭推测的 48 毫秒更低。正确性另有约束：同一版 vLLM 即使不启用草稿也未必重现逐 token 贪心输出。项目因此另做逐 token 似然检查，没有发现额外异常低概率 token。这支持验证路径的合理性，仍不足以证明精确分布等价。
