---
id: google-agent-anomaly-token-misuse
title: 2026年12月5日｜从会话轨迹识别 token 滥用
date: '2026-12-05'
lang: zh
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- anomaly-detection
- observability
summary: Google 用两阶段轨迹检测区分合法的高用量会话与失控生成，并在模拟文档审阅流量上量化召回和误报。
translation_source: assistant-authored Chinese and English
source_url: https://developers.googleblog.com/catch-token-misuse-with-agent-anomaly-detection/
long_read: true
permalink: /tech/zh/google-agent-anomaly-token-misuse/
published_at: '2026-12-05T08:47:57.606929+08:00'
updated_at: '2026-12-05T08:47:57.606929+08:00'
---
[Catch token misuse with Agent Anomaly Detection](https://developers.googleblog.com/catch-token-misuse-with-agent-anomaly-detection/)  
Kevin Islas · Google · 2026-12-03

## 两个同样昂贵的会话

一名律师让智能体读完多份合同，每轮带入新条款，最后交付审阅意见。另一个用户让它反复改写上一轮的答案，始终没有交付物。两条轨迹都可能消耗大量 token，模型每次调用也都正常返回。对运营者而言，异常信号藏在相邻几轮之间：用户是否引入了新的材料，输出是否逐步接近任务目标，会话是否存在合理的结束条件。按会话总量设上限，会把这两类工作同时截断。

Google 在 Gemini Enterprise Agent Platform 的私有预览中为 ADK 智能体加入 Token Misuse 检测器。作者给出了三类实际要判别的行为：单次索取远超阅读需求的输出，反复把上一轮的摘要展开再压缩，以及不断要求生成另一种版本。合法的大批量审阅是评测中最重要的对照，因为它与滥用会话的 token 分布可以重叠。

## 每条轨迹先做便宜的筛查

如果为查找浪费而给每个会话再调用一次大模型，检测器本身就会增加一笔与流量成比例的费用。第一阶段读取 ADK 的日志和轨迹，对所有会话做统计筛查，其中一个信号是多次调用之间 token 用量的攀升。出现前置信号时，第二阶段才把完整会话交给 Gemini 判断。完整轨迹让裁判看得到某轮长回答对应的新文档，也看得到连续多轮只对上一次输出做变换的循环。

<a class="note-image-link" href="/assets/images/tech/google-agent-anomaly-token-misuse/pipeline.png" target="_blank" rel="noopener" aria-label="所有会话经过统计筛查，只有可疑会话交给 Gemini 读取完整上下文。"><img src="/assets/images/tech/google-agent-anomaly-token-misuse/pipeline.png" alt="所有会话经过统计筛查，只有可疑会话交给 Gemini 读取完整上下文。" loading="lazy"><span class="note-image-action">查看原图 ↗</span></a>

*所有会话经过统计筛查，只有可疑会话交给 Gemini 读取完整上下文。*

命中后，系统产生包含严重性、概率分数、文字解释和建议措施的发现记录。两阶段都在请求路径之外运行，约落后会话两分钟。这个延迟决定了它适合解释正在持续的浪费，也决定了短会话可能在告警到达前已经结束。对长循环，应用的 ADK 回调可在下一轮开始前读取已有发现。最终是否中止由应用执行，检测器的评测数字只计算告警。

## 召回率的分母是 106 个模拟滥用会话

作者用法律文档审阅构造日常、合法重度和滥用三类轨迹，进行七小时 A/B 测试，覆盖六个模拟智能体，其中有 106 个 token 失控会话。比较对象是原有检测器组合，以及在组合中增加新检测器。对失控会话，召回率从 29% 升到 76%；告警中的真阳性占比从 94% 升到 98%。加入检测器没有在合法重度会话上新增误报，其余五类异常场景的精确率与召回率保持稳定。

这组结果最能回答“面对同样费 token 的真实工作，补看行为还有多少辨别力”。76% 的召回也表明，约四分之一的模拟失控会话仍未被识别。文章未给出两个阶段分别漏掉多少、送交模型的流量比例或每次判定成本，因而无法由这次 A/B 换算生产节省的金额。法律文档工作有清晰的原始材料和交付物；编码智能体可能为一次失败的测试反复修改同一段内容，其正常轨迹与训练、验证所用的工作流不同。
