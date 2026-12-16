---
id: hyperloom-radeon
title: 2026年12月16日｜Hyperloom 如何验证一次无人值守的推理优化
date: '2026-12-16'
lang: zh
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- coding-agents
- inference-serving
summary: 在 Ryzen AI Max+ 395 上把吞吐从每秒 111.4 token 提到 304.4，可能是服务参数调得好，也可能是新内核写得好。AMD
  的 Hyperloom 会话留下了一个能拆开这两项贡献的实验：保留改好的框架和参数，只换回原始内核，再测整机。
translation_source: assistant-authored paired Chinese/English reading notes
long_read: true
source_url: https://rocm.blogs.amd.com/software-tools-optimization/hyperloom-radeon/README.html
permalink: /tech/zh/hyperloom-radeon/
published_at: '2026-12-16T08:48:36.747319+08:00'
updated_at: '2026-12-16T08:48:36.747319+08:00'
---
在 Ryzen AI Max+ 395 上把吞吐从每秒 111.4 token 提到 304.4，可能是服务参数调得好，也可能是新内核写得好。AMD 的 Hyperloom 会话留下了一个能拆开这两项贡献的实验：保留改好的框架和参数，只换回原始内核，再测整机。

## 从目标服务器上测出优化空间

每次会话先测原始 vLLM，然后尝试相近配置的历史方案，再用 TraceLens 检查各内核耗时与计算、带宽上限的距离。缺少设备峰值资料时，系统先在本机标定。编排智能体安排实验，协调端实际运行基准，评审角色参与保留或回退决定。待选改动可以是批处理、注意力后端、KV 或权重精度，也可以是服务源码补丁。KernelForge 进一步改写热点 GPU 代码。一个局部 kernel 测得更快，还要经过完整服务的吞吐与质量检查才能留下。

<a class="note-image-link" href="/assets/images/tech/hyperloom-radeon/figure.png" target="_blank" rel="noopener" aria-label="每轮以整机复测决定保留或回退，有剩余预算和优化空间才进入下一轮。"><img src="/assets/images/tech/hyperloom-radeon/figure.png" alt="每轮以整机复测决定保留或回退，有剩余预算和优化空间才进入下一轮。" loading="lazy"><span class="note-image-action">查看原图 ↗</span></a>

*每轮以整机复测决定保留或回退，有剩余预算和优化空间才进入下一轮。*

## 一次会话怎样跨过两轮瓶颈

在 Qwen3.5-35B-A3B-GPTQ-Int4 案例中，第一轮启用两个草稿 token 的 MTP 并量化草稿 LM head，阶段吞吐达到 190.2 tok/s。重写 int4 fused-MoE 和 GDN 解码内核后达到 275.4。此时还有时间和测得的优化空间，第二轮继续改草稿模型、专家分发与较窄的 W4A16 GEMM。最终用三轮交错 A/B 独立比较原版与累积改动，得到 111.4 对 304.4 tok/s。阶段数字与复测数字各有独立基线，不能简单把百分比相加。

## 用换回原内核的对照解释结果

保留框架改动、换回原内核时，系统仍有 195.7 tok/s；同一消融对照中启用重写内核为 304.6 tok/s，相对增加 55.6%。这说明框架与内核两层都贡献了收益，也说明不能把最终的 2.73 倍全归给代码生成。AMD 在四种设备、12 项负载上分别安排 20 小时无人值守搜索，15 并发吞吐为原来的 1.12–2.73 倍，中位 1.63 倍。单用户速度是另一个指标，最小收益只有 1.03 倍。不同负载下选中的精度、后端和内核组合各异，复用某次会话的配方仍需在目标设备上重测。

Mehdi Saeedi, Chaojun Hou, Mark Wevers, Zhenyu Gu, Emad Barsoum · 2026-12-15 · [Hyperloom on AMD Radeon GPUs and Ryzen AI Max](https://rocm.blogs.amd.com/software-tools-optimization/hyperloom-radeon/README.html)
