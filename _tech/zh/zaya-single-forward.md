---
id: zaya-single-forward
title: 2026年12月12日｜ZAYA 如何在一次前向中验证并起草下一段
date: '2026-12-12'
lang: zh
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- inference-serving
summary: 验证草稿后才开始起草下一段，会再读一遍权重和 KV。ZAYA1.5-8B-Diffusion 让同一套权重同时运行因果验证和带掩码的扩散起草。vLLM
  的工程难点是验证结果还未知时，就要为下一步准备可用候选。
translation_source: assistant-authored paired Chinese/English reading notes
permalink: /tech/zh/zaya-single-forward/
source_url: https://vllm.ai/blog/2026-12-10-zaya1.5-8b-diffusion
long_read: true
published_at: '2026-12-12T08:47:42.816593+08:00'
updated_at: '2026-12-12T08:47:42.816593+08:00'
---
验证草稿后才开始起草下一段，会再读一遍权重和 KV。ZAYA1.5-8B-Diffusion 让同一套权重同时运行因果验证和带掩码的扩散起草。vLLM 的工程难点是验证结果还未知时，就要为下一步准备可用候选。

## 为什么同时需要 8 行和 16 行

每步的八行因果输入包含一个已提交的锚点和七个旧草稿。另有十六行掩码位置，只看已确认前缀和其他掩码行，避开可能被拒的旧草稿。验证器决定接受长度并提交新 token 后，运行时从画布上取锚点之后对应的七个位置，作为下一轮草稿。不同接受长度只改变从哪里取七行，同一张画布覆盖了这些结果。

## 让相邻草稿相关，并只读一遍缓存

掩码位置并行产生，各自可能性高不保证连起来也合理。小型 Markov 头将前一个 token 的信息作为秩 256 的偏置加入当前位置，再顺次采样七个候选。注意力内核则让两种掩码的 24 行共享每层一次 KV 读取。在选定的智能体与推理提示上，单前向每步平均接受 3.2 个 token；双前向每步接受 5.4 个，但多一次完整前向。只比较每步接受数会漏算这次读取。

## 负载越高，额外计算越难隐藏

在一张 GB300 上，与同模型自回归解码相比，单请求吞吐为 2.2 倍，128 个请求时为 1.7 倍。另一个结果来自 EnterpriseOps-Gym 的 649 项多步工具任务：同样的 GB200 配置、同样的任务得分，完成整套评测快 3.1 倍。前一组随并发变化的结果描述服务吞吐，后一组描述特定任务集的完成时间，两者都需要保留各自的分母。

## 每次前向接受多少，比每步接受多少更接近成本

把双前向的 5.4 个 token 除以两次前向，每次实际是 2.7 个，低于单前向的 3.2 个。即便如此，哪条路径更快仍取决于硬件上并行工作能否填满。Blackwell 上至多 32 个请求时，两种掩码共享的注意力使用 FlashInfer 的 TensorRT-LLM 路径；超过后转到 FlashAttention 4，并按请求切分 KV，避免一个长请求拖慢整步。不同显卡使用不同后端，不能只从平均接受长度预测跨平台的吞吐曲线。

Zyphra and Inferact · 2026-12-10 · [ZAYA1.5-8B-Diffusion on vLLM: Drafting and Verifying in One Forward Pass](https://vllm.ai/blog/2026-12-10-zaya1.5-8b-diffusion)
