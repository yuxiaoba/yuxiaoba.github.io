---
id: google-ironwood-moe-training
title: 2026年12月2日｜Ironwood 扩到 8,192 芯片后，规约通信为何露出来
date: '2026-12-02'
lang: zh
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- systems-reliability
summary: 用更多芯片跑相同训练任务，最容易忽略的变量是每个设备还能分到多少样本。Google 的 DeepSeek-V3 671B 基准固定模型、数据、全局批量和目标验证损失。每批
  16,384 条、每条 4,096 token，首次评测达到指定损失就停止。文中 1.70 分钟是最终配置在 8,192 芯片上达到这个目标的时间，并非从头预训练完整模型的耗时。
translation_source: assistant
permalink: /tech/zh/google-ironwood-moe-training/
long_read: true
source_url: https://developers.googleblog.com/benchmarking-moe-training-on-ironwood-part-1-scaling-to-8k-chips/
published_at: '2026-12-02T08:46:35.365429+08:00'
updated_at: '2026-12-02T08:46:35.365429+08:00'
---
用更多芯片跑相同训练任务，最容易忽略的变量是每个设备还能分到多少样本。Google 的 DeepSeek-V3 671B 基准固定模型、数据、全局批量和目标验证损失。每批 16,384 条、每条 4,096 token，首次评测达到指定损失就停止。文中 1.70 分钟是最终配置在 8,192 芯片上达到这个目标的时间，并非从头预训练完整模型的耗时。

Ran Ran, Vaibhav Singh, Matt Davidow, Nuojin Cheng, Shuning Jin, Suraj Kolla, Zhengxian He, Daniel Mandragona, Shuwen Fang · 2026-11-30 · [Benchmarking MoE Training on Ironwood, Part 1: Scaling to 8K Chips](https://developers.googleblog.com/benchmarking-moe-training-on-ironwood-part-1-scaling-to-8k-chips/)

## 把专家通信留在小组内

整片 Ironwood 在一个 ICI 域中通信。仅用 FSDP 时，每个设备要收集大量专家权重，本地 token 又过于分散。MaxText 配方沿大轴分片权重，另设较小的专家并行组。组内先 all-gather token，各设备只执行本地负责的专家，再 reduce-scatter 将结果送回。传输体积不会因某个专家特别热门而膨胀。将一层的 token 分成块后，每次只需容纳一块中间激活，编译器也有机会让一块的通信与另一块的专家计算重叠。

## FP8 加速的不只是矩阵乘

把权重和 token 在 all-gather 之前量化，跨 ICI 传送的字节数也减半；路由器保留 FP32，权重梯度的 reduce-scatter 保留 BF16。作者在 512 芯片、每设备批量 1、专家并行 16 的消融中发现，FP8 收益约三分之二来自量化集合通信。这个比例描述的是通信受限的配置。到了不同分片或批量，矩阵乘时间占比变化，不能沿用同样的收益拆分。

## 两条扩展曲线的分母

到 2,048 芯片时，梯度累积已减到一次。继续加设备并维持全局批量，只能把每设备批量从 4 减到 2，再减到 1；用于隐藏 reduce-scatter 的计算随之缩短。本篇详述的 FSDP + EP 路径在 2,048 芯片上达到每芯片每秒 3,736 token、42.8% EMFU，到 8,192 芯片的扩展效率为 66%。报告开头的最终配置在 2,048 芯片达到 56% EMFU，从 2,048 到 8,192 的收敛扩展效率为 74%，还使用了另一条批量拆分调度路径。将 56% 归给本篇单独的 FSDP + EP 配方，会高估这里已解释的优化。

<a class="note-image-link" href="/assets/images/tech/google-ironwood-moe-training/google-ironwood-moe-training.png" target="_blank" rel="noopener" aria-label="随着芯片数增加，每设备批量、梯度累积与并行网格也发生变化。"><img src="/assets/images/tech/google-ironwood-moe-training/google-ironwood-moe-training.png" alt="随着芯片数增加，每设备批量、梯度累积与并行网格也发生变化。" loading="lazy"><span class="note-image-action">查看原图 ↗</span></a>

*随着芯片数增加，每设备批量、梯度累积与并行网格也发生变化。*

## 首次迭代的 55 秒算进哪一段

在 8,192 芯片上，早期配置第一步约用 55 秒，稳态一步约 4 秒，大部分额外时间耗在等待第一批数据。原流水线先按主机分文件，再打乱顺序，导致部分主机读取并不需要的文件。团队把数据从 2,048 份重分为 16,384 份，让每台主机只读本地设备所需分片，并在正式计时前编译训练与评测程序，各用合成数据运行一次。真实训练与评测数据仍在计时开始后才读取。这项调整改变的是准备开销和首批 I/O，理解短时收敛基准时，和稳态每秒 token 一样重要。
