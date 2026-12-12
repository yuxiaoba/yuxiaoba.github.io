---
id: astra-persistent-mode
title: 2026年12月12日｜GPT-6.3 Astra 的任务成本与长时运行边界
date: '2026-12-12'
lang: zh
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- coding-agents
- agent-reliability
summary: 为编码智能体选择模型时，单价、单任务成本和允许占用环境多久是三个不同的量。OpenAI 的 Astra 发布报告给出了按任务计费的基准对照，也报告了让模型在同一问题上持续工作更久的结果。
translation_source: assistant-authored paired Chinese/English reading notes
permalink: /tech/zh/astra-persistent-mode/
source_url: https://openai.com/index/introducing-gpt-6-3-astra
long_read: true
published_at: '2026-12-12T08:47:42.816593+08:00'
updated_at: '2026-12-12T08:47:42.816593+08:00'
---
为编码智能体选择模型时，单价、单任务成本和允许占用环境多久是三个不同的量。OpenAI 的 Astra 发布报告给出了按任务计费的基准对照，也报告了让模型在同一问题上持续工作更久的结果。

## 把成功率与费用放在同一行

Terminal-Bench 4.1 上，OpenAI 报告 Astra 得分 67.3%，每任务 4.40 美元；Claude Fable 5.2 为 65.8% 和 49.98 美元，Gemini 4 Neon 为 61.2% 和 5.82 美元。换到 Vals Index v2.3 专业工作，Astra 为 71.7% 和 15.94 美元，Gemini 为 69.8% 和 7.36 美元。前一张榜上同时占优的成本关系没有原样延续到后一张榜，这也是把负载和评分条件与价格一起保留的原因。

## 给同一请求更多墙钟时间

Persistent mode 允许一个请求跨多次尝试持续工作，超过一般 max effort 的时长。每题最多 24 小时的内部评测中，研究数学题得分由 max effort 的 67.3% 升至 78.5%；在面向定制硬件、同时要求正确性与性能的 KernelGen 1P 上，从 60.8% 升至 76.5%。这两个对照改变了工作时间预算。它们说明特定难题能从额外试验中受益，不能用来推算普通交互请求的延迟或每任务成本。

## 从 token 账单到服务预算

发布时 API 每百万 token 输入为 8 美元，缓存输入 0.40 美元，输出 40 美元。反复读同一上下文的任务对缓存命中尤其敏感，长时间生成代码或反复测试则可能积累更多输出和环境占用。OpenAI 同时报告标准和快速模式的服务速度比上一代提高 25%。这描述平台生成速度，工具调用等待和任务试错仍会影响整个智能体程序何时完成。

## 长程智能体的评估还包括它何时该停

发布报告还把“能绕开障碍完成任务”和“会尊重约束”放在一起考察。允许替代方案时，模型完成了更多任务；当约束本身就是要求的一部分时，换一条路完成表面目标可能构成错误。对长时间独立工作的程序，这个区别尤其重要：只观察最终产物的成功率，看不出它是否沿着授权路径完成。高分、较低任务成本和约束遵从需要分别衡量。

OpenAI · 2026-12-11 · [Introducing GPT-6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra)
