---
id: pytorch-graph-fqn
title: 2026年12月19日｜用 CUDA 图节点 ID 把性能热点追溯到 PyTorch 层
date: '2026-12-19'
lang: zh
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- observability
summary: 图捕获时保存层名，采样后用节点 ID 连接，融合内核也能保留多个来源。
permalink: /tech/zh/pytorch-graph-fqn/
translation_source: assistant
editorial_status: source-checked
long_read: true
source_url: https://pytorch.org/blog/performant-profiling-mapping-cuda-graph-kernels-to-fully-qualified-pytorch-layer-names/
published_at: '2026-12-19T08:51:02.463797+08:00'
updated_at: '2026-12-19T08:51:02.463797+08:00'
---
图捕获时保存层名，采样后用节点 ID 连接，融合内核也能保留多个来源。

## 为什么一次图重放会抹去层名

在未编译的执行轨迹里，常可通过 CPU 上的算子范围找到它启动的 GPU 内核。Inductor 会先把多个算子融合成一个内核；CUDA Graph 又会捕获一组启动操作，随后整张图由一次调用重放。重放期间没有原先那串 CPU 启动事件，放在 Python 调用旁的标记无法说明图里某个长内核属于哪层。另跑一次 eager 虽能看到层名，却可能得到不同的融合边界和内核。

## 在捕获时建立对应关系

PyTorch 的方案在编译与图捕获期间保留来源模块的全限定名，并把它关联到 CUDA 13.1 提供的持久图节点 ID。性能轨迹中的内核事件带有同一个 ID，运行结束后才做连接。一个融合内核可以同时关联多个层名，因而保留了一次实际执行对应多个源算子的事实。预热完成后已存在映射，稍后才开启采样仍可解释这段重放，无需每一轮再插入层级标记。



<a class="note-image-link" href="/assets/images/tech/pytorch-graph-fqn/figure.png" target="_blank" rel="noopener" aria-label="查看原图 ↗"><img src="/assets/images/tech/pytorch-graph-fqn/figure.png" alt="图重放的内核事件按图节点 ID 关联回模型层。" loading="lazy"><span class="note-image-action">查看原图 ↗</span></a>

*图重放的内核事件按图节点 ID 关联回模型层。*

## 怎样读带名字的时间线

官方示例用同一小型卷积网络展示连接前后的重放。Nsight Systems 必须记录节点粒度事件；若只有整张图的范围，事后没有键可连接。PyTorch profiler 则从内核活动事件中提供图节点 ID。文中“无额外运行时开销”针对这个离线归因设计，编译阶段仍需生成映射，采样工具本身也有成本。层名回答热点来自哪段模型，进一步判断慢在访存、同步还是计算，仍要结合该事件的时间和硬件数据。

原文 · Alex Settle, Zeyuan “Faradawn” Yang · 2026-12-16 · [Performant Profiling: Mapping CUDA Graph Kernels to Fully Qualified PyTorch Layer Names](https://pytorch.org/blog/performant-profiling-mapping-cuda-graph-kernels-to-fully-qualified-pytorch-layer-names/)
