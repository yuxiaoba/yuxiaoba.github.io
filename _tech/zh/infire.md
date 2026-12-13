---
id: infire
title: 2026年12月13日｜Infire 如何在两台 GPU 服务器之间交接 KV 缓存
date: '2026-12-13'
lang: zh
published: true
layout: article
maintenance: daily-research
source_type: tech
long_read: true
source_url: https://blog.cloudflare.com/open-sourcing-infire/
tags:
- inference-serving
summary: 解码端先为提示词预留缓存页，预填充端再直写显存。Cloudflare 用这次交接解释阶段吞吐、生产尾延迟和新模型适配成本。
translation_source: assistant
permalink: /tech/zh/infire/
published_at: '2026-12-13T08:35:34.437990+08:00'
updated_at: '2026-12-13T08:35:34.437990+08:00'
---
一段长提示词到达时，正在逐字输出的请求可能突然变慢。在同一组 GPU 上，预填充需要集中算力处理输入，解码则反复从显存读取状态，每步只往前走一个 token。Cloudflare 的 Rust 引擎 Infire 把两种工作放到不同机器上。问题随之变成：提示词只计算一次，另一台机器怎样才能从正确的位置续写？

## 两个阶段需要不同的并行方式

从 Llama 4 Scout 转向 Kimi K2.5 时，团队既要适配每个 token 由多个专家共同处理的路由，也要改变缓存布局。Kimi 的多头潜在注意力（MLA）为每个位置保留压缩的 KV 表示和位置键。Kimi K2.7 Code 沿用了兼容架构，装入权重就完成了大部分适配，性能工作才得以集中在算子和批处理上。工程师指导智能体反复修改 GPU 内核并运行基准，另在预填充阶段交错处理不同请求，让上一段流水线开始处理下一条输入时，后一段仍能计算上一条输入。

在文中展示的分离配置下，预填充和解码各独占一台 8×H200。前者每四卡做张量并行，分成两级流水线（TP4/PP2），后者用八卡张量并行、单级流水线（TP8/PP1）。路由器可以和任一节点同机。输入很长时可以单独扩展预填充容量，输出很长时也可独立扩展解码。但两端的分片方式不同，发送方必须知道接收方把相应状态放在哪里。

## 接收方先报地址，发送方再交接首个 token

路由器给请求分配标识，将同一输入发往两端。预填充端开始处理提示词并采样首个输出 token。与此同时，解码端自己做分词，算出提示词要占多少页。在启动时，引擎已经为缓存页预分配显存并完成 RDMA 注册。解码端此时可以把各分片的目标页地址、有效 token 数和缓存布局发回预填充端，准备工作与模型计算得以重叠。

<a class="note-image-link" href="/assets/images/tech/infire/handoff.png" target="_blank" rel="noopener" aria-label="查看 Infire 交接时序原图"><img src="/assets/images/tech/infire/handoff.png" alt="路由器分发请求，解码端向预填充端报告目标位置，KV 缓存随后反向传输" loading="lazy"><span class="note-image-action">查看原图 ↗</span></a>

两条方向相反的箭头解释了这次交接。先返回的是目标页信息，随后传输的是提示词的 KV 状态。

请求标识把两端的工作配对。预填充端还会核对提示词长度、按顺序计算的 token ID 摘要和目标布局，避免将可读但含义错误的缓存交给解码端。核对通过后，Mooncake Transfer Engine 通过 RDMA 把数据从显存直写对端显存。成功回执带上首个输出 token 的 ID，预填充端释放本地页，解码端输出首个 token 并从第二个开始续写。如果一直收不到目标地址，已完成的缓存最多保留 300 秒。该实现只支持 FP8 缓存，服务间通信依赖私网隔离。

## 吞吐提升与用户等待时间各自量到了什么

Workers AI 在类似生产部署的隔离环境里，对 Kimi K2.7 Code 使用内部基准。在每台 8×H200、较高并发下，相比 SGLang 0.5.18，Infire 的预填充吞吐最高约高 44%，解码吞吐最高约高 14%。两组曲线横轴都是并发度，读者可以据此判断改善出现在哪段负载。两个峰值不能相加得出整次请求的加速比。

Cloudflare 还观察到，Workers AI 的生产流量切到分离服务后，p90 每 token 耗时降至约三分之一。这项观测衡量部署架构改变后的尾部表现。传输开销则取决于输入长度和链路利用率。作者以 BF16 为参照估算，8K token 的状态约 4.50 GB，256K 时约 144 GB。八条 400 Gb/s 链路同时跑满时，后者的理想传输时间也有 360 毫秒。Infire 实际使用的 FP8 将数据量和理想时间减半，网络争用仍会消耗解码开始前的时间。

## 一个跑得快的版本，还有多久能服务新模型

团队以 Apache 2.0 开放 Infire 作为参考实现，并决定新模型部署转向社区引擎。K2.5 到 K2.7 Code 可以复用架构，写作期间发布的 K3.1 Pro 却同时改变了注意力结构、参数规模和数据类型。即使智能体承担部分适配工作，人仍要审查、验证和监控每次变更。对需要多次模型调用和工具调用才能完成的任务，单个阶段的 token 吞吐也只解释一部分端到端等待时间。Infire 留下的工程经验是具体的：哪些阶段可以重叠，哪些状态必须核对，以及何时值得为一套拓扑长期承担适配成本。

Sven Sauleau，Cloudflare，2026 年 12 月 11 日。[Open-sourcing Infire: Lessons from building an inference engine in Rust](https://blog.cloudflare.com/open-sourcing-infire/)
