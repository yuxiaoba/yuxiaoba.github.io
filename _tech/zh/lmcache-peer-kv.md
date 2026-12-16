---
id: lmcache-peer-kv
title: 2026年12月16日｜一次 KV 缓存命中，何时比重算更慢
date: '2026-12-16'
lang: zh
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- inference-serving
summary: 同一个约 7,000 token 的 gpt-oss-20b 提示，同样在另一台机器命中 KV。在 TCP 上，8 个并发请求时取回缓存让首 token
  快了 1.6 倍，并发升到 24 时却是重算更快。匹配了多少前缀没有变，决定胜负的是命中之后两条执行路径各自的耗时。
translation_source: assistant-authored paired Chinese/English reading notes
long_read: true
source_url: https://blog.lmcache.ai/en/2026/12/15/p2p-peer-or-recompute/
permalink: /tech/zh/lmcache-peer-kv/
published_at: '2026-12-16T08:48:36.747319+08:00'
updated_at: '2026-12-16T08:48:36.747319+08:00'
---
同一个约 7,000 token 的 gpt-oss-20b 提示，同样在另一台机器命中 KV。在 TCP 上，8 个并发请求时取回缓存让首 token 快了 1.6 倍，并发升到 24 时却是重算更快。匹配了多少前缀没有变，决定胜负的是命中之后两条执行路径各自的耗时。

## 查找、过网和上卡是三笔开销

命中对端要先定位缓存，再把相应字节从持有节点运到本机主存，最后送入 GPU。估算可将查找时间与后两段各自的字节数除以有效带宽相加。这里需要的是单次拷贝在当前并发下能分到的带宽。同一端口上的多个读取者会分担出口，而多台持有者也可能在同一个读取节点的入口汇合。另一条路径的成本同样随负载变化：Qwen3-8B 在约 7,000 token 上，重算从单请求的 0.22 秒升到 32 并发时的 2.87 秒。

<a class="note-image-link" href="/assets/images/tech/lmcache-peer-kv/figure.png" target="_blank" rel="noopener" aria-label="对端命中分成三段，交叉点随网络拷贝和重算时间移动。"><img src="/assets/images/tech/lmcache-peer-kv/figure.png" alt="对端命中分成三段，交叉点随网络拷贝和重算时间移动。" loading="lazy"><span class="note-image-action">查看原图 ↗</span></a>

*对端命中分成三段，交叉点随网络拷贝和重算时间移动。*

## 相同 token 数需要传多少字节

Abdullah Yousaf 在两台各有八张 H200 的节点上用 vLLM 0.32.0、NIXL/UCX 测量四种注意力结构，提示约 1,200–30,000 token，并发从 1 到 32。全注意力层随整个前缀增长，滑窗层只需传最后一个窗口。因而即使 token 数一样，Qwen3-8B 与滑窗模型的交叉点也会不同。Qwen3-8B 的一次 24 并发测试中，对端命中中位用时 9.7 秒，最慢 19.1 秒；重算只用 1.3–1.4 秒。这也解释了为何缓存命中率上升可能伴随更差的首 token 延迟。

## 决策应放在哪一层

在此次 RDMA 实验里，每组对端命中都比重算快，最重负载下快 4.4–6.2 倍。TCP 上则需要同时考虑模型的每 token 字节数和链路共享。报告所测版本会加载每个对端命中。作者讨论两种改法：由 LMCache 按请求比较当前取回与重算成本，或者让外部控制器根据拓扑和测量下发规则。前者能跟随瞬时负载，后者便于集中管理，但更新频率决定规则能跟多快。实验最多四个 peer；跨机是否真的使用 RDMA，也是解释测量结果时需要核对的条件。

Abdullah Yousaf · 2026-12-15 · [When Loading KV Cache From a Peer Beats Recomputing It](https://blog.lmcache.ai/en/2026/12/15/p2p-peer-or-recompute/)
