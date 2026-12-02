---
id: lmsys-amazon-ergo-day0
title: 2026年12月2日｜Ergo 的百万上下文怎样留出专家计算空间
date: '2026-12-02'
lang: zh
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- inference-serving
summary: Ergo 每个 token 激活约 550 亿参数，完整模型有 1.1 万亿参数。多轮编码任务带来的压力有两种：历史代码和工具输出占用持续增长的
  KV，稀疏前馈层又要求设备把每个 token 送到正确的专家。SGLang 团队给出的部署数据，可以把这两笔成本分开看。
translation_source: assistant
permalink: /tech/zh/lmsys-amazon-ergo-day0/
long_read: true
source_url: https://www.lmsys.org/blog/2026-12-01-amazon-ergo
published_at: '2026-12-02T08:46:35.365429+08:00'
updated_at: '2026-12-02T08:46:35.365429+08:00'
---
Ergo 每个 token 激活约 550 亿参数，完整模型有 1.1 万亿参数。多轮编码任务带来的压力有两种：历史代码和工具输出占用持续增长的 KV，稀疏前馈层又要求设备把每个 token 送到正确的专家。SGLang 团队给出的部署数据，可以把这两笔成本分开看。

SGLang & Miles Team, Amazon FMR, NVIDIA · 2026-12-01 · [SGLang and Miles Add Day-0 Support for Amazon Ergo](https://www.lmsys.org/blog/2026-12-01-amazon-ergo)

## 两种注意力，两种回收时机

64 层中有 48 层只看最近 512 个位置，其余 16 层看完整序列。若统一按全局长度分配，已经滑出窗口的数据会挤占新请求的位置。SGLang 为两类层分别维护 KV 池，局部页过窗就释放，全局页跟随序列增长。按报告的 FP8 配置，百万 token 序列的全局层约用 32 GiB，局部层再加约 48 MiB。统一前缀树让两池都能复用系统提示、工具定义和仓库上下文。四次 DeepSWE 运行在 8 张 GB300 上产生 39,553 个请求，前缀命中率达到 99.04%–99.08%；共享前缀较少的流量不会自然获得这一命中率。

## 专家归一化决定融合顺序

每层从 256 个路由专家中选八个，并加入共享专家的输出。各路有自己的输出 RMSNorm，若先合并再归一化，就会改变计算结果。Blackwell 上的融合路径在同一内核内完成分发、ReLU² 专家的低精度分组矩阵乘、专家归一化和合并。低并发的另一条路径让每个 rank 只计算本地专家并在本地合计，最后将共享专家与路由专家的部分和合进一次 all-reduce。这里决定路径的是并行布局和并发，单看专家数选不出最快配置。

## 吞吐、缓存命中与训练曲线各测一件事

在 MXFP4 权重和 FP8 KV 下，AgentX 编码轨迹的峰值为 Vera Rubin 每 GPU 每秒 76,115 token、GB300 为 43,874。它们是多请求服务点。另一项更贴近长会话容量的实验在 8 张 GB300 上运行 64 个会话，初始工作集 822 万 token，同时扩大 GPU 一级缓存并开启主存二级缓存后，命中率从 52.6% 升至 98.2%，步骤耗时从 269 秒降至 75.3 秒。这是两项容量调整的合并效果。Miles 另以同机部署的 LoRA 强化学习验证训练与采样协同，奖励曲线描述的是训练过程，不能作为服务吞吐的佐证。

<a class="note-image-link" href="/assets/images/tech/lmsys-amazon-ergo-day0/lmsys-amazon-ergo-day0.png" target="_blank" rel="noopener" aria-label="Miles 的采样奖励与移动平均线显示同机 LoRA 训练的进展。"><img src="/assets/images/tech/lmsys-amazon-ergo-day0/lmsys-amazon-ergo-day0.png" alt="Miles 的采样奖励与移动平均线显示同机 LoRA 训练的进展。" loading="lazy"><span class="note-image-action">查看原图 ↗</span></a>

*Miles 的采样奖励与移动平均线显示同机 LoRA 训练的进展。*

## 缓存命中后，还要验证读回的状态

将页从显存换到主存，只能说明容量扩大；若换入后发生数值改变，命中率再高也不能保证生成结果正确。团队分别检查了 BF16 与 FP8 缓存，验证从二级回到一级、以及经二级从三级回到一级的页，与直接命中一级缓存位级相同。部署性能也有不同的约束：AgentX 曲线将 P90 首 token 时间限制在十秒以内，而 Miles 的奖励曲线采自 16 张 GB300 上 DAPO-Math-17k 的第 0–79 步。缓存一致性、受时延约束的吞吐和训练进展各有对应的检验条件。
