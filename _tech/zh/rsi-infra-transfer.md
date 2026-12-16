---
id: rsi-infra-transfer
title: 2026年12月16日｜小模型上找到的优化，怎样验证能否迁到多机
date: '2026-12-16'
lang: zh
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- self-improvement
- inference-serving
summary: 让智能体在较小设备预算上搜索框架优化，难处在于：小规模运行无法暴露原本不存在的瓶颈。ResearchBoost 把「直接搬过去能省多少」和「到了大规模再改能省多少」分开测量，再为后者设计纯
  CPU 试验环境。
translation_source: assistant-authored paired Chinese/English reading notes
long_read: true
source_url: https://ai4ai-for-anything.github.io/blog/transfer-law/
permalink: /tech/zh/rsi-infra-transfer/
published_at: '2026-12-16T08:48:36.747319+08:00'
updated_at: '2026-12-16T08:48:36.747319+08:00'
---
让智能体在较小设备预算上搜索框架优化，难处在于：小规模运行无法暴露原本不存在的瓶颈。ResearchBoost 把「直接搬过去能省多少」和「到了大规模再改能省多少」分开测量，再为后者设计纯 CPU 试验环境。

## 直接迁移要与目标规模的再优化分开

作者在 H200 上先让智能体充分优化小配置，再把相同方案移到大配置，最后解除限制继续搜索。四类负载包括 RL 训推、低并发解码、高并发推理和 128K SFT。改变形状后，针对小矩阵优化的 kernel 不再处在原来的工作区间；跨机 all-reduce、专家放置和优化器卸载则可能是新增瓶颈。同属低并发解码的案例，35B 上达到 2.55 倍的优化移至 122B 后只剩 1.26 倍，在目标规模继续搜索才到 1.85 倍。这里应区分迁走了多少优化项、节省多少毫秒，以及最终加速比，三者分母不同。

<a class="note-image-link" href="/assets/images/tech/rsi-infra-transfer/figure.png" target="_blank" rel="noopener" aria-label="三组柱分别代表小规模优化、直接迁移和目标规模再优化，加速比以各自基线计。"><img src="/assets/images/tech/rsi-infra-transfer/figure.png" alt="三组柱分别代表小规模优化、直接迁移和目标规模再优化，加速比以各自基线计。" loading="lazy"><span class="note-image-action">查看原图 ↗</span></a>

*三组柱分别代表小规模优化、直接迁移和目标规模再优化，加速比以各自基线计。*

## 让框架真的运行，只替换昂贵操作

作者先在 H200 上测量特定形状、数据类型、步幅和分支的算子，记录多卡通信以及驱动的显存开销。集合通信取每轮最慢 rank，再对多轮结果取中位数。CPU 容器随后执行原版 SGLang 或 Megatron 的控制代码，保留张量形状、分支和同步依赖，在算子边界用标定时间代替实际计算。与只看一张理论峰值表相比，这条路径能测出框架改动是否增加了一次同步、改变了资源分配次序。未标定情形会阻断评估，工作量对账和提交树哈希使最终测试对应同一份候选代码。

## 用真机决定模拟中的收益能否兑现

BS128、16 卡基线的步时模拟误差为 0.90%。更重要的是，智能体只在 CPU 环境看到分项测量，交出的补丁随后上真卡复核。16 卡推理中，分层通信配合 EP8 将耗时从 36.1 降至 24.7 毫秒；128K SFT 的一个方案把每步 115.7 秒降至 40.2 秒，但该方案的模拟时间是 36.35 秒，偏差约 9.6%。基线拟合准确与改动后的绝对时间准确是两个检验。文中的 Forge-v2 扩展使用保留瓶颈比例的缩小设置，在单机或双机上终验。它支持进一步考察调度机制，千卡部署的实际收益仍需对应规模的数据。

ResearchBoost · Xu Huang · 作者公开介绍于 2026-12-16（上海） · [Transfer Laws & CPU Emulation for RSI-Infra](https://ai4ai-for-anything.github.io/blog/transfer-law/)
