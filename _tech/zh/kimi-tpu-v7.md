---
id: kimi-tpu-v7
title: 2026年12月20日｜Kimi 在 TPU 上做稀疏注意力，先交换计数再决定读哪些 token
date: '2026-12-20'
lang: zh
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- inference-serving
summary: Inferact 用精确分布式选择、前缀放置和不同并行配置，分别改善单用户交互速度与高并发吞吐。
translation_source: assistant-authored Chinese and English
permalink: /tech/zh/kimi-tpu-v7/
long_read: true
source_url: https://inferact.ai/news/scaling-kimi-k3-1-pro-agentic-serving-on-tpu
published_at: '2026-12-20T08:39:29.798896+08:00'
updated_at: '2026-12-20T08:39:29.798896+08:00'
---
## 把跨芯片排序改成寻找一个阈值

Kimi-K3.1-Pro 的 24 个 Gated DSA 层要从最长一百万 token 的潜空间 KV 缓存中，为每个查询选出得分最高的 2,048 个位置。解码时 KV 分散在多个 rank，各自的局部名次不足以确定全局结果。GPU 上常见的候选收集或直方图算法利用 scatter 和共享内存原子加，TPU TensorCore 缺少这两项操作。逐层切到另一个计算单元又会增加搬运成本。

Inferact 将分数映成保序的 32 位键，从高位开始分桶。每个 rank 只数本地各桶元素，再交换计数；所有 rank 得到同一份全局累计数，因此能独立选中包含第 2,048 名的桶，下一轮继续细分。DCP16 下，第一轮把桶集中在阈值通常所在的指数范围，一次分辨 10 位，后面四轮解决余下 22 位。阈值落在范围外的行退回普通基数选择，仍保持精确。

<a class="note-image-link" href="/assets/images/tech/kimi-tpu-v7/method.png" target="_blank" rel="noopener" aria-label="两种基数选择方法解析 32 位键所需的交换轮数 · 查看原图 ↗"><img src="/assets/images/tech/kimi-tpu-v7/method.png" alt="两种基数选择方法解析 32 位键所需的交换轮数" loading="lazy"><span class="note-image-action">查看原图 ↗</span></a>

*上排每轮分辨四位；下排先缩小指数范围，命中时五轮即可确定阈值。*

向量单元一次 32 位加法更新四个 8 位计数器，矩阵单元计算累计数。各 rank 在同一个大内核内用远程 DMA 写入对端双缓冲槽位，省去每轮单独发起集合通信。常见路径的交换次数从八次减至五次，每次约 5–6 微秒。这里节省的是每层每行查找阈值的固定开销，随后注意力仍需读取被选中的 KV。

## 解码组之间也会互相淘汰前缀

解耦服务把一个解码切片分成两个注意力数据并行组。原先从 prefill 端传入 KV 时，分配器取最老的空闲块，可能正好覆盖另一组刚缓存的前缀。协调器改为优先选另一组没有持有的块。配合分组和提示传输改动，本地命中的提示 token 比例从 31% 升到 75%，从 prefill 切片加载的 KV token 减少 64%。这组数据衡量的是减少搬运，不能全归功于稀疏选择内核。

## 把两种服务工作点放回各自的配置

AgentX 上，16 芯片聚合配置以并发 1 测得 P90 交互速度 471.7 tok/s/user。80 芯片配置使用一个 prefill 和三个 decode 服务，并发 260 时达到每芯片每秒 17,330.7 个总 token，P90 交互速度为 122.5 tok/s/user。将这些配置连成吞吐与交互性的曲线，才能在同一交互速度比较成本。作者采用外部每芯片小时价格，TPU v7 为 1.21 美元，GB200 为 1.86 美元，在双方可达到的重叠区间得到 1.9–2.6 倍的每美元 token 数。测试使用规定的草稿接受长度，突发流量、结构化输出以及线上缓存卸载仍待生产部署检验。

Inferact TPU Team · 2026-12-18 · [Kimi-K3.1-Pro on TPU v7: Scaling Agentic Serving to 80 Chips](https://inferact.ai/news/scaling-kimi-k3-1-pro-agentic-serving-on-tpu)
