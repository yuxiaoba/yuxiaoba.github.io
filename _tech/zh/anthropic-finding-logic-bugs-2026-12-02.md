---
id: anthropic-finding-logic-bugs-2026-12-02
title: 2026年12月3日｜逻辑缺陷评测中，怎样判断模型真的发现了错误
date: '2026-12-03'
lang: zh
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- coding-agents
- systems-reliability
summary: 程序没有崩溃，也可能算错了结果。测试若只把异常退出当作失败，就很难评价代码审查是否识别出了违反业务或算法约束的行为。Anthropic 的历史缺陷实验有两个值得分开的问题：怎样确认报告命中已知错误，以及怎样判断模型是否可能记住了答案。
translation_source: assistant-authored paired Chinese/English reading notes
permalink: /tech/zh/anthropic-finding-logic-bugs-2026-12-02/
long_read: true
source_url: https://www.anthropic.com/research/finding-logic-bugs
published_at: '2026-12-03T08:49:35.559369+08:00'
updated_at: '2026-12-03T08:49:35.559369+08:00'
---
程序没有崩溃，也可能算错了结果。测试若只把异常退出当作失败，就很难评价代码审查是否识别出了违反业务或算法约束的行为。Anthropic 的历史缺陷实验有两个值得分开的问题：怎样确认报告命中已知错误，以及怎样判断模型是否可能记住了答案。

## 用已修复的行为差异建立评分参照

作者从 2016–2026 年公开的修复记录选出 21 个逻辑缺陷，SQLite 占 9 个、zstd 占 3 个、brotli 占 1 个、image-png 占 8 个。评测给模型修复前的源码，隐藏补丁，由评估方核对候选发现与已知错误。知情条件会给出相关不变量的信息，盲测则不提供这个提示。这两列分数实际衡量不同能力：规则已经给定时验证它，或从代码和任务语义中识别该检查哪条规则。

<a class="note-image-link" href="/assets/images/tech/anthropic-finding-logic-bugs-2026-12-02/overview.png" target="_blank" rel="noopener" aria-label="同一模型在四种方法下的历史缺陷命中数，浅色为提供不变量线索，深色为盲测。"><img src="/assets/images/tech/anthropic-finding-logic-bugs-2026-12-02/overview.png" alt="同一模型在四种方法下的历史缺陷命中数，浅色为提供不变量线索，深色为盲测。" loading="lazy"><span class="note-image-action">查看原图 ↗</span></a>

*同一模型在四种方法下的历史缺陷命中数，浅色为提供不变量线索，深色为盲测。*

## 工具的名字不能决定发现归属

对同一 Mythos 5，盲测时 Agent 代码审查命中 11 项，非形式化正确性论证命中 8 项，另外两种工具辅助方案均为零。提供不变量提示后，若只看最终报告，有一组符号执行实验记到 13 项。作者回查过程，发现模型在阅读代码阶段就已识别对应问题；其中仅两项得到符号执行确认。评估可靠性工具时，至少要区分检查手段独立发现、事后确认，以及包装在该手段下运行的模型已经完成的判断。

## 用记忆对照解释代际差距

研究者另在不提供源码的对话里询问相同缺陷。较新的模型能回忆起 2016–2024 年十项旧问题中的八至十项，对其后十一项则最多回忆一项。在所有模型都未表现出记忆的九项上，较早一组找回零到一项，Opus 5 及之后的模型为二到五项。差距仍然存在，但样本很小，而且回忆探针只能观测模型能否说出已知信息。对于四个项目中这些历史案例，按提示条件、记忆对照和工具实际贡献分开报告，比单个「发现数」更容易解释。

Marius Fleischer, Alex Matrosov, Nicholas Carlini, Milad Nasr · 2026-12-02 · [Finding logic bugs without general-purpose bug oracles](https://www.anthropic.com/research/finding-logic-bugs)
