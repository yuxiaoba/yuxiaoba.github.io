---
id: gcpu-resident-agents
title: 2026年12月14日｜GCPU 把编码智能体的工具回合留在 GPU 上
date: '2026-12-14'
lang: zh
published: true
layout: article
maintenance: daily-research
source_type: tech
long_read: true
source_url: https://github.com/Generated-Computers/GCPU
tags:
- coding-agents
- inference-serving
summary: GCPU 让调度、推理和轻量工具共用一张常驻 CUDA 图。单卡 A100 测试显示首 token 更早到达，持续生成时的尾部间隔和需要宿主执行的工具仍影响体验。
translation_source: assistant
permalink: /tech/zh/gcpu-resident-agents/
published_at: '2026-12-14T08:35:24.747463+08:00'
updated_at: '2026-12-14T08:35:24.747463+08:00'
---
编码智能体读完一个文件、改完一行代码，经常只需要一小段工具结果就能继续推理。常见系统却把这样一个回合拆给推理服务器、宿主编排进程和容器。Generated Computers 的 GCPU 把模型、调度器和轻量工具的工作区放在同一块 GPU 上。在一张 A100 上跑 Llama-3.1-8B、16 个并发用户时，团队测得首 token 的中位延迟从 vLLM 的 193 毫秒降至 80 毫秒，两边的总吞吐都是 1,127 tok/s。用户更早看到第一个字，节点每秒生成的总量可以完全相同。

## 一张只启动一次的 CUDA 图

宿主进程先装载权重，构建并启动一张持续运行的 CUDA 图。图里的调度内核挑选下一批智能体，模型沿用 vLLM 的计算内核。遇到工具调用时，图中的运行时 agentd 读取调用、核对策略，在该智能体的显存工作区执行支持的 shell、Git、Python 或 SQLite 操作。结果就绪后，会话用保留的 KV 缓存继续，只需处理新增内容。长对话不用为了读一段工具输出而重新跨进程传递历史。

本机客户端通过共享内存提交请求，远端客户端可以用单边 RDMA 把请求写入 GPU 可读的内存。常驻图接管后，启动进程可以暂停。这个边界决定了“零 CPU”的含义：在 64 个并发用户的 RDMA 服务测试中，GCPU 以 2,471 tok/s 运行，服务端 CPU 用量为 0.00 核；vLLM 为 2,417 tok/s、1.49 核。需要真正的宿主进程或网络的调用仍可交给受限的宿主工作进程，纯 GPU 模式会拒绝这些调用。

<a class="note-image-link" href="/assets/images/tech/gcpu-resident-agents/gcpu.png" target="_blank" rel="noopener" aria-label="客户端、GPU 内常驻的调度与工具循环，以及下方负责启动和特殊工具调用的宿主组件"><img src="/assets/images/tech/gcpu-resident-agents/gcpu.png" alt="客户端、GPU 内常驻的调度与工具循环，以及下方负责启动和特殊工具调用的宿主组件" loading="lazy"><span class="note-image-action">查看原图 ↗</span></a>

*沿图中绿色箭头看一个回合：GPU 选择智能体，模型生成工具调用，工作区执行后把结果送回；右侧分别保留对话 KV 和文件状态。*

## 更早开始下一轮，也会拉长部分 token 间隔

在同一张 A100-SXM4-80GB 上，并发从 4 提到 64 时，GCPU 的首 token 中位延迟由 74 增至 257 毫秒，vLLM 由 92 增至 491 毫秒。多轮恢复的测试更贴近工具回合：GCPU 等待 37.5 毫秒，vLLM 等待 58.0 毫秒，总吞吐分别为 295.2 和 294.4 tok/s。保留会话状态、让调度更早开始预填充，改变了用户在哪一段时间等待。

同一策略也会挤占运行中请求的解码时间。16 并发时，两边相邻 token 间隔的中位数相同，第 95 百分位却分别为 38 和 13 毫秒。只看首 token，就会漏掉开始输出后偶尔卡顿的代价。项目在四种模型的普通解码测试中报告吞吐与 vLLM 大致相差 1%；首 token 的收益不能直接当作每个后续 token 的加速倍数。

## 写时复制改变了尝试补丁的成本

GPU 工作区可以派生分支。新分支先共享原文件，发生修改时才记录差异。这样，智能体可以从同一份工作区尝试多个补丁，各自做检查，并丢弃未采用的分支。项目把一次工作区 fork 的耗时列为约 15 微秒。更有代表性的是整项操作：在包含 500 个文件、总大小 3.9 MiB 的仓库上，128 个分支分别完成派生、改动、验证和生成差异，共耗时 0.33 秒。宿主对照用文件树复制与 bwrap 隔离，耗时 24.36 秒，其中复制占 5.54 秒。这个实验测的是现成候选的处理成本，不能据此推算模型想出正确补丁的概率。

工具的粒度影响收益。1,000 个隔离的搜索、变换与检查回合，GPU 工作区合计用时 0.72 秒，宿主 bwrap 为 93.96 秒。换成 100 个完整的 Python 与 SQLite 加密作业，每次都要创建环境、交换密钥、传入数据、执行、取回结果并清理。单 GPU 执行槽依次完成耗时 12.77 秒，对照的非加密宿主作业为 12.03 秒。省下一次沙箱启动的收益，在另一种工作单元中就可能不再主导总耗时。

## 哪些工作能留在卡上

该设计最适合反复操作同一份状态的短回合。大型多线程原生构建、需要外部网络的工具，以及依赖未移植原生扩展的 Python 作业，仍受宿主执行能力约束。若一次任务的大部分时间都花在这些步骤上，评估时应沿实际工具序列计算宿主往返与执行耗时。项目的加密模式把解密放在 GPU 内，硬件机密虚拟机的验证仍列在项目路线图上。部署选型既要看调用覆盖面，也要区分软件实现的隔离与已验证的硬件保证。

Generated Computers；Arip Asadulaev 于 2026 年 12 月 12 日公开介绍该项目。[GCPU 项目与实测数据](https://github.com/Generated-Computers/GCPU)
