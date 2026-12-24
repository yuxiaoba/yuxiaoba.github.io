---
id: kernelbench-mega-audits
title: 2026年12月24日｜KernelBench 的 64 倍解码成绩是如何验收的
date: '2026-12-24'
lang: zh
published: true
layout: article
maintenance: daily-research
translation_source: assistant
tags:
- coding-agents
- inference-serving
summary: KernelBench 的 Mega 项目让智能体在单张 RTX PRO 6000 上优化 W4A16 Kimi 线性解码。公布的 64.22 倍是
  Opus 5.6 相对该项目 PyTorch 基线的成绩。榜单值得看的地方，是哪些执行可以计入成绩，以及同一系统为何丢弃看起来更快的读数。
source_type: tech
long_read: true
source_url: https://kernelbench.com/mega
permalink: /tech/zh/kernelbench-mega-audits/
published_at: '2026-12-24T08:56:42.147583+08:00'
updated_at: '2026-12-24T08:56:42.147583+08:00'
---
KernelBench 的 Mega 项目让智能体在单张 RTX PRO 6000 上优化 W4A16 Kimi 线性解码。公布的 64.22 倍是 Opus 5.6 相对该项目 PyTorch 基线的成绩。榜单值得看的地方，是哪些执行可以计入成绩，以及同一系统为何丢弃看起来更快的读数。

## 先决定什么算一次有效计时

榜单要求在空闲 GPU 上顺序重测，再结合内核源代码和轨迹做逐次审计。未通过的运行仍可在模型页看到，但不计入排名。作者发布结果时给了一个例子：一次运行看似快到 108 倍，检查发现共享 GPU 上的争用使基线变慢，遂丢弃这次比较。只记录候选的时延而不记录对照环境，就无法区分改进与基线退化。

## 预测错了，输出还必须一样

据评测者记录，候选尝试把常用非专家权重留在 L2，并在启动时比较不同 2 MiB 页的放置，减少缓存集合冲突。另一个分支提前搬运预测会用到的专家权重。预测只能影响数据是否及时到达，不能决定应该计算哪个专家。评测者描述了一次用纯噪声替换预测权重的检查：2,400 次运行的输出逐位不变。这个测试针对预测路径的正确性，无法替代对所有输入形状的证明。

## 为什么不同榜单的数字不能横读

Mega 项目按完整解码相对基线的倍数计分；原生 CUDA 项目按任务采用硬件上限占比或几何平均毫秒数，且限制使用高层 DSL。Sonnet 5.6 在三个原生 CUDA 项目均通过，却没有在这些项目上超过其 5.5 版本。模型页同时披露搜索预算不设上限。读者可以据此判断在给定设备上找到了怎样的实现，而不能用最佳单元格直接预测同样费用、同样时限下的成功率。

Elliot Arledge · 2026-12-23（成绩公告） · <a href="https://kernelbench.com/mega">KernelBench Leaderboard — Audited GPU Kernel &amp; CUDA Benchmark</a>
