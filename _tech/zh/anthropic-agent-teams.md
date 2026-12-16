---
id: anthropic-agent-teams
title: 2026年12月16日｜增加智能体，能多快达到同一任务得分
date: '2026-12-16'
lang: zh
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- multi-agent
- self-improvement
summary: 当一个团队能同时运行数万个智能体时，「用了多少智能体」与「更快完成了什么」需要分别测量。The Anthropic Institute 将内部平台的使用记录与可控制团队大小的实验并列，给出了两种不同层次的证据。
translation_source: assistant-authored paired Chinese/English reading notes
long_read: true
source_url: https://www.anthropic.com/institute/scaling-agents
permalink: /tech/zh/anthropic-agent-teams/
published_at: '2026-12-16T08:48:36.747319+08:00'
updated_at: '2026-12-16T08:48:36.747319+08:00'
---
当一个团队能同时运行数万个智能体时，「用了多少智能体」与「更快完成了什么」需要分别测量。The Anthropic Institute 将内部平台的使用记录与可控制团队大小的实验并列，给出了两种不同层次的证据。

## 在线记录揭示了工作组织方式的变化

截至 10 月，Anthropic 最常用内部平台上同时运行约 43,000 个智能体，公司约有 5,300 名员工。处在至少十个成员团队中的智能体占比由 3 月的 1% 增至 10 月的 72%。组织内部也用模型估计一项工作需要多少人工时间：花在估计至少需要人工一周的任务上的工作占比，同期从约 4% 增至约 70%。这种估计包含人的指导，也受到任务选择和估时准确度影响。并发实例数、团队参与率和人工时间估计不能直接换算成替代了多少名员工。

<a class="note-image-link" href="/assets/images/tech/anthropic-agent-teams/figure.png" target="_blank" rel="noopener" aria-label="同一模型在 14 项任务上的扩展指数从 0.38 到 0.91。"><img src="/assets/images/tech/anthropic-agent-teams/figure.png" alt="同一模型在 14 项任务上的扩展指数从 0.38 到 0.91。" loading="lazy"><span class="note-image-action">查看原图 ↗</span></a>

*同一模型在 14 项任务上的扩展指数从 0.38 到 0.91。*

## 固定得分，测到达它所需的时间

在受控实验中，作者改变团队大小，比较达到相同任务得分的墙钟时间。以训练步骤优化为例，20 个智能体约用 5 个智能体的一半时间到达同等水平。团队大小变为四倍、速度变为两倍，对应的扩展指数约为 0.5。若这些实例持续占用相同资源，达到目标的总智能体时间反而更高。两条曲线回答不同工程问题：截止时间逼近时值得多花多少算力，以及时间充裕时小团队能否追上。

## 初始化和协作限制外推

报告用 10、30 和 100 个智能体在 14 项内部测试中比较不同任务，并尝试从拟合中单列固定启动时间。可独立检查的代码区域容易分工，而后续修改依赖前一步结果时，新增成员需要等待或协调。即使在同一模型上，任务间的扩展因子也不同。报告另称 8 月由 Claude 主导的内部 AI 研发占 26%，2 月不到 1%；这是机构对自身工作的归类。受控实验支持用团队规模交换到达目标的时间，不能据此单独归因同期整个机构的研究进展。

The Anthropic Institute · 2026-12-15 · [Evidence from scaling agents at Anthropic](https://www.anthropic.com/institute/scaling-agents)
