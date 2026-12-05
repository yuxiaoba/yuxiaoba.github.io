---
id: vllm-qwen4-35b-a3b-day0
title: 2026年12月5日｜Qwen4 在 vLLM 上的长上下文、解码开销与训练一致性
date: '2026-12-05'
lang: zh
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- inference-serving
summary: vLLM 拆解百万 token 的缓存预算、短解码步中的内核启动成本，并测量 rollout 与训练侧概率位级一致的吞吐代价。
translation_source: assistant-authored Chinese and English
source_url: https://vllm.ai/blog/2026-12-04-qwen4-35b-a3b
long_read: true
permalink: /tech/zh/vllm-qwen4-35b-a3b-day0/
published_at: '2026-12-05T08:47:57.606929+08:00'
updated_at: '2026-12-05T08:47:57.606929+08:00'
---
[Qwen4-35B-A3B on vLLM: Day-0 Support](https://vllm.ai/blog/2026-12-04-qwen4-35b-a3b)  
vLLM Team and Inferact · 2026-12-04

## 百万 token 上下文怎样装入单卡

Qwen4-35B-A3B 每个 token 激活约 30 亿参数，但部署还要容纳稀疏专家、N-gram 表、多 token 预测模块和长上下文的状态。vLLM 对这几类数据采取不同放置方式。40 层由 10 个重复块组成，每块包括三层 Gated DeltaNet 和一层稀疏注意力。前者随序列更新固定大小的状态，后者为历史 token 保留 KV。索引器按四个 token 一组打分，每次查询选取前 512 组及当前不完整组。稀疏访问减少每步读出的历史条目；保存这些条目所需的空间则由缓存格式和层数共同决定。

在 NVIDIA 方案中，模型按训练时支持的 NVFP4 保存 KV。官方给出的百万 token KV 占用约 8 GiB，对照是 40 层全部使用 BF16 全注意力的 80 GiB，这组数字只计 KV。在 FP8 检查点中，单是 N-gram 表就占 20.5 GB；每个 token 却只需查询其中几行。vLLM 把整张表放在锁页主存，在上一层计算时用另一条流取回所需行。少量稀疏访问换来的是整张表不再常驻显存；主模型和固定状态仍要另作预算。

## 每步四毫秒时，提交内核也会占掉一段时间

在 B300 上运行单请求时，主模型验证四个位置，MTP 提出三个草稿 token，一步约四毫秒。此时采样掩码、CPU 发起工作及小内核之间的空隙都变得明显。vLLM 将后续 MTP 草稿步一起录入 CUDA 图重放，把 top-k/top-p 掩码工作分给多个 SM。对于有依赖的内核，后继计算必须等前驱产出数据，但装入自己的权重和准备元数据可以先做。

门控残差路径给出了具体例子。向上投影可先装载权重，再等待向下投影的结果；随后的路由矩阵乘也可以提前预取权重。程序化依赖启动（PDL）把等待点移到真正消费前驱结果的位置。SPEED-Bench 提示、FP8 权重、温度 1.0、top-p 0.95、top-k 20 的单 B300 实验中，每个请求的输出速率从单并发 514 token/s 变为四并发 336 token/s，P50 首 token 时间由 46 毫秒变为 62 毫秒。514 描述单请求生成速度，四并发的每请求指标才显示负载增加后的变化。

## 同一条轨迹在训练侧得到相同的概率吗？

强化学习另有一个约束：生成轨迹时记录的对数概率必须能在训练侧重算。开发团队在 GB200 上保留 NVFP4 KV、FP8 索引、三步 MTP、前缀缓存与 CUDA 图，启用批次不变性，让 vLLM 与 Megatron-LM 的 mLite 路径对齐。关闭该设置的对照中，4,096 个生成 token 有 4,005 个对数概率出现位级差异。启用后，八张 GB200 上十个 DAPO 训练步骤中，核对的 682,536 项没有一次位级不匹配。两个口径的分母不同，这里验证的是相应运行中数值对齐的情况。

单卡吞吐对照采用 BF16 权重并只切换批次不变性。在 512 输入、2,048 输出、并发 32 的 rollout 负载中，吞吐从 6,821 变为 6,322 token/s，保留 92.7%；并发 64 时保留 89.2%。无缓存的 8K 输入、1K 输出、并发 32 时只保留 79.4%。这些实测把一致性的代价落在具体请求形状上。长上下文容量、交互速度以及训练重算的一致性，各自使用不同的硬件、精度与负载口径。
