---
id: pytorch-torchtlx
title: 2026年12月2日｜TorchTLX 让编译器按融合后的代价选择 GPU 内核
date: '2026-12-02'
lang: zh
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- inference-serving
summary: 一个矩阵乘单测最快，放回模型计算图却可能落后：若它把结果写回显存，下一步又要完整读回，厂商库节省的计算时间可能抵不过额外搬运。TorchTLX 把架构专用的
  TLX 模板放进 TorchInductor 的候选集合，并让编译器有机会比较相邻操作一起执行的代价。
translation_source: assistant
permalink: /tech/zh/pytorch-torchtlx/
long_read: true
source_url: https://pytorch.org/blog/torchtlx/
published_at: '2026-12-02T08:46:35.365429+08:00'
updated_at: '2026-12-02T08:46:35.365429+08:00'
---
一个矩阵乘单测最快，放回模型计算图却可能落后：若它把结果写回显存，下一步又要完整读回，厂商库节省的计算时间可能抵不过额外搬运。TorchTLX 把架构专用的 TLX 模板放进 TorchInductor 的候选集合，并让编译器有机会比较相邻操作一起执行的代价。

Meta Contributors: Daohang Shi, Hongtao Yu, Doris Xiang, Lei Wang, Peng Chen, Marvin Fan, Jason Lu, Alexey Loginov · AMD Contributors: Nithin Meganathan, Bangtian Liu, Ivan Butygin, Stanley Winata, Lei Zhang · 2026-12-01 · [TorchTLX](https://pytorch.org/blog/torchtlx/)

## 模板何时进入候选集

在 allow 模式下，编译器先按架构、数据类型、布局、对齐与形状筛选，合格的 GEMM 或 FlexAttention 模板再同 ATen 厂商库及常规 Triton 实现竞争。图捕获沿用原流程。比如 Hopper 上的短查询反向注意力模板可以在每个 batch/head 对应的 CTA 中合算多组梯度，少读一次 K/V。这个机会来自特定查询尺寸与架构，不能仅凭操作名启用。

<a class="note-image-link" href="/assets/images/tech/pytorch-torchtlx/pytorch-torchtlx.png" target="_blank" rel="noopener" aria-label="沿三栏对照编译阶段、已有 Inductor 接口与 TorchTLX 增加的模板和融合逻辑。"><img src="/assets/images/tech/pytorch-torchtlx/pytorch-torchtlx.png" alt="沿三栏对照编译阶段、已有 Inductor 接口与 TorchTLX 增加的模板和融合逻辑。" loading="lazy"><span class="note-image-action">查看原图 ↗</span></a>

*沿三栏对照编译阶段、已有 Inductor 接口与 TorchTLX 增加的模板和融合逻辑。*

## 融合改变何时取数

编译器掌握使用关系，模板掌握设备流水线。MI350x 上，若收尾运算的某个输入不依赖矩阵乘累加器，就可以提前在流水线排空前预取，让全局读延迟与剩余计算重叠。反过来，若一个中间张量在融合组外仍要读取，专用异步写回路径却不能把它正确物化，编译器就要拒绝融合。两条规则共同说明，融合既是调度问题，也是值的生命周期问题。

## 为何裸 GEMM 与融合 GEMM 用不同门槛

未融合 GEMM 会在热缓存条件下复测领先的 TLX 与厂商库，至少快 3% 才选 TLX，减少接近持平时的误判。融合候选则和未融合的整段操作比较。MI300x 的 DCN 示例里，K=256 时选用融合模板将相对速度从 1.00 提高到 1.33；若把裸 GEMM 的门槛一概套上去，K=512 的融合收益会从 1.47 倍降到 1.05 倍。TLX.ops 解决内核在给定形状上如何跑，TorchTLX 进一步决定特定计算图是否该调用它，两份报告对应不同工程决策。

## 一个中间张量的两次 12 MiB 搬运

双 LayerNorm 示例中，残差与第一层归一化输出的和，在第二次行规约前后都会用到。如果编译器只融合相邻的逐元素运算，这个中间张量仍要落回 HBM。TorchTLX 允许它留在一个 CTA 的共享内存中，经过规约和同步后再读出。H100 的示例分别省下 12 MiB 写入和 12 MiB 读取，内核时间从 48.6 降到 36.5 微秒。编译器保留原实现与这种候选竞争，因而这一例子也给出了检验准则：检查中间值是否真的免于离片，而不只统计融合后少了几个内核。
