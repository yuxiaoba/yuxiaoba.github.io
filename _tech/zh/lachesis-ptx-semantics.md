---
date: '2026-12-17'
lang: zh
published: true
layout: article
maintenance: daily-research
translation_source: assistant-authored bilingual notes
id: lachesis-ptx-semantics
title: 2026年12月17日｜Lachesis 如何检验 GPU 内存模型是否承诺过多
source_type: tech
source_url: https://p-b-p-b.github.io/blog/2026/lachesis-part-1/
long_read: true
tags:
- systems-reliability
- inference-serving
summary: Lachesis 将同一段 PTX 交给三代 GPU 与 Lean 模型，检查内存顺序规则能否解释硬件实际行为。
permalink: /tech/zh/lachesis-ptx-semantics/
published_at: '2026-12-25T08:47:23.970889+08:00'
updated_at: '2026-12-25T08:47:23.970889+08:00'
---
一个 GPU 内核有时会返回错误数值，既不崩溃，也不报告越界。Lachesis 作者举的例子来自 FBGEMM：一组线程还在读取部分和，另一组已经覆盖了它，在该内核针对的形状上，约每 70 次调用有一次算错。这个问题已修复。它揭示了检验并发内核的困难：普通数值测试只会遇到一部分时序，而覆盖所有允许时序的证明，又依赖“允许”究竟如何定义。

## 在 PTX 层定义可证明的命题

CUDA、Triton 等上层代码最终会经过 PTX。作者选择在这一层用 Lean 表达执行语义，把访存是否有序、结果何时对其他执行单元可见写为可检查的规则。模型过于宽松会允许硬件实际上不会产生的行为，挡住本来可以成立的证明；模型承诺过强则更危险，证明可以完全正确，真实机器仍可能给出反例。补一条只对当前内核合适的规则，会把这个风险转移给之后复用该模型的所有证明。

<a class="note-image-link" href="/assets/images/tech/lachesis-ptx-semantics/figure.png" target="_blank" rel="noopener" aria-label="查看原图"><img src="/assets/images/tech/lachesis-ptx-semantics/figure.png" alt="同一段 PTX 分别在硬件和模型上执行，比较观测到的结果与模型允许的结果。" loading="lazy"><span class="note-image-action">查看原图 ↗</span></a>

*同一段 PTX 分别在硬件和模型上执行，比较观测到的结果与模型允许的结果。*

具体困难来自参与者变多。除了同一个线程块里的线程，还有不同块和负责异步搬运的 TMA。一次等待可以说明拷贝已完成，其他线程此前写入的数据是否也对接收者可见，则取决于作用域和对应的顺序保证。文章通过这些交接解释，为什么仅凭“都在同一 GPU 上”或“收到了完成信号”推断全部数据就绪，可能把模型写得比机器更强。

## 同一个小程序，分别交给硬件和模型

作者为手册含糊的顺序关系构造小型并发测试，在 A100、H200、B300 上反复运行，记录实际出现过的结果；同一段 PTX 交给形式模型搜索执行，Lean 检查模型给出的执行。比较的方向很重要：机器出现过、模型却禁止的结果，是对模型的直接挑战；机器在有限轮运行中没出现某个结果，不能据此证明它永远不会出现。报告还用配对对照帮助区分究竟是哪一条顺序关系起作用。

团队报告测试超过一千个。工具识别出的一处差异来自编译器把乘法和加法融合；这也指出 PTX 模型与最终执行代码之间仍有一层翻译。模型自身约 1,900 行 Lean，不含注释和证明。这个规模使读者可以沿着单条规则追到手册与测试，而不必把模型规模本身理解为正确性的证据。

## 第一篇文章交付了哪部分验证

团队报告在构建和测试模型时向内核和库项目报告了 26 个问题，另向 NVIDIA 提交了 13 份报告。两类数字分别计数，不能相加后当作已经独立确认的不同缺陷数。作者也概述了 Blackwell 上 FlashAttention-4 前向内核的证明目标，包括竞争、死锁和浮点误差边界；逐项证明的展开留在后续文章。第一篇已经给出了可单独评估的工程证据，即如何用三代硬件约束一套将被其他证明依赖的语义。

对于推理服务，这里值得带走的是两条可分别失效的链路：证明检查器能检验结论是否从形式规则推出，硬件测试能暴露规则与机器之间的分歧。升级 GPU 或改变编译路径时，后者仍有独立价值，即便原来的证明文件还能通过。

Bo Peng, Wenhao Chai, Zhifei Li · 2026-12-15 · [Lachesis: Proving GPU kernels in Lean (Part 1)](https://p-b-p-b.github.io/blog/2026/lachesis-part-1/)
