---
date: '2026-12-17'
lang: zh
published: true
layout: article
maintenance: daily-research
translation_source: assistant-authored bilingual notes
id: raven-1-trajectory-evaluation
title: 2026年12月17日｜raven-1 如何从百万 token 的轨迹中找回判断依据
source_type: tech
source_url: https://www.langchain.com/blog/raven-1-evaluating-agent-trajectories
long_read: true
tags:
- agent-reliability
- observability
summary: raven-1 先筛选轨迹片段，再回答多个评估问题。内部基准给出了证据定位能力的价格边界。
permalink: /tech/zh/raven-1-trajectory-evaluation/
published_at: '2026-12-25T08:47:23.970889+08:00'
updated_at: '2026-12-25T08:47:23.970889+08:00'
---
一条轨迹最后写着“测试通过”，不足以回答“修复之后真的重新跑过测试吗”。评审需要找到修改代码的动作、随后调用的工具以及对应结果，还要确认这些事件属于同一个执行分支。LangChain 的 raven-1 把这个问题拆成两笔计算开销。一套较小的模型遍读记录，另一套模型只对与问题有关的片段作判断，返回答案时附上原轨迹中的位置。

## 先恢复事件顺序，再决定保留什么

一个 thread 可能包含多次调用和若干子智能体。每次模型调用往往重新携带一段历史，直接拼接会让同一条工具消息出现多次。LangSmith 从 trace 整理出按首次出现顺序排列、去除重复的消息、工具调用和结果，用会话标识区分不同子智能体及上下文段，保留回到原始运行的链接。这样，后面标记的证据才能回到一个可检查的事件。

<a class="note-image-link" href="/assets/images/tech/raven-1-trajectory-evaluation/figure.png" target="_blank" rel="noopener" aria-label="查看原图"><img src="/assets/images/tech/raven-1-trajectory-evaluation/figure.png" alt="同一线程的多次调用被整理为去重的有序轨迹，仍保留回到原运行的关系。" loading="lazy"><span class="note-image-action">查看原图 ↗</span></a>

*同一线程的多次调用被整理为去重的有序轨迹，仍保留回到原运行的关系。*

长度分布解释了为什么简单截断不够。LangChain 从七个内部智能体各抽取 100 个 thread，700 个中有 22 个超过百万 token，最长约 660 万。raven-1 公布的输入上限是 500 万 token，连这组内部样本也有超过上限的情况。保留每条消息的首尾能减小输入，却可能正好剪掉藏在长工具结果中间的失败。

## 一次筛选服务多个问题

技术报告披露，第一阶段是一个 70M 参数模型，按 128 token 分块，对照每个评估问题给块打分。系统按预算为各问题挑选高分片段，按原顺序组织并扩展上下文。例如，同一轮需要判断“用户是否沮丧”和“修改后是否重测”，前者需要用户消息，后者需要一组有先后的工具记录。报告中的例子从 23,300 token 压到 1,400，保留这两条线索，舍去大部分文件正文。这是一个具体案例，压缩比会随问题而变。

第二阶段由 Qwen3.6-35B-A3B 改造而来，40 层中删去八层。读投影后的轨迹时每 token 激活四个路由专家，处理问题时激活八个；多个问题共用轨迹前缀的 KV cache。因此，对同一运行提多个问题可以分摊读轨迹的成本。答案附带原消息中的字段路径和字符偏移，值班人员可以从“没有恢复工具错误”跳回那条调用和后续响应。第一阶段若遗漏了关键片段，第二阶段能给出位置也无法弥补这个缺口。

## 把准确率、证据位置和账单分别读

内部基准中，raven-1 得分 77.3，每千条轨迹费用为 1.14 美元。团队报告其准确率约为 Opus 5.5 的 90%，费用约为后者的 1/450。90% 是相对另一模型的指标，不能当作所有故障类型都有 90% 召回率。发布时的计费规则为每请求 0.00075 美元，另加每百万输入 token 0.0025 美元，超过 20 万 token 的部分按标准 token 单价的 20% 计费。固定请求费、长度分布和每次一起提交的问题数都会影响实际账单。

从运维角度看，证据位置让两种错误更容易分清：模型找对了原始事件却误判含义，或它给出的片段根本支撑不了结论。内部基准反映的是团队选定的问题和轨迹；要判断线上罕见故障能否被发现，还需看对应问题的漏报，以及返回片段是否足够让人复核。

Ankush Gola, Eugene Yurtsev, Nick Hollon · 2026-12-16 · [raven-1: a model for evaluating agent trajectories](https://www.langchain.com/blog/raven-1-evaluating-agent-trajectories) · [技术报告](https://www.langchain.com/blog/how-we-built-raven-1-million-token-trajectories)
