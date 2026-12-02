---
id: flashduty-10x-production-changes
title: 2026年12月2日｜Flashduty 怎样把变更单变成可执行的回滚条件
date: '2026-12-02'
lang: zh
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- observability
- systems-reliability
summary: 一次发布出问题后，值班人员首先需要知道线上究竟改了什么、从哪一刻开始异常，以及什么条件足以回滚。Flashduty 的做法是让 AI 在发布前根据代码差异和生产状态写出这些答案，由工程师审批后再按单执行。变更单因此既是发布计划，也是事后排查时可按时间与服务检索的记录。
translation_source: assistant
permalink: /tech/zh/flashduty-10x-production-changes/
long_read: true
source_url: https://www.flashduty.com/en/now/blog/ai-driven-production-changes
published_at: '2026-12-02T08:46:35.365429+08:00'
updated_at: '2026-12-02T08:46:35.365429+08:00'
---
一次发布出问题后，值班人员首先需要知道线上究竟改了什么、从哪一刻开始异常，以及什么条件足以回滚。Flashduty 的做法是让 AI 在发布前根据代码差异和生产状态写出这些答案，由工程师审批后再按单执行。变更单因此既是发布计划，也是事后排查时可按时间与服务检索的记录。

Flashduty Engineering · 2026-11-30 · [10x production changes with AI](https://www.flashduty.com/en/now/blog/ai-driven-production-changes)

## 从代码差异形成可判断的停损条件

起草时先比较线上版本和主分支，枚举其间 PR 并逐项读 diff。工单的 14 个字段中，影响评估和回滚方案必填。回滚目标直接取当时线上镜像；若改动含不可逆的数据变更，工程师要决定是否接受。文中修复数据库死锁的例子将约 100 毫秒的 API P99 基线写入工单，并约定 P99 超过 200 毫秒持续十分钟则触发处置。触发信号、观察时长与回滚对象被同时固定，接班的人才有可能重复同一个判断。

<a class="note-image-link" href="/assets/images/tech/flashduty-10x-production-changes/flashduty-10x-production-changes.png" target="_blank" rel="noopener" aria-label="表单把回滚方案设为必填项，要求写出可判定的数值与持续时间。"><img src="/assets/images/tech/flashduty-10x-production-changes/flashduty-10x-production-changes.png" alt="表单把回滚方案设为必填项，要求写出可判定的数值与持续时间。" loading="lazy"><span class="note-image-action">查看原图 ↗</span></a>

*表单把回滚方案设为必填项，要求写出可判定的数值与持续时间。*

## 审批后，发布状态仍需复核

工程师确认方案，预生产验证之后再决定是否进入生产。第一批实例换新时，其余实例继续跑旧版，默认观察十分钟。后台观察者每 60 秒读告警，每两分钟检查工单指定的停损信号。实例重启等硬条件可立即回滚；对延迟升高等信号先暂停并限时判断是否与变更有关。每次操作前还要检查同一服务是否有别的发布进行，以及线上是否仍是起草时看到的版本。这样能识别审批后发生的并发变更。团队记录的一次全量发布后双副本服务回滚耗时 26 秒。

## 十倍变更量说明了什么

此前十个月平均每月约 45 次生产变更，10 月为 453 次，11 月为 523 次，每次发布的内容也缩小到一两个 PR。将 505 张人工工单与 1,018 张 AI 起草工单相比，写明停损条件的比例从 45% 升到 99%，写明回滚版本的比例从 79% 升到 93%。这两项指标直接衡量故障发生时有没有可执行的依据。两个月内事故本来就少，作者没有得出变更导致的事故率升降结论；审批边界、每单规模和记录质量，比单看发布次数更能解释这次流程改变。

## 一次数据库死锁如何用变更记录排除嫌疑

11 月 30 日凌晨，存放告警的 PostgreSQL 报告死锁。值班人员查看触发前 24 小时的变更，发现其间完成的两次发布都涉及另一服务的采集组件，没有修改写入告警数据的服务。团队据此把调查转向其他路径，最后定位到每周一凌晨运行的分区创建任务。AI SRE 使用同一批记录，查询区间从事故前 24 小时延伸到开始后一小时。能排除近期发布，取决于配置、数据库维护等不发代码的操作也留下记录，并且每张单都写清影响范围；只有时间接近，不能认定两件事有因果关系。
