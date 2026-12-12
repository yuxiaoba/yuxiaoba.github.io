---
id: sglang-wide-beams
title: 2026年12月12日｜SGLang 如何让数百条搜索分支共享一次提示读取
date: '2026-12-12'
lang: zh
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- inference-serving
summary: 生成式检索要在一次请求里返回许多有效目录项。搜索分支共享很长的提示，却在输出短 ID 时分叉。若把每条分支当作独立请求，相同上下文会被反复读取；若每一步都回到
  Python 检查目录，也会在 GPU 工作之间插入等待。
translation_source: assistant-authored paired Chinese/English reading notes
permalink: /tech/zh/sglang-wide-beams/
source_url: https://www.lmsys.org/blog/2026-12-11-sglang-generative-retrieval
long_read: true
published_at: '2026-12-12T08:47:42.816593+08:00'
updated_at: '2026-12-12T08:47:42.816593+08:00'
---
生成式检索要在一次请求里返回许多有效目录项。搜索分支共享很长的提示，却在输出短 ID 时分叉。若把每条分支当作独立请求，相同上下文会被反复读取；若每一步都回到 Python 检查目录，也会在 GPU 工作之间插入等待。

## 把目录约束带进解码

SGLang 将一组 beam 作为请求内的调度单位，使不同宽度的组可以连续合批。Trie-Head 利用目录 ID 的前缀结构在 GPU 上筛出有效后继，并保留全词表评分的口径。这样即使部分前缀只有少数合法后继，各分支仍可比较；目录作为随模型分发的文件，无须为新增约束重新训练模型或逐 token 调用 Python。

## 分开处理共享前缀与分支后缀

LinkedIn 的共享上下文注意力把最多 128 条 beam 组成一个 tile，一遍读取公共提示的 K 和 V，供组内不同查询使用。分支自己的短后缀另行处理。收益来自减少同一批结果对显存的重复访问，宽 beam 与长提示尤其能体现这一点。减少 CPU 启动间隙是另一条优化路径，文中也区分了当前同步开销的改进和尚待下版交付的 CUDA Graph。

<a class="note-image-link" href="/assets/images/tech/sglang-wide-beams/figure.png" target="_blank" rel="noopener" aria-label="查看原图"><img src="/assets/images/tech/sglang-wide-beams/figure.png" alt="左侧扫并发量，右侧在同一 p95 预算下读出可承受的请求率。" loading="lazy"><span class="note-image-action">查看原图 ↗</span></a>

*左侧扫并发量，右侧在同一 p95 预算下读出可承受的请求率。*

## 在相同尾延迟下能够多接多少请求

一张 H200、p95 延迟目标 1.2 秒，Hiring Assistant 候选搜索从每秒 6 个请求提高到 24 个，资格检索从 3 个提高到 28 个。这里比较的是给定延迟预算下能够接纳的负载。另一个 66.9% 数字来自 B300 上 0.6B 模型、单请求的下一版 CUDA Graph 平均延迟实验，不能加到 H200 的容量增益上。部署方可以据此分别判断自己受目录过滤、提示带宽还是启动开销限制。

## 约束搜索为什么还要保留全词表归一化

如果只对各自合法的少数 token 重新归一化，一条只剩一个合法后继的分支就可能被人为抬高。Trie-Head 只保留当前码本所需的候选分数，同时流式计算全词表归一化项，并与稠密评分结果核对。注意力也有对应的合并步骤：共享前缀与独立后缀分别求值，再用在线 softmax 的归一化统计量合并。两处加速都需要保留原评分的含义，否则每秒返回再多候选，也已经改了检索目标。

NVIDIA and the SGLang team · 2026-12-11 · [Generative Retrieval in SGLang: Production-Scale Constrained Beam Search](https://www.lmsys.org/blog/2026-12-11-sglang-generative-retrieval)
