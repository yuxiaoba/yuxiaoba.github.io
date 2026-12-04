---
id: databricks-try-again-coding-agents
title: 2026年12月4日｜给编码智能体再次修改的机会，排名如何变化
date: '2026-12-04'
lang: zh
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- coding-agents
summary: 一次测试失败后，开发者往往能看出结果不对，却未必知道该改哪一行。
translation_source: assistant
permalink: /tech/zh/databricks-try-again-coding-agents/
long_read: true
source_url: https://www.databricks.com/blog/one-attempt-isnt-enough-letting-coding-agents-try-again-changes-leaderboard
published_at: '2026-12-04T08:52:44.287550+08:00'
updated_at: '2026-12-04T08:52:44.287550+08:00'
---
一次测试失败后，开发者往往能看出结果不对，却未必知道该改哪一行。Databricks 把这点信息单独引入编码评测。第一次作答衡量能否从空白起点解决问题，后面的尝试还考验智能体会不会放弃导致失败的假设。两种能力的排序并不总是一致。

## 保留工作区，限制反馈

按常规流程让智能体修改仓库，再交给评测器判断。失败后只告知通过了多少检查，请它再试；不揭示哪个检查失败、失败原因或参考补丁。智能体在同一工作区继续修改旧解，最多尝试五次，成功即停。每轮报告的是截至该轮至少成功一次的任务比例。前一轮的文件和反馈都保留下来，所以第五轮的累计解决率不能解释为五次独立采样的命中率。

这个设计有一个刻意保留的判断者：评测器知道何时应当要求重试。真实用户有时看不出缺陷，有时又能给出精确的反例。因此实验测的是能识别失败、但仅提供少量反馈的协作条件。省去模拟用户也避免了另一个模型偶然泄露答案或给不同受试者不同程度的提示。

<a class="note-image-link" href="/assets/images/tech/databricks-try-again-coding-agents/figure.webp" target="_blank" rel="noopener" aria-label="查看原图 ↗"><img src="/assets/images/tech/databricks-try-again-coding-agents/figure.webp" alt="右侧流程保留首次失败的工作区，由少量反馈触发下一次修改。" loading="lazy"><span class="note-image-action">查看原图 ↗</span></a>

*右侧流程保留首次失败的工作区，由少量反馈触发下一次修改。*

## 两套任务为何得出不同结论

公开部分从 SWE-bench-Live 选取 97 个任务，要求参考补丁独立运行三次都能通过，以减少重试恰好躲过不稳定测试的情形。内部 Databricks Bench V2 含 100 个源自真实使用的任务，各有工作环境和评分规则。Codex 与 Claude Code 使用高推理 effort。团队在部分较新模型上发现公开题污染迹象，因此公开集采用未检测到污染的版本，内部集采用较新版本。

在公开集，Sonnet 5 首次领先 GPT-6 Sol 近十个百分点，多次修改后却由 Sol 领先五个百分点。受测 GPT-6 配置到第五次累计解决的任务数比首次多约 55%–67%，这是相对增幅。内部集起点更高，Astra 起初领先 Sonnet 5.5 和 Sol 约 9–11 个百分点，第五次三者都达到 95%–97%。在接近满分的数据集上，额外机会容易压缩差距。

## 同一份反馈为何也会放大误判

一项格式检测任务里，智能体把五次机会都用来改进 CSV 识别，而失败检查始终针对无效输入。通过数提供了停止信号，却没有指出需要推翻哪个假设。保留工作区使前一次调查可以被复用，也让一条错误线索得以一路延续。选择模型时，首次解决率更贴近只允许一次响应的场合，累计曲线更贴近可以迭代的开发流程。曲线横轴是尝试次数，无法据此推断达到同一成功率的费用或等待时间。

Databricks AI Research · 2026-12-03 · [One attempt isn't enough: Letting coding agents try again changes the leaderboard](https://www.databricks.com/blog/one-attempt-isnt-enough-letting-coding-agents-try-again-changes-leaderboard)
