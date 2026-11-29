---
id: llmasm-qwen3
title: 2026年11月29日｜24 KB 内核怎样运行 Qwen3，解码加速又来自哪里
date: '2026-11-29'
lang: zh
published: true
layout: article
maintenance: daily-research
source_type: tech
long_read: true
source_url: https://github.com/alesha-pro/llm.asm/tree/main/02-baremetal-os
tags:
- inference-serving
summary: llm.asm 让同一套汇编推理代码分别运行在 Linux 和自有内核上。三方对照把算子收益与更换运行环境后的增益拆开来看。
translation_source: assistant
permalink: /tech/zh/llmasm-qwen3/
published_at: '2026-11-29T08:34:24.832672+08:00'
updated_at: '2026-11-29T08:34:24.832672+08:00'
---
Qwen3-0.6B 的量化权重约占 614 MiB，而 Alexey Fateev 的 llm.asm 只用 24,252 字节就装下了可启动内核。两个数字衡量的是不同资源：内核文件包含启动、设备和推理代码，加载器另行带入模型，运行时还要为 KV 缓存和计算分配内存。这个实验最有解释力的对照，来自作者保留的 Linux 版汇编程序。两种环境共享核心算子，因此可以看出，有多少解码优势在换掉操作系统之前就已出现。

## 从加载权重到第一个 token

Multiboot 加载器把内核和模型模块送入客体内存。内核切换到 64 位模式，建立 2 MiB 大页的恒等映射，直接引用模型所在的物理地址，省去将权重再复制到另一块缓冲区的开销。它从可用内存中划出约 449 MiB，供 KV 缓存和临时计算共用；随后通过本地 APIC 唤醒其他核，将量化矩阵乘和分组查询注意力的计算分给它们。键盘、VGA 和串口已足够支撑本地对话。

“就绪”与“可以开始读答案”之间还有一次预填充。在 AMD EPYC 7642 的 16 vCPU KVM 实验中，内核就绪耗时 84.88 毫秒，处理 34 个输入 token 的预填充耗时 211.89 毫秒，从启动到首个 token 共 312.87 毫秒。这个差距对于短会话很重要，即使启动成本压到百毫秒以内，模型仍要读完输入才能开始回答。

<a class="note-image-link" href="/assets/images/tech/llmasm-qwen3/baremetal-vga.png" target="_blank" rel="noopener" aria-label="查看 llm.asm 控制台原图"><img src="/assets/images/tech/llmasm-qwen3/baremetal-vga.png" alt="控制台列出 16 个在线核、649 MiB 模型、449 MiB 工作区，并分别报告预填充、解码和启动时间" loading="lazy"><span class="note-image-action">查看原图 ↗</span></a>

图中是另一轮使用 649 MiB 权重的运行。控制台分别给出内核就绪的 84.89 毫秒和启动至首 token 的 304.80 毫秒，读启动数字时应先看终点。

## 三个运行时怎样拆解解码收益

项目在同一台 EPYC 7642 上比较 CPU 版 llama.cpp、Linux 汇编程序，以及 KVM 中运行自有内核的汇编程序。使用 Qwen3-0.6B、Q8_0 权重、34 个输入 token 和 64 个生成 token。以下选取根目录对照表的两个线程数，单位为每秒解码 token 数。

| 线程数 | llama.cpp（CPU） | Linux 汇编 | 裸机内核（KVM） |
| ---: | ---: | ---: | ---: |
| 4 | 51.08 | 69.24 | 78.89 |
| 16 | 103.03 | 121.86 | 134.94 |

四线程下，从 51.08 到 69.24 的提升已发生在 Linux 上。这条汇编路径对权重和激活使用 INT8 点积，以 F16C 转换块缩放因子，还按注意力头连续布置 KV 缓存。迁到自有内核后，四线程又从 69.24 提高到 78.89。作者将额外收益归因于大页减少了遍历页表的开销；两条路径同时更换了内存映射与核间同步方式，因此这组对照只能量出运行环境的合计差异。

预填充与解码的并行度也不相同。Phase 2 的扩核表里，从 16 增至 24 个 vCPU，预填充从 160.46 升到 190.67 token/s，解码却从 134.94 略降至 133.07 token/s。对于这个模型和这条短输入，最快读完提示词的核数与最快逐个生成 token 的核数并不相同。

## 多轮对话保存什么，验证覆盖到哪里

每轮结束，内核会把回复结束标记也写入 KV 缓存，并记住已处理的位置。下一轮只预填充新增内容。默认上下文为 2,048 个 token；若已用位置、新提示和预留的 64 个 token 之和达到上限，控制台会报告缓存已满并重置。长对话接近边界时，用户因而可能失去前文，即使每个单轮请求都能正常生成。

项目用五条提示检查裸机路径与 Linux 汇编路径的输入 token、生成 token 和输出字节是否一致，样例包含俄文 UTF-8、算术题与思考模式。这项检查能捕捉移植中的分词、并行计算或输出编码偏差。性能表测的是单会话本地解码，并未给出多用户排队延迟；它回答的是一台 CPU 客体能以多快的速度运行交互模型。[Phase 2 实现与验证](https://github.com/alesha-pro/llm.asm/blob/9389c88db493ead23452df29b2c9be21594065ce/02-baremetal-os/README.md) · [同机三方对照](https://github.com/alesha-pro/llm.asm/blob/9389c88db493ead23452df29b2c9be21594065ce/README.md#head-to-head-cpu-decode-benchmark-llmasm-vs-llamacpp-qwen3-06b-q8_0)
