---
id: glm54-looped-vllm
title: 2026年12月24日｜vLLM 如何让同一组权重执行两次
date: '2026-12-24'
lang: zh
published: true
layout: article
maintenance: daily-research
translation_source: assistant
tags:
- inference-serving
summary: GLM-5.4 的检查点保存 78 层，前向计算却经过 106 个位置。中间 28 层跑两遍，为服务引擎提出一个具体问题：两遍可以共享权重，但两次经过同一层时，token
  的状态已经变了。
source_type: tech
long_read: true
source_url: https://blog.vllm.ai/blog/2026-12-23-glm54-day0
permalink: /tech/zh/glm54-looped-vllm/
published_at: '2026-12-24T08:56:42.147583+08:00'
updated_at: '2026-12-24T08:56:42.147583+08:00'
---
GLM-5.4 的检查点保存 78 层，前向计算却经过 106 个位置。中间 28 层跑两遍，为服务引擎提出一个具体问题：两遍可以共享权重，但两次经过同一层时，token 的状态已经变了。

## 把执行位置与物理权重拆开

构建模型时，vLLM 先把两遍执行展开成固定的 slot 序列。第二遍的 slot 指向第一遍的权重，加载、量化和专家负载均衡只需做一次；每个位置保有自己的注意力状态与 KV。运行时仍能顺序执行，不必让每个算子临时判断属于哪一遍。这也保留了循环前后门控更新的位置。

<a class="note-image-link" href="/assets/images/tech/glm54-looped-vllm/figure.png" target="_blank" rel="noopener" aria-label="查看原图 ↗"><img src="/assets/images/tech/glm54-looped-vllm/figure.png" alt="第一遍选出的历史位置和第二遍最近的窗口共同参与归一化。" loading="lazy"><span class="note-image-action">查看原图 ↗</span></a>

*第一遍选出的历史位置和第二遍最近的窗口共同参与归一化。*

## 第二遍怎样使用两组缓存

第一遍的稀疏索引器选出最多 2,048 个历史位置，后续若干层能复用选择。第二遍没有再跑一次索引器。它从对应第一遍的缓存读取这些位置，并从第二遍自己的缓存读取最近 128 个 token，对两组做一次联合 softmax。若把两组各自归一化再随意相加，历史与窗口的相对权重就会变。这个设计也解释了为什么共享权重不等于共享全部 KV，以及为什么第二遍无需再保留一份完整历史。

## 同一输入在训练与推理两端还要对得上

服务端有了循环 slot 和两组注意力缓存，强化学习训练端若用了另一种运算顺序，同一个输出 token 的概率仍可能不同。团队另外检查了 rollout 与训练器的一致性。在 rank-32 LoRA 实验中，每次更新把适配器并回基础权重，重新量化为 MXFP8，再将权重送回 vLLM；对比同时覆盖两轮循环以及超过 2,048 个位置的输入。在 32 张 GB200 上的前 41 个训练步中，作者报告 1,860 万个生成 token 的对数概率在两端逐位相同。这个检查回答了指定设置下的数值一致性，和下面 GB300 上的吞吐实验各自独立。

## 单会话速度和高并发吞吐如何对照

团队在 GB300 NVL72 上以 Dynamo、vLLM 和 DFlash2 运行 MXFP8 检查点，回放 393 个编码会话，约 97% 的前缀缓存命中。单会话 P90 交互速度达每用户 465 token/s，按相邻输出 token 间隔的第 90 百分位取倒数；高并发的每卡 65K token/s 则同时计入输入与输出。二者不能描述同一个运行点，也不宜套到冷缓存或不同硬件。文章另列 AMD 与 Ascend 的实现路径，跨平台支持不等于这些平台测得同样的速度。

Inferact and the vLLM Team · 2026-12-23 · <a href="https://blog.vllm.ai/blog/2026-12-23-glm54-day0">GLM-5.4 on vLLM: Day-0 Support for Large Looped Model</a>
