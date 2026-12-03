---
id: google-ironwood-moe-part2-2026-12-02
title: 2026年12月3日｜Ironwood 用交错微批隐藏 MoE 通信
date: '2026-12-03'
lang: zh
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- systems-reliability
summary: DeepSeek-V3 的一次专家计算要等 token 分发，而下一层又要等专家输出被合回。扩展到 8,192 张 Ironwood 芯片时，每芯片每步只处理一条序列，留给通信的计算窗口很窄。Google
  的第二篇报告追踪的是一层训练里究竟有哪些资源空闲。
translation_source: assistant-authored paired Chinese/English reading notes
permalink: /tech/zh/google-ironwood-moe-part2-2026-12-02/
long_read: true
source_url: https://developers.googleblog.com/benchmarking-moe-training-on-ironwood-part-2-pursuing-peak-performance/
published_at: '2026-12-03T08:49:35.559369+08:00'
updated_at: '2026-12-03T08:49:35.559369+08:00'
---
DeepSeek-V3 的一次专家计算要等 token 分发，而下一层又要等专家输出被合回。扩展到 8,192 张 Ironwood 芯片时，每芯片每步只处理一条序列，留给通信的计算窗口很窄。Google 的第二篇报告追踪的是一层训练里究竟有哪些资源空闲。

## 给两种传输各找一段可重叠的计算

增加专家并行度，可以减少每设备需要聚合的权重，但 token 要跨更大的设备组传输。团队把每设备的批量拆成两条独立的微批依赖链。第一条在分发 token 时，另一条运行注意力；第二条在分发时，第一条运行专家计算。尾部还剩一次合并，于是把下一层第一个微批的注意力提前，并单独预取其权重。每设备一个序列的设置实际使用来自不同序列的两个半段，才能让两个微批独立。

<a class="note-image-link" href="/assets/images/tech/google-ironwood-moe-part2-2026-12-02/overview.png" target="_blank" rel="noopener" aria-label="交错后一个微批的计算覆盖另一个微批的传输，底行再填上跨层的空档。"><img src="/assets/images/tech/google-ironwood-moe-part2-2026-12-02/overview.png" alt="交错后一个微批的计算覆盖另一个微批的传输，底行再填上跨层的空档。" loading="lazy"><span class="note-image-action">查看原图 ↗</span></a>

*交错后一个微批的计算覆盖另一个微批的传输，底行再填上跨层的空档。*

## 让编译器保留预期顺序

如果编译器重新把两条链融合，手工安排的重叠就会消失。团队把前向层拆成八个阶段，在阶段之间放优化屏障，阶段内部仍让 XLA 调度融合。在三维环面上，token 和权重采用不同方向的链路，避免两种传输同时争用一个方向。图上的完整重叠描述的是稳态调度，并不能直接推出所有规模上的芯片效率相同。

## 只为真正到达专家的 token 保存激活

为避免丢弃 token，按最坏路由分配会让 EP=16 的每设备缓冲区达到平均负载的 16 倍。团队改用可重复填充的小缓冲区，容量设成平均值三倍；超出时可以循环处理，实测无需循环。58 个 MoE 层再共享一个激活区，每层只写有效行，使总容量相当于每层平均负载的 1.2 倍。若共享区溢出仍可在反向阶段重算。这个设计把最坏情况保留为后备路径，同时减少通常情形的 HBM 占用。

## 每芯片吞吐仍随规模下降

在单一 ICI 域内，DeepSeek-V3 671B 预训练达到目标质量时，2,048、4,096 和 8,192 芯片分别为 4,997、4,790 和 3,689 tokens/s/chip，有效模型 FLOPs 利用率为 57%、55% 和 45%。这些是整套调度、缓冲布局和融合内核共同作用后的数字。单项机制的证据来自依赖与剖析，不能把整项吞吐都归给微批交错。

Kevin Wang, Jesse Lu, Caitlin Stanton, Daniel Mandragona · 2026-12-02 · [Benchmarking MoE Training on Ironwood, Part 2: Pursuing peak performance](https://developers.googleblog.com/benchmarking-moe-training-on-ironwood-part-2-pursuing-peak-performance/)
