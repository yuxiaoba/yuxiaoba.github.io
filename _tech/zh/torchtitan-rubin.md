---
id: torchtitan-rubin
title: 2026年12月12日｜TorchTitan 的四倍吞吐来自哪两段改动
date: '2026-12-12'
lang: zh
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- systems-reliability
summary: Meta 与 NVIDIA 的报告把一个常被混读的比较拆成两段：先在 GB300 上改训练栈，再转到 Vera Rubin 上继续优化。研究对象是参照
  Muse Spark Open 设计的预训练负载，测量对象是单机架短时稳态吞吐。
translation_source: assistant-authored paired Chinese/English reading notes
permalink: /tech/zh/torchtitan-rubin/
source_url: https://pytorch.org/blog/meta-and-nvidia-accelerate-a-muse-spark-open-pretraining-workload-4x-on-vera-rubin-nvl72-with-torchtitan
long_read: true
published_at: '2026-12-12T08:47:42.816593+08:00'
updated_at: '2026-12-12T08:47:42.816593+08:00'
---
Meta 与 NVIDIA 的报告把一个常被混读的比较拆成两段：先在 GB300 上改训练栈，再转到 Vera Rubin 上继续优化。研究对象是参照 Muse Spark Open 设计的预训练负载，测量对象是单机架短时稳态吞吐。

## 专家通信与权重分片怎样配合

专家层将 token 发往持有相应权重的 GPU，再把输出收回。TorchTitan 将 FSDP2 分片、长序列的上下文并行与覆盖 64 张卡的专家并行放进同一配方。CuTe DSL 编写的融合内核在传输期间推进可执行的计算，并支持不丢弃 token 的专家分发。这样既能用整机架的显存，也能利用 NVLink 域内的带宽，但专家负载分布仍然决定最慢设备要做多少工作。

## 把状态移到主机内存后，关键路径怎样变化

通过 NVLink-C2C 卸载激活，让反向传播少做部分重算；优化器状态也可放到主机，使 816B 参数负载装入一个机架。收益取决于传输能否及时完成。长序列下注意力本身也占有相当多计算，报告的配方还包括支持变长序列的 FlashAttention 4。因此不能把系统结果归因于单个内核或单纯的低精度峰值。

<a class="note-image-link" href="/assets/images/tech/torchtitan-rubin/figure.png" target="_blank" rel="noopener" aria-label="查看原图"><img src="/assets/images/tech/torchtitan-rubin/figure.png" alt="三根柱依次是初始 GB300、优化后 GB300 和 Vera Rubin 的 MXFP8 训练吞吐。" loading="lazy"><span class="note-image-action">查看原图 ↗</span></a>

*三根柱依次是初始 GB300、优化后 GB300 和 Vera Rubin 的 MXFP8 训练吞吐。*

## 基线里的路由条件也变了

测量使用 64 GPU、32K 序列、每步约 210 万 token。相对初始 GB300 MXFP8 配方，在同代硬件上优化约翻倍，再到 Vera Rubin 后约再翻倍；BF16 的整体结果约为三倍。初始基线用学习得到的路由，优化版本使用强制均衡路由。因此图中的 MXFP8 四倍是给定配方的吞吐差，不是同一真实专家分布下的纯硬件代际差。短时稳态测量也未给出完整训练的收敛时间。

Meta, NVIDIA · PyTorch · 2026-12-10 · [Meta and NVIDIA Accelerate a Muse Spark Open Pretraining Workload 4× on Vera Rubin NVL72 with TorchTitan](https://pytorch.org/blog/meta-and-nvidia-accelerate-a-muse-spark-open-pretraining-workload-4x-on-vera-rubin-nvl72-with-torchtitan)
