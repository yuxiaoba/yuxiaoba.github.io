---
date: '2026-12-22'
published: true
layout: article
maintenance: daily-research
translation_source: assistant
writing_source: assistant
id: anthropic-claude-opus-5-6-sonnet-5-6-2026-12
title: 2026年12月22日｜Claude 5.6 的选型要看每次任务的成本与实际路由
lang: zh
source_type: tech
long_read: true
source_url: https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6
tags:
- inference-serving
- agent-reliability
summary: Opus 5.6 与 Sonnet 5.6 延续各自上一代的 token 单价，但一次编码任务会花多少钱，还取决于推理 effort、工具调用和带入上下文的内容。Anthropic
  的发布页把成绩与每次任务成本画在一起，还说明部分请求何时会转交给其他模型。
permalink: /tech/zh/anthropic-claude-opus-5-6-sonnet-5-6-2026-12/
published_at: '2026-12-22T12:20:11.594768+08:00'
updated_at: '2026-12-22T12:20:11.594768+08:00'
---
Opus 5.6 与 Sonnet 5.6 延续各自上一代的 token 单价，但一次编码任务会花多少钱，还取决于推理 effort、工具调用和带入上下文的内容。Anthropic 的发布页把成绩与每次任务成本画在一起，还说明部分请求何时会转交给其他模型。

Anthropic · 2026-12-21 · [Introducing Claude Opus 5.6 and Claude Sonnet 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)

### 同单价可以产生不同的运行费用

每百万输入及输出 token，Opus 的价格分别是 4 和 20 美元，Sonnet 是 2 和 10 美元。默认设置下，Sonnet 5.6 在 Claude Code 中更频繁地把工具信息纳入上下文，厂商报告任务费用约增加 10%。以 FrontierCode 2.0 为例，中等 effort 时 Sonnet 从 15% 提高到 47%，每次运行从 0.37 美元升至 0.59 美元；降到低 effort 后，成绩为 42%，成本为 0.48 美元。同一基准上，Opus 在中等 effort 下从 31% 提升到 56%，每次运行成本反而更低。价格表里没有哪一行能单独预测这些变化。

<a class="note-image-link" href="/assets/images/tech/anthropic-claude-opus-5-6-sonnet-5-6-2026-12/official.webp" target="_blank" rel="noopener" aria-label="查看原图 ↗"><img src="/assets/images/tech/anthropic-claude-opus-5-6-sonnet-5-6-2026-12/official.webp" alt="厂商列出不同类别触发保护后可能接手的模型，实际执行者取决于请求。" loading="lazy"><span class="note-image-action">查看原图 ↗</span></a>

*厂商列出不同类别触发保护后可能接手的模型，实际执行者取决于请求。*

### 用相同任务口径理解 effort

发布页的汇总表在有报告时通常采用最高 effort，而成本曲线展示不同工作点。二者回答的部署问题不同：要知道提高 effort 是否划算，应比较同一任务、同一成功口径下相邻工作点。厂商的计算材料科学内部评测也出现了另一种形态：中等 effort 的 Opus 5.6 得分 46，上一代为 33，单项任务成本约为上一代的三分之二。内部任务分布与实际工程队列不同，这个点提供的是可能的成本曲线形状。

### 服务端回退也会改变执行者

对某些高风险类别，分类器触发后会把请求交给较早模型。比如 Opus 5.6 的一部分预训练研究请求会转给 Opus 5.5，聊天中会出现切换通知。厂商估算相关预训练分类器影响不到 0.1% 的会话，也承认误报可能影响正常工作。这一比例描述特定分类器覆盖的会话，无法直接代表某个团队的命中率。对长程 Agent 而言，标称模型、每步实际处理模型与 effort 是三项不同的运行条件；若只按入口模型归集成功率和费用，工具轨迹变化与服务端切换就会混到同一条曲线中。
