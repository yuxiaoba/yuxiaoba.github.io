---
id: population-serving
title: 2026年12月23日｜从推理流量学习时，每个模型看到的题都不同
date: '2026-12-23'
lang: zh
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- inference-serving
- self-improvement
summary: 常规演化策略能把同一道题交给多组权重，观察哪种扰动获得更高奖励。
permalink: /tech/zh/population-serving/
translation_source: assistant-authored bilingual editorial notes
long_read: true
source_url: https://bair.berkeley.edu/blog/2026/12/21/population-serving/
published_at: '2026-12-23T12:21:41.366414+08:00'
updated_at: '2026-12-23T12:21:41.366414+08:00'
---
Akshat Gupta, Marquita Ellis, Gopala Anumanchipalli, Leshem Choshen · 原稿 2026-11-11 · BAIR 转载 2026-12-21  
[Learning Continually from Inference Compute](https://bair.berkeley.edu/blog/2026/12/21/population-serving/)

## 让服务请求为参数更新投票

常规演化策略能把同一道题交给多组权重，观察哪种扰动获得更高奖励。在线服务没有这个便利：每个用户通常只应收到一个答案，流量也一直变化。Population serving 从共同的模型参数采样一组高斯扰动，每个变体处理自己分到的请求。一个窗口结束后，用各变体的得分对扰动方向加权，更新共同模型，再重新采样。所需信号是请求结果的评分，省去了为同一请求重复生成一组答案，但评分成本和同时管理多个权重版本仍然存在。

## 分开测流量差异与评价偏差

为区分“收到的题不同”和“裁判给错分”，作者先选 Countdown、数独等能确定判分的任务，再单独改变评价器。不同变体看到不同样本时仍能学习，但偏置评分会通过共享权重扩散。在仅对一部分输入系统性判错的实验里，受影响区间得分下降 0.058，其他区间也下降 0.065。另一组把 80% 随机翻转的评价器中途修好，随后 150 轮内得分从 0.14 回升到 0.58，而一直用干净评价器的对照达到 0.65。修好反馈链能恢复部分损失，先前的错误并不会自动消失。

<a class="note-image-link" href="/assets/images/tech/population-serving/bair-2026-12-21-population-serving.png" target="_blank" rel="noopener" aria-label="查看原图 ↗"><img src="/assets/images/tech/population-serving/bair-2026-12-21-population-serving.png" alt="不同参数扰动服务不同请求，窗口结束后汇总奖励更新共同模型。" loading="lazy"><span class="note-image-action">查看原图 ↗</span></a>

*不同参数扰动服务不同请求，窗口结束后汇总奖励更新共同模型。*

## 任务曲线之外还有遗忘

在 27 项模型与通用基准分数组合中，26 项低于起点。作者保存初始权重，每轮更新后向初值拉回 0.5%，以约束漂移。在每个任务选一个模型做 300 轮配对实验后，数独模型在 GSM8K、MMLU 和 IFEval 上平均损失由 9.1 分降至 2.1 分，数独开发集上的小幅变化未达显著。结果支持在可评分流量上做持续更新的可行性；这些数据来自受控任务，真实产品还要面对反馈缺失、流量分配与用户群体差异。
