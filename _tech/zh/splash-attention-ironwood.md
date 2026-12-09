---
id: splash-attention-ironwood
title: 2026年12月9日｜从显存复制到片上融合：Ironwood 上的 Splash Attention
date: '2026-12-09'
lang: zh
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- inference-serving
summary: Xprof 揭示切片和布局的代价，20 个配置上默认与调优后的几何平均速度分别为定制 kernel 的 0.98 和 1.15 倍。
permalink: /tech/zh/splash-attention-ironwood/
translation_source: assistant
source_url: https://developers.googleblog.com/optimizing-splash-attention-with-jax-and-xla-on-ironwood-tpu-v7x/
long_read: true
published_at: '2026-12-09T08:42:43.454740+08:00'
updated_at: '2026-12-09T08:42:43.454740+08:00'
---
同一颗 Ironwood TPU 上，同样是因果注意力前向，最初的 JAX 实现耗时 8,196 微秒，定制 Splash kernel 只需 2,954 微秒。Google 团队沿着 Xprof 轨迹追查这个差距，发现数学上只是“取一个块”的语句，在设备上竟产生了写回显存再读出的中间张量。五轮修改之后，JAX 版本降至 2,691 微秒。这个案例中，哪一行代码放在循环边界的哪一侧，会改变数据实际经过哪一级存储。

## 一次逻辑切片，为什么会引出两次内存访问

Splash 将 Q、K、V 分块，跳过掩码完全遮住的块。每处理一个有效块，就更新行最大值、归一化分母和输出累积值，无须把整张分数矩阵写到高带宽内存（HBM）。Google 选择一个对布局敏感的单芯片配置：batch 为 1，Q 与 KV 序列均长 4,096，块长 1,024，128 个注意力头，QK 和 V 的头维度分别为 192 与 128。这些维度和 256×256 矩阵单元的原生分块并不贴合。

最初，K、V 在外循环取块，Q 的切片也位于判断掩码的条件分支之外。真正消费这些块的矩阵乘在内循环、条件分支之内。XLA 没能跨过边界融合切片，导致块先被读出、写入新的 HBM 临时张量，再被矩阵乘读一遍。团队把切片下沉到乘法之前，并修改 XLA 对入口布局约束的传播。此后 DMA 可以直接从块的起始地址把数据搬进片上 VMEM。耗时仅这一步就从 8,196 降至 4,090 微秒。这项结果包含编译器修改，单独挪动 Python 语句未必能取得相同收益。

## 乘法相同，物理布局决定是否还要转置

第二个瓶颈出现在注意力概率乘 V 的结果上。默认布局让头维度在内存中连续，编译器为每一块都安排了一次跨通道重排，Xprof 里 XLU 单元因此格外忙。把物理连续维改成 query 维度后，逻辑张量和计算式没有变化，矩阵乘却可以采用无须这一步转置的生成路径，延迟降至 3,565 微秒。这里改变的是物理排列，不能把它理解为交换注意力公式中的轴。

接下来，开发者明确指定融合边界，用窗口约束确定每次进入 VMEM 的数据量，再增加异步缓冲深度，让后续窗口的 DMA 与当前窗口的计算重叠。更多缓冲需要更多片上空间，窗口和缓冲必须配合调整。在这一个配置上，相对定制 kernel 的速度从 0.83 倍先升到 0.86 倍、再到 0.91 倍。

## 超过基线的最后一步来自少算一次 QK

原先的融合安排为得到行最大值和概率重复计算了 QK。团队改写在线 softmax 的递推，先用处理当前块前的参考值缩放 logits，保留数值回退保护，再在融合之外重排缩放。一个融合遍历就能给出概率、行最大值与行和。因果对角线以下完全有效的块另走免掩码路径；移出轻量缩放量后，片上驻留压力下降，缓冲深度可提高到五。三项修改合在一起，把该配置从 3,263 降到 2,691 微秒，比定制实现快 1.10 倍。

## 换形状之后，调参前后是两个结论

在另外覆盖不同 batch、序列长度、头数与头维度的 20 个因果配置中，作者报告默认设置相对定制 kernel 的几何平均速度为 0.98 倍，针对形状选择缓冲与窗口后为 1.15 倍。这组数据说明，高级语言可以保留矩阵运算表达，同时把布局与数据搬运暴露给开发者。它也量出了代价：单个形状上找到的窗口和缓冲并不能直接代表全组结果，测量对象是 Ironwood 上的前向注意力，服务中的 KV 管理、批调度与端到端延迟还要另算。

<a class="note-image-link" href="/assets/images/tech/splash-attention-ironwood/benchmark.png" target="_blank" rel="noopener" aria-label="比较各形状的默认与调优结果，横跨基准线的柱子对应不同的相对优势。 · 查看原图 ↗"><img src="/assets/images/tech/splash-attention-ironwood/benchmark.png" alt="比较各形状的默认与调优结果，横跨基准线的柱子对应不同的相对优势。" loading="lazy"><span class="note-image-action">查看原图 ↗</span></a>

*比较各形状的默认与调优结果，横跨基准线的柱子对应不同的相对优势。*

Google · 2026-12-08 · [Optimizing Splash Attention with JAX and XLA on Ironwood (TPU v7x)](https://developers.googleblog.com/optimizing-splash-attention-with-jax-and-xla-on-ironwood-tpu-v7x/)
