---
id: agent-sandbox-trust-boundaries
title: 2026年12月24日｜谁能代表智能体行事，也是沙箱隔离的一部分
date: '2026-12-24'
lang: zh
published: true
layout: article
maintenance: daily-research
translation_source: assistant
tags:
- agent-reliability
- systems-reliability
summary: 一个进程遵守网络和文件权限，并不能回答整项智能体工作负载能影响哪些外部状态。Berkeley RDI 与 Verina 的审计把问题追到委托关系：智能体可以提出请求，而真正执行操作的组件可能拥有另一套权限。
source_type: tech
long_read: true
source_url: https://blog.verina.io/agent-sandbox-layers/
permalink: /tech/zh/agent-sandbox-trust-boundaries/
published_at: '2026-12-24T08:56:42.147583+08:00'
updated_at: '2026-12-24T08:56:42.147583+08:00'
---
一个进程遵守网络和文件权限，并不能回答整项智能体工作负载能影响哪些外部状态。Berkeley RDI 与 Verina 的审计把问题追到委托关系：智能体可以提出请求，而真正执行操作的组件可能拥有另一套权限。

## 五层各回答一个问题

最上层是操作者写下的策略，首先要判断它是否准确表达允许的行为。执行层负责在每个受控入口落实这些规则。第三层是代办工作的受信服务，例如日志收集器；第四层是隔离运行时，第五层是共享宿主内核与硬件。按层梳理的好处，是能指出一个保证依赖谁：限制智能体的直接权限，与限制代办服务可以产生的副作用，是两项需要分别落实的约束。

## 用对分母才看得出信任边界

作者审计九套开源沙箱，报告 198 项发现，其中 63 项被评为高危或严重。再取出智能体得以读取或改变宿主或其他沙箱状态的 101 项，其中 53 项涉及受信服务。53 的分母是这一特定后果的发现数；它不是部署中遭遇事故的概率，也不能用于比较各产品的安全性。披露尚在进行，公开材料按层给出聚合结果和匿名案例。

## 从组件保证走向整个工作负载

文章提出先为各层写清楚保证与假设，再检查上一层依赖的性质是否由下一层提供。若某个服务由外部供应方运行，可用的证据往往是接口契约，而不是该服务的实现证明。类似地，已有内核隔离证明也不能自动覆盖操作者的策略、服务委托与部署配置。这次实证支持优先审查跨层依赖；覆盖完整系统的组合证明仍是作者提出的后续工作。

Zhe Ye, Hantao Lou, Zhun Wang, Tianneng Shi, Dawn Song · 2026-12 · <a href="https://blog.verina.io/agent-sandbox-layers/">Breaking Agent Sandboxes, Layer by Layer</a>
