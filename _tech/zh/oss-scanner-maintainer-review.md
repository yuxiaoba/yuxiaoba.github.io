---
id: oss-scanner-maintainer-review
title: 2026年12月23日｜OSS Scanner 的报告、评级和补丁要分开验收
date: '2026-12-23'
lang: zh
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- agent-reliability
- systems-reliability
summary: 一份报告送达维护者、被认定为真实问题、附有修改建议、最终合入修复，是四个不同的事件。
permalink: /tech/zh/oss-scanner-maintainer-review/
translation_source: assistant-authored bilingual editorial notes
long_read: true
source_url: https://www.anthropic.com/research/oss-scanner-dec-2026
published_at: '2026-12-23T12:21:41.366414+08:00'
updated_at: '2026-12-23T12:21:41.366414+08:00'
---
Anthropic Frontier Red Team · 2026-12-22  
[OSS Scanner : Early results and updates](https://www.anthropic.com/research/oss-scanner-dec-2026)

## 收到报告以后发生了什么？

一份报告送达维护者、被认定为真实问题、附有修改建议、最终合入修复，是四个不同的事件。Anthropic 的两个月报告覆盖 594 个自愿加入的项目和 85,077 份报告，维护者已修复 21,337 项。71,199 份报告带有至少一个通过模型评审的候选修改，另有 12,213 份只附上被评审拒绝的尝试。这个区分保留了维护者需要的上下文，也避免把每一份自动生成的修改计作可用修复。有候选补丁的报告两周内获修的可能性较高，但本身更容易修的问题也更可能拿到候选补丁。

## 外部复核测到了哪一层准确性？

12 月抽查中，100 个高危或严重候选有 99 个符合协调披露标准，另一个已公开报告。中、低级别分别是 46/49 和 39/51。这个门槛包括真实安全影响和未重复披露；它也只抽取已报告候选，无法给出遗漏率。对 186 个已确认发现，扫描器与外部评审的严重度有 78% 完全一致。评审者可以看到原评级，维护者对影响范围也可能有不同判断，因此这一数字不足以证明自动定级可以取代项目人员的排序。

<a class="note-image-link" href="/assets/images/tech/oss-scanner-maintainer-review/anthropic-2026-12-22-oss-scanner.png" target="_blank" rel="noopener" aria-label="查看原图 ↗"><img src="/assets/images/tech/oss-scanner-maintainer-review/anthropic-2026-12-22-oss-scanner.png" alt="评级矩阵把完全一致、相差一级和更大分歧区分开。" loading="lazy"><span class="note-image-action">查看原图 ↗</span></a>

*评级矩阵把完全一致、相差一级和更大分歧区分开。*

## 85% 和 62% 的分母是什么？

报告把“完整解决所报问题且没有引入新问题”作为联合条件。被分析的 Claude 补丁中 85% 满足，维护者编写的补丁为 62%。这与维持 14 天未回滚不同，也不同于是否原封不动采用建议。实际上，已合入的修复中只有 17% 原样采用建议，49% 做了轻微修改，其余大幅改写或自行重写。维护者自写补丁的新增行数中位数为 45 行，模型补丁为 27 行。任务没有随机分配，这些数据更适合用来定位复核负担和失败类型，而难以据此给两类作者做因果比较。
