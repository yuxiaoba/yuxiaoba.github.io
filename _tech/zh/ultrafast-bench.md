---
id: ultrafast-bench
title: 2026年12月12日｜Ultrafast-Bench 怎样检验智能体写出的解码引擎
date: '2026-12-12'
lang: zh
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- coding-agents
- inference-serving
summary: 给编码智能体八个小时，最终要交付什么，才能判断它确实优化了推理引擎？Ultrafast-Bench 把任务限定在单请求解码，让不同智能体在相同起点上优化同一个硬件目标，并把实验迭代工具和最终验收分开。
translation_source: assistant-authored paired Chinese/English reading notes
permalink: /tech/zh/ultrafast-bench/
source_url: https://ultrafast-bench.github.io/
long_read: true
published_at: '2026-12-12T08:47:42.816593+08:00'
updated_at: '2026-12-12T08:47:42.816593+08:00'
---
给编码智能体八个小时，最终要交付什么，才能判断它确实优化了推理引擎？Ultrafast-Bench 把任务限定在单请求解码，让不同智能体在相同起点上优化同一个硬件目标，并把实验迭代工具和最终验收分开。

## 哪些代码可改，哪些条件固定

DeepSeek-V4.1-Flash 任务从未融合的 SGLang 实现出发，在四张 Blackwell GPU 上运行。Harbor 环境固定运行时外壳、测试和计时器，可编辑的范围是七个计算块。这个边界让候选方案可以改变计算、访存和通信，同时保留相同的输入输出契约。以单请求为目标，还意味着不能靠提高 batch 把启动和权重读取成本摊薄。

## 缩短每次试验，再独立复核

长驻引擎避免每次都重载权重，编译缓存减少重复构建，GPU 队列让智能体在已有实验运行时继续写代码。分级测试使失败候选提前退出，冻结快照和 ABBA 交错计时减轻漂移。最终提交在可信副本上重新构建，按留出的提示及上下文长度复查数值，按最慢 rank 计时。项目示例中，同样时长内尝试次数从 15 到 105，这既反映工具缩短反馈周期，也意味着模型获得了更多改错机会。

## 944 token/s 的比较对象

项目详页给出的八小时最佳结果为每秒 944 token，人类专家实现为 1,056 token；后者的 54 天指从首个提交到对照版本的日历跨度。这个跨度不能折算成专家连续工作小时，也无法据此得出等比例的劳动节省。基准测的是固定模型、设备和单流条件下的解码速度。它对智能体搜索效率和验收质量有区分力，多用户排队、缓存争用与服务尾延迟则需要其他负载。

naive.ai · 2026-12 · [Ultrafast-Bench: Can agents build a 1000+ token/s runtime overnight, or even beat human SOTA in one day?](https://ultrafast-bench.github.io/)
