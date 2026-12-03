---
id: flashduty-ai-sre-im-reply-iterations-2026-12-02
title: 2026年12月3日｜Flashduty 如何让 AI SRE 在群里回复后继续调查
date: '2026-12-03'
lang: zh
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- agent-reliability
- observability
summary: 在群聊中，答复值班人员和完成调查是两件不同的事。Flashduty 的第二版 AI SRE 曾遇到一个很具体的故障：有人中途追问，模型认真答了一句，正在进行的原调查却跟着结束了。
translation_source: assistant-authored paired Chinese/English reading notes
permalink: /tech/zh/flashduty-ai-sre-im-reply-iterations-2026-12-02/
long_read: true
source_url: https://www.flashduty.com/en/now/blog/ai-sre-im-reply-iterations
published_at: '2026-12-03T08:49:35.559369+08:00'
updated_at: '2026-12-03T08:49:35.559369+08:00'
---
在群聊中，答复值班人员和完成调查是两件不同的事。Flashduty 的第二版 AI SRE 曾遇到一个很具体的故障：有人中途追问，模型认真答了一句，正在进行的原调查却跟着结束了。

## 把发言从结束条件改成工具动作

第一版把思考、工具调用和结论连续刷新在一张消息卡里。服务在一轮完成前不能处理新问题，多个平台又对刷新频率有不同限制。第二版把内部过程折叠为待办列表，让群里单独收到结论，却触发了框架的另一项约定：模型只输出文本、没有调用工具时，本轮便结束。团队尝试修改提示后，把「回复群聊」实现为工具调用。模型可以发出回答，然后继续处理原任务；追问在当前一批工具调用完成后处理，从而不必中断正在运行的查询。

<a class="note-image-link" href="/assets/images/tech/flashduty-ai-sre-im-reply-iterations-2026-12-02/overview.png" target="_blank" rel="noopener" aria-label="直接输出文本会结束轮次；调用回复工具后，调查仍能继续。"><img src="/assets/images/tech/flashduty-ai-sre-im-reply-iterations-2026-12-02/overview.png" alt="直接输出文本会结束轮次；调用回复工具后，调查仍能继续。" loading="lazy"><span class="note-image-action">查看原图 ↗</span></a>

*直接输出文本会结束轮次；调用回复工具后，调查仍能继续。*

## 首条消息和中途更新分别解决什么问题

不直播工具过程后，群里有时要等几分钟才看见动静。第三版先用一句话说明要查哪里，再开始调查。团队在六个案例上评估，首次答复从 260–457 秒提前到 5–23 秒，六题均提前，回答正确比例没有下降。这组数字衡量的是用户收到首次有意义反馈的时间；它没有给出事故修复耗时的变化。团队也试过沉默超过两分钟就强制发言，结果群里多出「还在查」之类的消息。现行版本只在时间线、范围或其他证据有新发现时发进展。

## 写给没有看过查询过程的同事

一次发布故障中，调查已经找到了连接优雅关闭时间与容器停机窗口不一致，但回复开篇堆着毫秒时间戳、端点和配置名，群里的人很难提取行动。团队让模型先答提问，再说明发生了什么、影响、行动和待确认部分；仅保留读者核验结论所需的标识，其余细节留在事故评论。文章展示的改写前后案例来自不同事件，只能用来观察可读性差异。

## 多个事故共享一段上下文的剩余问题

当前版本仍可能把同群里的不同事件混入一段长上下文。开发中的第四版计划由主群 Agent 分派任务，每个调查线程拥有独立上下文、待办与报告，主群从线程记录读取进展。这个设计针对话题隔离；前三版实际修正的则是轮次生命周期和群消息的信息量，两者需要不同的验证。

Flashduty Engineering · 2026-12-02 · [How we iterate on AI SRE replies in chat](https://www.flashduty.com/en/now/blog/ai-sre-im-reply-iterations)
