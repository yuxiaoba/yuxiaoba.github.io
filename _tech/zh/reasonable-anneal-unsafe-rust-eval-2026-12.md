---
date: '2026-12-22'
published: true
layout: article
maintenance: daily-research
translation_source: assistant
writing_source: assistant
id: reasonable-anneal-unsafe-rust-eval-2026-12
title: 2026年12月22日｜Anneal 首测把不安全 Rust 的证明成本拆到每道题
lang: zh
source_type: tech
long_read: true
source_url: https://reasonable.io/blog/anneal-proof-first-look/
tags:
- coding-agents
- systems-reliability
summary: 一个模型熟悉 Lean，并不等于它能在一套新的 Rust 内存模型下证明指针程序正确。Reasonable 在 Anneal 发布数日后测试模型原样使用工具链的能力。它为每道题准备了可通过的参考证明，并同时报告成功、费用和完成时间。
permalink: /tech/zh/reasonable-anneal-unsafe-rust-eval-2026-12/
published_at: '2026-12-22T12:20:11.594768+08:00'
updated_at: '2026-12-22T12:20:11.594768+08:00'
---
一个模型熟悉 Lean，并不等于它能在一套新的 Rust 内存模型下证明指针程序正确。Reasonable 在 Anneal 发布数日后测试模型原样使用工具链的能力。它为每道题准备了可通过的参考证明，并同时报告成功、费用和完成时间。

Ferenc Huszár · Reasonable · 2026-12-12 · [Proving unsafe Rust with Anneal: A first look eval of frontier models](https://reasonable.io/blog/anneal-proof-first-look/)

### 指针与循环为什么单独分组

对安全 Rust，所有权与借用检查已经排除了一类内存错误，工具可把许多函数转成纯函数进行推理。Anneal 面向 unsafe 代码，还需要显式处理分配、边界、对齐和初始化。涉及原始指针的循环又多一层困难：要找出每次迭代前后都成立的不变量。评测因此将 100 个合成任务分成五组，每组 20 个。前三组是逐渐加难的安全函数，后两组分别测试指针和指针循环。部分难题来自改写为正确且可证明的真实案例。

### 怎样判断一次提交有效

每个模型用同一种单 shell 工具的 Agent 框架运行，在每题最多 80 步、45 分钟内可多次调用 Anneal。最后一次提交需要通过检查器。评测另行检查原始程序与规格是否被修改，并查看轨迹是否绕开任务要求。每模型每题只尝试一次；按子集重抽样得到的置信区间反映题目抽样差异，没有估计不同随机运行间的方差。

### 成功率、费用与耗时对应不同分母

GPT-6.3 Astra 通过 100/100，GPT-6.2 Sol 通过 97/100。Claude Fable 5.2 通过全部安全题，在指针循环组通过 10/20。平均 API 费用按所有尝试计算，Sol 为每题 0.58 美元，Fable 为 6.61 美元；成功证明的完成时间中位数则分别为 4.4 和 8.2 分钟。费用包含失败尝试，完成时间只描述得到证明的题。两项指标放在一起，才能看出多花算力是在扩展可证明的范围，还是仅仅延长未成功的尝试。结果针对这套给定正确程序和规格的任务，不能直接表达从需求写出可信规格的能力。
