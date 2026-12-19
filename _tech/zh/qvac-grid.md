---
id: qvac-grid
title: 2026年12月19日｜QVAC Grid 缩短两次 GPU 执行之间的主机间隙
date: '2026-12-19'
lang: zh
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- inference-serving
summary: C++ 调度、CUDA 图与预编译如何共同影响单流速度和并发输出吞吐。
permalink: /tech/zh/qvac-grid/
translation_source: assistant
editorial_status: source-checked
long_read: true
source_url: https://qvac.tether.io/blog/qvac-grid-under-the-hood
published_at: '2026-12-19T08:51:02.463797+08:00'
updated_at: '2026-12-19T08:51:02.463797+08:00'
---
C++ 调度、CUDA 图与预编译如何共同影响单流速度和并发输出吞吐。

## 调度器在每一步都要及时返回

自回归解码每步只推进少量 token。即使计算内核很快，主机若迟迟不能选好下一批请求，GPU 仍会空等。QVAC Grid 从 SGLang 的调度器、内存池和前缀缓存出发，用 LibTorch 将服务进程实现为 C++。启动阶段按已测模型与 GPU 组合选择缓存容量、内存预算和适合捕获为 CUDA Graph 的批量形状，目的是让高频路径的配置可重复。

## 把编译移出服务进程

已支持的架构使用预编译内核，临时编译交给独立进程。命中已捕获批量形状时，主机一次提交重放整个步骤，其他形状则逐操作执行。CPU 可以在上一批结果处理完毕前提交下一批；融合内核和长提示词上的选择操作也有单独优化。因此，与其他引擎的差值包含调度、内核、图形状和重叠执行等多种因素，不能单靠实现语言解释。

评测口径还有两个影响解释的控制变量。DeepSeek 的三套引擎都使用 DSpark 草稿头，作者关闭了前缀缓存；H100 上各引擎可用的 KV 容量也相同。因此 16K 提示的比较没有把不同程度的跨请求缓存命中混进来，但也回答不了共享长系统提示的多轮服务谁更快。单流每秒产出多少 token，与同一节点在固定并发下的总产出，应在结果表中分开读。

## 单流速度与并发总量的不同分母

DeepSeek-V4.1-Flash 测试让所有用户同时开始，每个请求 16,384 个输入 token、1,024 个输出 token。八张 B300 上单用户为每秒 509 个输出 token，vLLM 0.35.0 和指定 SGLang nightly 分别为 270、195。八张 H100 上 64 并发时，Grid 的总输出为每秒 7,568 token，比两者分别高 24% 和 39%。H100 与 B300 的权重格式不同，而且同步到达、定长输出不会覆盖线上长短请求混排的等待尾部。这些结果最适合比较相同硬件和同一行负载。

原文 · Thomas Blanc · 2026-12-18 · [QVAC Grid Under The Hood: A C++ Engine With No Python In The Serving Process](https://qvac.tether.io/blog/qvac-grid-under-the-hood)
