---
id: kimi-k31-rubin
title: 2026年12月12日｜Kimi K3.1 Pro 如何在同一交互速度下提高吞吐
date: '2026-12-12'
lang: zh
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- inference-serving
summary: 同样是让 GPU 每秒处理更多 token，靠堆请求提高总吞吐与让同一个人更快看到输出，有不同的成本。vLLM 团队用两代 NVL72 系统的吞吐与交互速度曲线比较
  Kimi K3.1 Pro，观察整条服务链怎样把新硬件的内存和计算用起来。
translation_source: assistant-authored paired Chinese/English reading notes
permalink: /tech/zh/kimi-k31-rubin/
source_url: https://vllm.ai/blog/2026-12-10-kimi-k31-pro-vera-rubin
long_read: true
published_at: '2026-12-12T08:47:42.816593+08:00'
updated_at: '2026-12-12T08:47:42.816593+08:00'
---
同样是让 GPU 每秒处理更多 token，靠堆请求提高总吞吐与让同一个人更快看到输出，有不同的成本。vLLM 团队用两代 NVL72 系统的吞吐与交互速度曲线比较 Kimi K3.1 Pro，观察整条服务链怎样把新硬件的内存和计算用起来。

## 预填充与解码各自选择并行布局

低并发的预填充用 TP8 与 DCP8 分摊单个请求。负载上升后，数据并行让稠密层在各卡本地处理整条请求，专家层仍需跨卡通信。困难在于普通 DEP8 同时存放约 180 GiB 分片专家与 68 GiB 稠密权重，负载起来后装不下。DWDP 将稠密权重也分片，预填充每卡释放 58 GiB。解码侧另选布局，低并发时扩大单步并行，高并发时用混合数据并行与张量并行承接更多请求。

## 按时间平衡工作，再汇集剩余显存

同步专家层会等待最慢的 rank。即使每个 rank 收到同样多的新 token，已有上下文长度不同也会使耗时分化。Dynamo 路由考虑上下文，vLLM 调度器为每步估计时间预算，把长提示排在后面。DEP16 的服务内 A/B 中，等待最忙 rank 的时间占比从 30.0% 降到 24.5%，预填充吞吐高出 10%–14%。服务未占用的 HBM 再加入 Mooncake 的全局 KV 池；在 C2176 配置下增加 2,752 GiB，相当于已有主机池的 15%，测量时段的前缀命中率为 95.5%。

<a class="note-image-link" href="/assets/images/tech/kimi-k31-rubin/figure.png" target="_blank" rel="noopener" aria-label="查看原图"><img src="/assets/images/tech/kimi-k31-rubin/figure.png" alt="沿相同横坐标比较两条曲线，可读出相同交互速度下的每卡吞吐差。" loading="lazy"><span class="note-image-action">查看原图 ↗</span></a>

*沿相同横坐标比较两条曲线，可读出相同交互速度下的每卡吞吐差。*

## 怎样读 8.08 倍这一个点

在 SemiAnalysis AgentX 上，将用户交互速度固定在每秒 238 token，Vera Rubin NVL72 每 GPU 每秒处理 103.5K token，最高为 GB300 NVL72 的 8.08 倍。文章还给出峰值总吞吐 175.8K token/s/GPU，以及单请求 885 token/s；它们出现在不同负载点。对延迟有约束的部署，应在自己的交互目标处读两条曲线，而不能同时取两个端点作为一个可交付配置。

## 为什么解码布局也要随负载切换

在作者的布局扫描中，分界点约为每 GPU 1.5 个请求。低于这个点时，TP16 与 DCP16 让各卡分摊权重和历史上下文，每 GPU 至多四分之一个请求时，相对数据并行布局快 2–3.5 倍。越过分界点，DP8 配合组内 TP4、DCP4 与全局专家并行占优。这里的切换条件来自特定模型和硬件的步时曲线，并非只要换到新卡就可沿用的常数。

NVIDIA, Inferact, and the vLLM Team · 2026-12-10 · [Optimizing Kimi K3.1 Pro on NVIDIA Vera Rubin: Up to 8× the Throughput of GB300](https://vllm.ai/blog/2026-12-10-kimi-k31-pro-vera-rubin)
