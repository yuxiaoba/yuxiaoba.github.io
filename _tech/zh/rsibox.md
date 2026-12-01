---
id: rsibox
title: 2026年12月1日｜RSIBox 如何在热引擎里验证一次代码改动
date: '2026-12-01'
lang: zh
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- inference-serving
- self-improvement
summary: 一次 vLLM 调度器修改只涉及一行 Python，测试却要等待模型权重、内核配置和 CUDA 图重新就位。Hao AI Lab 把问题拆成两部分：哪些状态真的被这次编辑作废，以及要运行多大的测试才能决定是否值得继续。两者一起改变，才得到文中的
  95 倍单次检查加速。
translation_source: assistant
permalink: /tech/zh/rsibox/
long_read: true
source_url: https://haoailab.com/blogs/rsibox/
published_at: '2026-12-01T08:45:49.665116+08:00'
updated_at: '2026-12-01T08:45:49.665116+08:00'
---
一次 vLLM 调度器修改只涉及一行 Python，测试却要等待模型权重、内核配置和 CUDA 图重新就位。Hao AI Lab 把问题拆成两部分：哪些状态真的被这次编辑作废，以及要运行多大的测试才能决定是否值得继续。两者一起改变，才得到文中的 95 倍单次检查加速。

## 一行调度代码为什么要等近四分钟

作者在单张 GB200 上测 Nemotron 3.5 Super：内核调优约 73 秒，加载权重约 57 秒，捕获 CUDA 图约 40 秒，进程、设备与通信初始化约 30 秒。测试套件本身约 28 秒。一次检查合计 228 秒，其中约 200 秒花在恢复编辑根本没有改变的状态。对一段六小时优化轨迹的回放也显示，即使代码生成提速 30 倍，整个循环也只缩短约 6%。这把优化对象指向了测试等待时间。

<a class="note-image-link" href="/assets/images/tech/rsibox/overview.png" target="_blank" rel="noopener" aria-label="查看原图 ↗ 左侧比较冷启动与定向热检查，右侧比较达到同一优化目标的时间。"><img src="/assets/images/tech/rsibox/overview.png" alt="左侧比较冷启动与定向热检查，右侧比较达到同一优化目标的时间。" loading="lazy"><span class="note-image-action">查看原图 ↗</span></a>

*左侧比较冷启动与定向热检查，右侧比较达到同一优化目标的时间。*

## 沿着实际执行路径找出需要重载的最小部分

RSIBox 将权重、KV 池和通信组留在运行中的沙箱。简单的函数修改可以替换已有工作进程中的实现；如果修改深入 Triton 内核或已捕获的 CUDA 图，仅交换 Python 函数就会继续执行旧程序。此时需要使相应编译产物失效，并重建受影响的执行图。多卡时还要让各 rank 一起切换，才能让一次检查对应同一版程序。若改动涉及并行拓扑或不兼容的启动状态，系统在修改活跃状态之前就退回重启路径。

作者审计 vLLM 的既有改动，用 487 个代表性 PR 的分类估计可热更新范围，并对其中性能改动做更细的执行路径审计。这是设计重载边界的经验依据。判断一个具体补丁能否热换，仍要看它实际改变了什么。

## 热状态也要能够撤销

连续试验中，一次失败不能污染下一轮。可撤销的修改回到前一个版本；进程失效时，快照与保留在外部的 GPU 状态缩短恢复。训练案例还要恢复优化器等可变状态，确保候选从相同起点比较。团队在四个 B200 TP4 模型上将 RSIBox 与 NVIDIA Dynamo 的恢复机制组合，冷启动所需的分钟级时间与进程恢复后的秒级时间属于不同路径，不能把一次函数替换的耗时当成崩溃恢复耗时。

## 单次筛查与六小时优化分别快了多少

保留温热状态后，智能体先跑小批次的定向测试，让明显回退的候选早点退出。文首的 2.4 秒包含这项测试范围的变化；再加一次对照 log probability 的检查则为 4.8 秒。最终入选的改动在关闭 RSIBox 的冷启动环境复核。六小时 vLLM 搜索中，一次对照达到相同优化目标的时间缩短到原来的约 1/2.3。这才是反馈循环变快后对搜索结果的衡量：测试便宜让智能体有时间尝试更多改动，最终收益仍由独立运行决定。

Junda Chen, Yi Sun, Yuxuan Zhang, Yuanbo Yang, Junda Su, Will Lin, Hao Zhang · 2026-11-20 · [Towards Live-Editable LLM Infra for RSI](https://haoailab.com/blogs/rsibox/)
