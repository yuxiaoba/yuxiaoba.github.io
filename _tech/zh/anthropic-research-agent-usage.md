---
id: anthropic-research-agent-usage
title: 2026年12月23日｜从智能体用量到研究产出，中间隔着哪些测量？
date: '2026-12-23'
lang: zh
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- agent-reliability
summary: 研究员调用不同模型，有些模型没有公开价格，还有团队共用的智能体。
permalink: /tech/zh/anthropic-research-agent-usage/
translation_source: assistant-authored bilingual editorial notes
long_read: true
source_url: https://www.anthropic.com/research/ai-changing-ai-research
published_at: '2026-12-23T12:21:41.366414+08:00'
updated_at: '2026-12-23T12:21:41.366414+08:00'
---
Anthropic · 首发 2026-12-21 · 更新 2026-12-22  
[How AI is changing AI research](https://www.anthropic.com/research/ai-changing-ai-research)

## 先把用量换成同一把尺

研究员调用不同模型，有些模型没有公开价格，还有团队共用的智能体。Anthropic 按 API 目录价折算个人调用和分摊的团队用量，用前 28 天均值平滑逐日波动。按这一口径，研究员中位用量折价从 1 月起约增至百倍。更换未公开模型的估价假设，增幅范围是约 60–350 倍。这个区间揭示了“花费”指标对估价的敏感性；它不能直接当作公司的实际算力账单，更不能直接当成研究效率倍数。

## 如何把忙碌和交付区分开？

代码合入和训练运行有系统记录，其他研究活动未必留下统一交付物。团队从内部沟通痕迹识别工作单位，要求任务已完成并得到使用，而且有人发起、参与或批准。在 1 月和比较月份都有完成记录的工作流中，1 月到 10 月的人均产出增长中位数约为九倍，中间一半约为三到二十五倍。一些活动变得更容易被记录，每条工作流又只有少数样本。这个口径比单数代码行更能覆盖分析和运维，也更容易受到可见度变化影响。

<a class="note-image-link" href="/assets/images/tech/anthropic-research-agent-usage/anthropic-2026-12-21-ai-changing-ai-research.png" target="_blank" rel="noopener" aria-label="查看原图 ↗"><img src="/assets/images/tech/anthropic-research-agent-usage/anthropic-2026-12-21-ai-changing-ai-research.png" alt="按公开价折算的 28 天平均用量展示中位与高用量研究员的不同轨迹。" loading="lazy"><span class="note-image-action">查看原图 ↗</span></a>

*按公开价折算的 28 天平均用量展示中位与高用量研究员的不同轨迹。*

## 能执行与有权发布是两回事

作者抽查每个工作流约五个工作单位，至少四个不需人工提供某项条件，才把该条件记为常规可自主获得。到 10 月，96% 工作流中智能体通常有处理任务的职责，只有 19% 通常拥有发布决定权，29% 通常拥有所需上下文。这些按人员时间加权的比例说明，模型调用更频繁完全可以与人工把关共存。对安全研究等目标不易定义的工作，报告还观察到较低的自动化水平；现有测量没有把活动增长转换成科学发现质量或能力进步速度的估计。
