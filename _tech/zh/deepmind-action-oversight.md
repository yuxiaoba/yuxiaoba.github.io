---
id: deepmind-action-oversight
title: 2026年12月23日｜智能体动手前，监督器依据什么放行？
date: '2026-12-23'
lang: zh
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- agent-reliability
summary: 在多步任务里，读取外部资料与稍后使用文件可能隔着许多轮。
permalink: /tech/zh/deepmind-action-oversight/
translation_source: assistant-authored bilingual editorial notes
long_read: true
source_url: https://deepmind.google/blog/bringing-real-time-security-oversight-to-ai-agents/
published_at: '2026-12-23T12:21:41.366414+08:00'
updated_at: '2026-12-23T12:21:41.366414+08:00'
---
Pushmeet Kohli, Raluca Ada Popa · 2026-12-21  
[Bringing real-time security oversight to AI agents](https://deepmind.google/blog/bringing-real-time-security-oversight-to-ai-agents/)

## 把检查放到动作即将发生的位置

在多步任务里，读取外部资料与稍后使用文件可能隔着许多轮。只检查最后的回复，很难判断一次即将发生的数据传输是否符合原始任务。DeepMind 把监督器放在执行前，让其看到实际动作，结合会话内数据与文件的来源决定放行、阻止，或暂停等待授权。例如，向陌生目的地发送数据和删除未保存工作，涉及与普通读取不同的后果。监督器负责动作级判断，原有身份权限、隔离与数据丢失防护仍提供各自的约束。

## 规则与模型如何分工？

系统把多数决策放进代码，在需要上下文判断的局部环节才调用模型，还可查询持续更新的软件安全信息。这样既能让定义清晰的条件反复以相同方式处理，也保留了判断开放式任务的能力。监督器要解决的工程矛盾，是高风险动作需要额外证据，而大量例行动作承受不了逐步打断。原文报告已覆盖数千万次 Google 内部开发动作，接近 99% 无打断通过。该比例衡量告警摩擦，既没有给出每次判定的耗时，也无法单独推算漏检。

## 三组对照回答三个问题

一组针对监督器的对抗评测中，相对纯模型监督，成功攻击频率降为约四分之一。第三方 Gray Swan 在 Gemini 3.8 Flash 上比较“已有防护”与“已有防护加监督器”，成功攻击接近降为三分之一。另一组协同红队测试中降为约一半。三个分母不同，不能连乘成总防护倍数。产品落地范围也有限：报告描述 Antigravity Auto 模式和 Gemini 应用部分动作的初期上线；其他工具与数据权限组合需要各自检验。
