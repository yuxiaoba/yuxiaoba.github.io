---
id: moeshift-ssd-streaming-moe-2026-12
title: 2026年12月21日｜MoEShift 如何让专家权重从 SSD 及时赶到 Metal
date: '2026-12-21'
lang: zh
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- inference-serving
summary: 在 24 GB M4 Pro 上，6,071-token 提示的生成速度为 37.94 tok/s。按需读取、分阶段分配和区分真实需求的缓存策略共同决定了内存口径。
long_read: true
source_url: https://github.com/davide-troiani/moeshift
translation_source: assistant
permalink: /tech/zh/moeshift-ssd-streaming-moe-2026-12/
published_at: '2026-12-21T08:37:50.701105+08:00'
updated_at: '2026-12-21T08:37:50.701105+08:00'
---
稀疏混合专家模型每次只用部分专家，在内存紧张的 Mac 上，运行时可以把其余权重留在 SSD。难点在下一层：路由器一旦选中还在盘上的专家，解码就可能等待读取。MoEShift 在 llama.cpp-omni 的提前调度基础上，把提示处理与逐 token 生成分别设计。

## 预测可以提前读，实际路由决定执行

运行时把量化后的专家权重整理成连续区域，提前读取可能用到的专家，尽量让 I/O 与当前层计算重叠。实际选中的专家如果缺失，运行时仍按需读取，保留原来的量化字节和路由选择。这样，预测错误的代价主要是额外 I/O 和等待。预取本身不能给专家赢得长期缓存位置，否则一连串错误预测会挤走真正反复使用的权重。

## 长提示和短步生成使用不同的空间

预填充时，一个微批中的多个 token 可能路由到同一专家，运行时按专家组织计算，使用共享权重缓冲区。切换到解码前，它等待未完成读取结束，清理失效映射，再使用较小的逐层窗口。默认 packed Qwen4 配置下，每层有 11 个近期槽位和 10 个保护槽位。真实请求命中或未命中都给专家记一次需求，历史分数每 32 次更新减半。频繁使用的专家因而可以跨过短期波动；单纯被预测会用到的专家没有这一票。

## 2.89 GB 是怎样测出来的

作者在同一台 24 GB M4 Pro 上使用相同的 Qwen4-35B-A3B IQ3_XXS GGUF。6,071-token 提示下，MoEShift 的预填充、解码分别为 739.42 和 37.94 tok/s，macOS 记录的推理进程生命周期峰值为 2.89 GB。Splash 的预填充几乎相同（738.79），解码为 28.55 tok/s，进程峰值为 11.17 GB。BigMoeOnEdge 在接近的 2.88 GB 下解码为 13.41 tok/s，放宽到 8.34 GB 后达到 26.47 tok/s。内存预算本身就能改变基线的速度。

83-token 短提示下，MoEShift 的预填充降至 64.68 tok/s，解码为 40.10 tok/s，峰值 2.79 GB。每个配置、每种提示顺序运行一次，均生成 512 token，温度为零，关闭思考，无提示缓存命中。MoEShift 关闭投机解码，Splash 使用自己的 DFlash2 草稿模型。进程峰值没有计入整机所有用途的内存；本地服务一次只执行一个请求。这些条件界定了哪个 Mac 交互场景能用到这组数字。

davide-troiani · 引擎对照表于 2026 年 12 月 19 日加入项目文档。  
[MoEShift](https://github.com/davide-troiani/moeshift)
