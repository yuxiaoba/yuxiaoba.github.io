---
id: muse-spark-hopper
title: 2026年12月9日｜Hopper 上的 Muse Spark：四倍吞吐来自哪些改动
date: '2026-12-09'
lang: zh
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- inference-serving
summary: 长上下文缓存、序列并行和投机解码如何共同改变多轮 OpenHands 的吞吐与用户速度。
permalink: /tech/zh/muse-spark-hopper/
translation_source: assistant
source_url: https://www.paradigm.xyz/writing/muse-spark-open-kernel-challenge-conclusion
long_read: true
published_at: '2026-12-09T08:42:43.454740+08:00'
updated_at: '2026-12-09T08:42:43.454740+08:00'
---
在 8 张 H200 上，Muse Spark Open 的一次前向传播原本要启动约 1,600 个 kernel。但 Paradigm 对完整服务负载做 profiling 后发现，单卡赛道的五个计算问题合计只占基线约一半执行时间。即便把这些计算耗时全部抹掉，整体也只能大约翻倍。四周挑战赛最后测得的约四倍吞吐提升，来自参赛者同时改变了长上下文的存放方式、GPU 的分工和请求的调度。

## 先找出是哪一种缓存先满

Muse Spark Open 是 816B 参数的 MoE 模型，每个 token 激活 42B 参数。62 层中，46 层只看最近 2,048 个 token，16 层看完整上下文。比赛使用的编码 Agent 提示可以超过 7 万 token。长会话继续增长时，全注意力层需要保留越来越多的历史，而滑窗层的历史长度有上限。

每张 H200 有 141 GB 显存，放下权重、激活与运行时缓冲后，可用于 KV 的约为 30 GB。沿用针对 288 GB Blackwell 调整的默认配置，约七成预算落到滑窗池。于是长会话可能因全注意力池耗尽而被挤出，即使另一池还有空间。按 Hopper 的实际容量调整两池比例后，更多完整会话能够驻留，并为并行执行和专家均衡留出工作空间。另一个浪费在显存之外：单 token 页有利于共享精确前缀，但写回主存时，连续目标地址也会触发大量微小的 PCIe 复制。参赛方案保留逻辑页粒度，只在传输时把相邻页合并。

## 让 prefill 的通信和正在生成的请求同时向前走

基线把注意力头拆到八张卡上，却让每卡在 prefill 时持有完整提示，因此归一化、路由和池化会重复执行。将序列按 token 切开能消除这部分重复，但直接实现可能多出一轮拷贝和同步。参赛者让路由后的 token 和专家输出直接写到相邻 GPU 的内存，并在后续切片仍在传输时对先到的切片执行投影。收益取决于计算能否覆盖传输等待。

对交互用户而言，还有一个发生在批次之间的停顿。长 prefill 会挡住已在生成的请求；混合批次能把解码穿插进 prefill 的多个 chunk，但基线在这种组合下会退出 DFlash2 投机解码。接通两条路径后，已有会话可以继续验证草稿 token。与此同时，持久化 Hopper W4A16 专家 kernel 和 QK 归一化、RoPE、SwiGLU 等融合将每次前向的 kernel 启动数大致减半，减少中间激活往返显存的次数。报告归纳的是若干领先方案共同采用的做法，各项没有独立的四倍收益。

## 如何读 32 并发的成绩

在同一台 8×H200 节点的多轮 OpenHands 负载上，相对未经修改的 SGLang v0.5.23，32 用户时每 GPU 总吞吐从约 12,700 上升至超过 50,000 token/s；每用户速度从 28 升到约 80 token/s。前者统计服务处理的总 token，后者描述用户生成体验，不能直接按并发数互相换算。只有一个用户时，报告的每用户速度从 234 到约 500 token/s。官方曲线另列已进入 SGLang 的优化，读图时要分清上游进展与参赛方案的最好成绩。

<a class="note-image-link" href="/assets/images/tech/muse-spark-hopper/benchmark.png" target="_blank" rel="noopener" aria-label="已进入 SGLang 的改动在不同并发下带来不同的用户速度。 · 查看原图 ↗"><img src="/assets/images/tech/muse-spark-hopper/benchmark.png" alt="已进入 SGLang 的改动在不同并发下带来不同的用户速度。" loading="lazy"><span class="note-image-action">查看原图 ↗</span></a>

*已进入 SGLang 的改动在不同并发下带来不同的用户速度。*

## 正确性规则也会改变可用的优化

单卡比赛用数值容差判断输出。随着自动化搜索反复提交，主办方发现能通过容差检查的近似实现，其模型质量仍需要额外评测。到了完整服务赛道，主办方要求改动无损，临时保持榜单私有，并与维护者一起审阅领先补丁。于是衡量优化的单位从一段可单独计时的代码，变成能在给定模型、硬件和多轮流量上保持行为的服务路径。比赛收益的适用条件也随之明确：改变模型的滑窗比例、GPU 容量或并发分布，最先耗尽的资源都可能改变。

Paradigm · 2026-12-07 · [Muse Spark Open Kernel Challenge: Conclusion](https://www.paradigm.xyz/writing/muse-spark-open-kernel-challenge-conclusion)
