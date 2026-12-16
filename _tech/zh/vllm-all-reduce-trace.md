---
id: vllm-all-reduce-trace
title: 2026年12月16日｜为什么 vLLM 的 All-Reduce 看起来慢了 30 倍
date: '2026-12-16'
lang: zh
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- observability
- inference-serving
summary: 在单节点八张 MI355X 上运行 gpt-oss-120b，TP8 的 trace 把大量 prefill 时间记在 QuickReduce 上。真正有诊断力的细节在各个
  rank 的时间线上：先进入 collective 的 rank 在里面停留数毫秒，最后到达的 rank 只用了 0.17 毫秒。同一笔传输为何有这么不同的耗时？
translation_source: assistant-authored paired Chinese/English reading notes
long_read: true
source_url: https://vllm.ai/blog/2026-12-15-when-the-trace-blamed-all-reduce
permalink: /tech/zh/vllm-all-reduce-trace/
published_at: '2026-12-16T08:48:36.747319+08:00'
updated_at: '2026-12-16T08:48:36.747319+08:00'
---
在单节点八张 MI355X 上运行 gpt-oss-120b，TP8 的 trace 把大量 prefill 时间记在 QuickReduce 上。真正有诊断力的细节在各个 rank 的时间线上：先进入 collective 的 rank 在里面停留数毫秒，最后到达的 rank 只用了 0.17 毫秒。同一笔传输为何有这么不同的耗时？

## 给数据搬运算一笔账

AMD 团队先从 4,096-token 的 prefill 块推算两遍 BF16 通信流量，约 39 MB。按 150–240 GB/s 的带宽估算，搬运约需 0.16–0.26 毫秒。这个估算只涵盖传输；trace 的范围却从调用开始计到返回，包含等待其他 rank。实测到达时间相差 7.81 毫秒。较早到达者多出来的时间首先需要到它们的上游去找，继续优化链路带宽很难消除这个量级的差距。

<a class="note-image-link" href="/assets/images/tech/vllm-all-reduce-trace/figure.png" target="_blank" rel="noopener" aria-label="左侧各 rank 的阻塞时长差异，远超右侧按传输量推算的时间区间。"><img src="/assets/images/tech/vllm-all-reduce-trace/figure.png" alt="左侧各 rank 的阻塞时长差异，远超右侧按传输量推算的时间区间。" loading="lazy"><span class="note-image-action">查看原图 ↗</span></a>

*左侧各 rank 的阻塞时长差异，远超右侧按传输量推算的时间区间。*

## 沿着最晚到达的 rank 回到主机

部分形状已经被 HIP graph 捕获，另一些则回退到 eager，要求 CPU 逐个提交更长的内核序列。主机争用打断提交链时，八张 GPU 的时间线上能看到 130–160 毫秒的空白。重回 GPU 执行后，阻塞 collective 把到达时间差集中显现在一个醒目的计时范围内。作者对相关路径换用 AITER 内核，并扩大 graph 捕获和编译覆盖的形状。重新采样之后，真正占用设备计算时间的 W4A8 grouped MoE GEMM 才浮现出来。

## 第二次剖析改变了优化目标

GEMM 在 decode 和 prefill 所见的形状不同。团队按服务形状重调参数，又发现随着张量并行度上升，每张卡上的收缩维度变短：TP4 为 720，TP8 为 360。为 MX 尺度调整布局带来的 padding 此时可能抵消读数便利。在 28 个 TP4/TP8 设置中，普通步幅布局赢了 23 个；decode 密集的部分配置中，重排布局慢达 19%。最终的选择同时控制权重加载和内核参数，防止两边各自采用不同布局。

## 端到端数字归属于整组修改

作者扫描两种请求形状、四种并行度和七档并发。此前公布的基线能匹配其中 32 组，最终栈在可比的 decode 密集组和 prefill 密集组上的几何平均吞吐分别为原来的 1.63 倍和 1.48 倍。这里叠加了主机提交、graph 覆盖和 GEMM 优化。单看最终吞吐无法反推出某一个 collective 的收益；逐 rank 时间戳、传输量和二次剖析才说明优化为何转向。

AMD Team · 2026-12-15 · [When the Trace Blamed All-Reduce: Checking a Profiler Against Physical Bounds in vLLM](https://vllm.ai/blog/2026-12-15-when-the-trace-blamed-all-reduce)
