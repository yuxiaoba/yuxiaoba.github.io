---
id: inkling-metal-decode
title: 2026年12月14日｜Inkling 的 Metal 解码为何卡在第 9 个块
date: '2026-12-14'
lang: zh
published: true
layout: article
maintenance: daily-research
source_type: tech
long_read: true
source_url: https://www.yuggupta.com/blog/inkling-metal
tags:
- inference-serving
- observability
summary: 在 M4 Pro 上，消除 LoRA 重复几乎没有改变速度。逐张量追踪找到一次 CPU 回退，按隐藏状态复用归一化又缩短了短改写的实际等待。
translation_source: assistant
permalink: /tech/zh/inkling-metal-decode/
published_at: '2026-12-14T08:35:24.747463+08:00'
updated_at: '2026-12-14T08:35:24.747463+08:00'
---
Inkling 2 Mini 的 LoRA 适配器把同一份输入投影按 128 个专家重复存储。Yug Gupta 在一台 24 GB M4 Pro 上做短消息改写，先把重复权重合并到每层一份，跳过两个全零块。适配器变小了，解码却从原版的 5.04 tok/s 变成 4.99 tok/s。真正解释等待时间的线索来自执行轨迹：每生成一个 token，第 9 个块都有一次必须等 CPU 完成的专家投影。

## 文件的量化标签掩盖了单个张量的格式

模型文件标为 IQ1_S，但第 9 块的专家下投影权重实际使用 NVFP4。每个 token 选中八个专家，每个专家要把 1,152 维激活投回 2,304 个隐藏通道。运行时执行带专家索引的矩阵乘法，llama.cpp b12649 的 Metal 后端没有覆盖这个算子与格式的组合，于是把计算分给 CPU。追踪中出现的 182.25 MiB 是容纳全部 128 个专家权重的 CPU 缓冲区；一个 token 只使用其中八个专家，不能把缓冲区容量算作每次传输的数据量。

<a class="note-image-link" href="/assets/images/tech/inkling-metal-decode/inkling.png" target="_blank" rel="noopener" aria-label="上方的专家投影落在 CPU，下方由 Metal 内核执行；两行右侧标出全图的分段数"><img src="/assets/images/tech/inkling-metal-decode/inkling.png" alt="上方的专家投影落在 CPU，下方由 Metal 内核执行；两行右侧标出全图的分段数" loading="lazy"><span class="note-image-action">查看原图 ↗</span></a>

*读上面一行，GPU 要等 CPU 做完专家投影才能继续。下面一行把该投影留在 Metal，整个执行图从八段减到两段。*

新路径先检查形状、步幅与 SIMD 支持，再把输出行、专家路由、token 映射到 Metal 线程组。128 个线程分成四个 SIMD 组，每组算一行。八个专家合计需要 4,608 个线程组。每个线程解包一个字节得到两个四位权重，与对应激活相乘后以 FP32 累加。这里有一个会静默算错的细节：在每组 16 个权重里，GGUF 将位置 0 和 8 打在同一字节，接着是 1 和 9。若按相邻两列取激活，仍然能算出看似合理的点积。作者用解码后的检查点权重做 FP64 点积，对照采样行。

改动后 CPU 缓冲区消失，整个图从八段变成两段。单测中新内核用时 127 微秒，MLX 的 FP16 gather 只用 63 微秒。这里服务器获得收益的原因很具体：它原来走的是一次会阻塞后续 GPU 运算的 CPU 路径。

## 两个查询可以共享状态，各自决定权重

Inkling 的深度注意力让当前层读取先前层的隐藏状态。两个查询即便对早期状态给出不同分数，打分之前所需的归一化结果也可能相同。Gupta 改了建图逻辑，让同一状态的消费者引用同一个 RMSNorm 节点。读取相同状态集合的查询也能复用拼接好的张量。共享以图张量为键，每个新 token 仍会计算当步的新值。

对单 token、单查询的解码路径，softmax 概率只供后续加权求和使用。把两步融合后，概率可留在 SIMD 通道里，省去一次中间张量的写回和读出。作者在同一可执行文件中只切换这组深度注意力优化，中位解码速度从 7.77 升至 12.17 tok/s。六次完整短改写的输出文本均一致，中位完成时间从 4.12 秒降到 3.71 秒。用户少等了 410 毫秒，提示处理和推理仍占回复时间的一部分。

## 哪个数字对应哪次实验

标题中的约 2.4 倍来自原版和完整改版的定长解码测试。两者均使用 IQ1_S 基座、FP16 LoRA、4,096 token 上下文，每次只处理一个请求，预热后对三个提示各跑两次，每次贪心生成 48 个 token。原版中位数为 5.04 tok/s，改版为 12.17 tok/s。两组测量并非同时进行，供电与后台负载有变化；后续一次电池供电测试为 7.06 tok/s。六组定长输出中有四组逐 token 相同，这与上面六次深度优化开关实验是两组独立对照。

后续微调把八个幅值打包进一个整数，在三组交替测量中，单独的投影耗时再降 4%–9%，442,368 个采样输出逐位相同。12.17 tok/s 的结果早于这次改动。作者还试了 DFlash 2 投机解码，利用草稿 token 路由到相同专家的机会共享读取，将短改写中位耗时从 5.06 秒压到 4.87 秒；同组普通解码只用 4.82 秒。这些结果解释了本地短改写应看哪些指标：轨迹揭示等待位置，定长解码衡量热路径，而用户看到的是包含提示处理和验证在内的一次完整回复。

Yug Gupta，2026 年 12 月 11 日发表，12 月 12 日更新。[How I got Inkling 2 Mini to decode 2.4× faster on my Mac](https://www.yuggupta.com/blog/inkling-metal)
