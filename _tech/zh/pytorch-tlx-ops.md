---
id: pytorch-tlx-ops
title: 2026年12月2日｜TLX.ops 怎样用真实矩阵形状发现内核回退
date: '2026-12-02'
lang: zh
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- inference-serving
summary: 同一个 GEMM 在峰值算力相近的设备上可能遇到完全不同的瓶颈。有的输出矩阵太小，连一轮计算单元都填不满；有的规约维很长，计算虽多却集中在少数线程块。TLX.ops
  用一组来自实际工作负载的形状来维护内核，使优化目标可以随应用变化而更新。
translation_source: assistant
permalink: /tech/zh/pytorch-tlx-ops/
long_read: true
source_url: https://pytorch.org/blog/tlx-ops-bridging-kernel-research-and-real-world-performance/
published_at: '2026-12-02T08:46:35.365429+08:00'
updated_at: '2026-12-02T08:46:35.365429+08:00'
---
同一个 GEMM 在峰值算力相近的设备上可能遇到完全不同的瓶颈。有的输出矩阵太小，连一轮计算单元都填不满；有的规约维很长，计算虽多却集中在少数线程块。TLX.ops 用一组来自实际工作负载的形状来维护内核，使优化目标可以随应用变化而更新。

Meta Contributors: Daohang Shi, Hongtao Yu, Lei Wang, Peng Chen, Nicholas Riasanovsky, Oleksandr Stashuk, Puyan Lotfi, Corbin Robeck, Wenyuan Chi, Alexey Loginov · AMD Contributors: Ivan Butygin, Bangtian Liu, Zhewen Yu, Aditya Kankariya, Nithin Meganathan, Stanley Winata, Shucai Xiao, Lei Zhang · 2026-12-01 · [TLX.ops: Bridging Kernel Research and Real-World Performance](https://pytorch.org/blog/tlx-ops-bridging-kernel-research-and-real-world-performance/)

## 让形状清单约束优化

清单同时用于检查数值正确性、性能与编译时间。Blackwell 的 422 个 BF16 GEMM 形状中，38% 按 128×128 分块后的输出块数少于 SM 数，其中多数的 K 至少为十万。此时只优化每个块的乘加速度，很难用上空闲的 SM。Split-K 把规约维分给多个工作项，各自写 FP32 部分结果，再由第二个内核归并。它以工作区及一次额外读写换并行度，短规约或输出块已经够多时，这笔交换就可能不划算。

## 不同架构在何处重叠工作

Blackwell 把累加器放进 TMEM，以双缓冲让下一块的矩阵乘与上一块的收尾写回重叠。具体配置还要看累加器是否放得下两份。MI350x 则把数据移动、LDS 缓冲和矩阵运算分阶段调度；遇到奇数个 K 步时，可以让成对的流水段照常运行，最后单独处理剩余一步。MI300x 的实现更多依赖寄存器直接加载与编译器调度。复用的是同一套形状和正确性要求，内核内部对齐的是各设备实际可用的存储层次与同步机制。

<a class="note-image-link" href="/assets/images/tech/pytorch-tlx-ops/pytorch-tlx-ops.png" target="_blank" rel="noopener" aria-label="Blackwell GEMM 的数据路径将输入载入、矩阵乘与收尾写回分给不同流水阶段。"><img src="/assets/images/tech/pytorch-tlx-ops/pytorch-tlx-ops.png" alt="Blackwell GEMM 的数据路径将输入载入、矩阵乘与收尾写回分给不同流水阶段。" loading="lazy"><span class="note-image-action">查看原图 ↗</span></a>

*Blackwell GEMM 的数据路径将输入载入、矩阵乘与收尾写回分给不同流水阶段。*

## 读懂厂商库对照

在展示的 GEMM 上，TLX.ops 相对 cuBLAS 或 hipBLASLt 的最高速度比分别为 Blackwell 1.15、Hopper 1.22、MI350x 1.40、MI300x 1.24。最高值对应一个实测形状，工作负载整体应查看逐形状比值的几何平均，同时注意真实流量中各形状出现的频次。文章最值得保留的是从空闲计算单元或写回阻塞追到具体形状、再用同一输入检查回退的过程；这一证据比跨设备比较各自峰值更能指导内核维护。

## 归一化也要按下游读取方式选布局

文章还展示了一个不受矩阵乘算力主导的算子。Blackwell 上的 LayerNorm 先以 FP32 计算行均值和方差，在适用形状下直接把结果量化为下游 GEMM 所需的 FP8 数据与缩放因子。对于 32×32 的数据块，一次最大值规约即可产生两种方向所需的缩放布局。这样省去先写一份 BF16 中间结果、再读回做量化的往返。8192×384 的示例耗时 6.461 微秒，对照 Quack 为 8.653 微秒。这个收益来自算子边界处的数据复用，与前面 Split-K 增加并行度的原因不同。
