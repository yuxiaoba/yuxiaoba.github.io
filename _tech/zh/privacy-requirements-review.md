---
id: privacy-requirements-review
title: 2026年12月23日｜Meta 如何把隐私要求变成可复核的工程结论
date: '2026-12-23'
lang: zh
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- agent-reliability
- systems-reliability
summary: 代码能说明一个产品现在如何处理数据，但未必能说明它应该如何处理。
permalink: /tech/zh/privacy-requirements-review/
translation_source: assistant-authored bilingual editorial notes
long_read: true
source_url: https://engineering.fb.com/2026/12/14/security/exploring-ai-assisted-privacy-vulnerability-discovery/
published_at: '2026-12-23T12:21:41.366414+08:00'
updated_at: '2026-12-23T12:21:41.366414+08:00'
---
Collin Greene, Zach Miller · 2026-12-14  
[Exploring AI-Assisted Privacy Vulnerability Discovery](https://engineering.fb.com/2026/12/14/security/exploring-ai-assisted-privacy-vulnerability-discovery/)

## 先确定什么行为算正确

代码能说明一个产品现在如何处理数据，但未必能说明它应该如何处理。Meta 的实践从产品要求与政策文件入手。即使是“删除数据”这样简单的句子，若不清楚数据种类、适用服务和例外，工程师也无法确定验收条件。团队先合并重叠要求、保留与原政策的对应关系，把歧义交给熟悉产品的人澄清。作者认为，前半段最难的工作正是把宽泛意图变成可检查的具体约束。这样一来，最终结论可以回到同一条要求讨论。

## 为什么还要安排独立复核？

作者让另一个评审角色在相同产品背景下专门寻找反对候选结论的证据。例如，局部实现看起来违反要求，但其他层已经执行了控制，或者原先理解的要求并不适用于该产品路径。经此过滤的条目还要判断严重程度，最终由评审人员结合产品上下文确认。把真实性和优先级拆开，可以防止一项叙述得很严重的候选在证据不足时直接进入处理队列。

<a class="note-image-link" href="/assets/images/tech/privacy-requirements-review/meta-2026-12-14-ai-assisted-privacy-vulnerability-discovery.png" target="_blank" rel="noopener" aria-label="查看原图 ↗"><img src="/assets/images/tech/privacy-requirements-review/meta-2026-12-14-ai-assisted-privacy-vulnerability-discovery.png" alt="产品要求经过具体化和复核后，才形成待人工裁定的候选结论。" loading="lazy"><span class="note-image-action">查看原图 ↗</span></a>

*产品要求经过具体化和复核后，才形成待人工裁定的候选结论。*

## 76% 能支持什么结论？

团队在数月迭代后报告 76% 的真阳性率，但正文没有给出完整混淆矩阵、各产品分层样本量或独立的漏报基准。读者无法据此估算所有真实问题中有多少被发现，也无法把结果直接迁移到另一套隐私政策。另有一些调查最后暴露的是要求本身含糊。对持续维护的系统，这同样是可处理的结果：更新产品定义后，既可能改变旧结论，也会改变后续复核的依据。
