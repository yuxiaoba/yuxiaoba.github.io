---
id: strata-muse-glimmer15-sm86-2026-12
title: 2026年12月21日｜Strata 在 RTX 3090 上如何用一次验证生成多个 token
date: '2026-12-21'
lang: zh
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- inference-serving
summary: 同一块卡上，整数递推比代码生成快。每轮被接受的草稿长度和长提示的首 token 等待，解释了峰值之外的差别。
long_read: true
source_url: https://github.com/alesha-pro/Strata/tree/muse-glimmer15-sm86
translation_source: assistant
permalink: /tech/zh/strata-muse-glimmer15-sm86-2026-12/
published_at: '2026-12-21T08:37:50.701105+08:00'
updated_at: '2026-12-21T08:37:50.701105+08:00'
---
Strata 的 Ampere 分支把 Muse Glimmer 1.5 30B 的 INT4 目标模型和 DFlash-2 草稿模型放进一块 24 GB RTX 3090。作者报告的 317.49 tok/s 出现在一个整数递推问题上。要理解这个数字，可以从引擎每轮花多少时间、这一轮交付多少个 token 两头看。

## 一轮验证能推进多远

独立运行器读取并校验模型文件，在内存中重新排列矩阵。单卡目标模型使用 A8 路径和 FP32 累加。贪心生成时，助手先提出多个 token，目标模型验证候选，一轮可以推进多个位置。CUDA 13 发布构建的 195 份编译报告记录了零寄存器溢出读写；这个数字描述编译结果，真正交付的速度还取决于草稿与目标输出的吻合程度。

默认配置下，C++ 代码题每轮用 24.692 毫秒，平均接受 6.171 个 token，解码达 249.94 tok/s。递推题每轮用 24.966 毫秒，却能推进 7.926 个 token。两题的每轮耗时几乎相同，接受长度足以解释吞吐差距。正温度采样会切到目标模型串行解码，因此交互应用改变采样设置后也改变了执行路径。

## 首个 token 和最后一个 token

长上下文题要求从 9,216 个输入 token 中取回六个值。单卡正确给出全部六项，解码为 284.00 tok/s，但首个 token 要等 4.983 秒，整次生成用时 6.444 秒。对只需短答案的检索请求，从接收提示到开始输出的等待占了大头。计时包含设置和预填充，整次用时仍排除了首次装载权重。

## 多卡改变了数值路径

两卡、四卡改用混合精度，注意力输出投影和 MLP 下投影使用 BF16 输入。跨卡测试要求 PCIe 直接对等访问。默认配置与前版引擎逐拓扑比较，三个任务合计 16,051 个输出 token ID 全部一致；跨拓扑的归约顺序会变，这项回归检查只在各自拓扑内成立。四卡发布测试又遭遇间歇性渲染负载，同一表格里的速度变化很难单独归因于内核。

这组结果适合判断旧卡能否承担一个本地交互会话。每个表格单元是一轮完整生成，HTTP 服务一次处理一个请求。对共享服务而言，排队等待和批处理仍是另一个测量问题。

alesha-pro · Muse Glimmer 分支首次提交于 2026 年 12 月 19 日。  
[Strata · Muse Glimmer 1.5 30B on RTX 3090](https://github.com/alesha-pro/Strata/tree/muse-glimmer15-sm86)
