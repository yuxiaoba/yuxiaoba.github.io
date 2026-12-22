---
date: '2026-12-22'
published: true
layout: article
maintenance: daily-research
translation_source: assistant
writing_source: assistant
id: vllm-semantic-router-recipes-2026-12
title: 2026年12月22日｜vLLM Semantic Router 如何在工具循环中保持模型一致
lang: zh
source_type: tech
long_read: true
source_url: https://vllm.ai/blog/2026-12-21-vllm-sr-recipes
tags:
- agent-reliability
- inference-serving
summary: 同一编码会话里，给会话起名、规划跨文件修改和检查补丁需要的能力不同。vLLM Semantic Router 将分流决策写成可以检查的配方，同时规定哪些连续步骤应该留在同一模型上。
permalink: /tech/zh/vllm-semantic-router-recipes-2026-12/
published_at: '2026-12-22T12:20:11.594768+08:00'
updated_at: '2026-12-22T12:20:11.594768+08:00'
---
同一编码会话里，给会话起名、规划跨文件修改和检查补丁需要的能力不同。vLLM Semantic Router 将分流决策写成可以检查的配方，同时规定哪些连续步骤应该留在同一模型上。

Xunzhuo Liu and the vLLM Semantic Router Team · 2026-12-21 · [Introducing recipes.vllm-sr.ai: Ready-to-Run Routing for Your Agents, on Any Model and Any Hardware](https://vllm.ai/blog/2026-12-21-vllm-sr-recipes)

### 配方选择能力层级，部署再绑定模型

九种场景配方将回合分配给从 Free 到 Max 的五个层级。软件工程配方可以让轻量模型处理命名等后台工作，让较强模型处理规划和补丁审查，并指定推理 effort。场景规则只描述需要什么能力；部署者另行把每个层级绑定到可访问的模型。于是，同一条规则可以在开放权重、托管模型或混合部署中沿用，替换供应商时还能用原探针检查决定是否改变。

<a class="note-image-link" href="/assets/images/tech/vllm-semantic-router-recipes-2026-12/official.webp" target="_blank" rel="noopener" aria-label="查看原图 ↗"><img src="/assets/images/tech/vllm-semantic-router-recipes-2026-12/official.webp" alt="软件工程配方把规划等工作映射到能力层级，再由部署绑定具体模型。" loading="lazy"><span class="note-image-action">查看原图 ↗</span></a>

*软件工程配方把规划等工作映射到能力层级，再由部署绑定具体模型。*

### 工具调用的边界由谁维护

一次工具调用发出后，下一条输入往往只是工具结果。单独给这条消息分类可能会把结果交给另一个模型，而该模型没有发起调用。软件工程配方把一次工具循环绑定到最初发起它的模型，再对新的工作回合作决策。这里需要 harness 能识别会话、子 Agent 与后台调用，否则一条看似便宜的分流规则可能连工作单元都切错。Router 模式承担分类和派发；Engine 模式只提供判断模型，供已有网关自行使用。

### 189 项检查实际证明了什么

配方、模型绑定、harness 描述和探针都采用共享数据文件，网站、命令行和控制台从同一处读取。每个决策都需有探针，接入契约则为每个适用检查列出测试或文档与受测版本。作者报告七种 harness 搭配各配方和风格的连接配置检查通过 189/189。它支持的是配置兼容性，未给出相对于全程使用强模型的任务成功率、每次成功成本或尾延迟。若把这套设计移到自己的系统，首先可复用的是有边界的决策和逐条验证它们的方式。
