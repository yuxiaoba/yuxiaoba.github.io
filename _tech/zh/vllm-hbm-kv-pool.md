---
id: vllm-hbm-kv-pool
title: 2026年12月1日｜vLLM 共享 HBM 后，下一张卡能复用哪些 KV
date: '2026-12-01'
lang: zh
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- inference-serving
summary: 在多轮编码会话里，新一轮提示往往只比上一轮长几行。Juntian Liu 在 GB300 上调优 MiniMax M3.1 Flash 时看到一个反常组合：预填充
  GPU 偶尔缺活，主机缓存容量却吃紧。看清原因，要沿着一个缓存块找到下一轮可能接手的 GPU。
translation_source: assistant
permalink: /tech/zh/vllm-hbm-kv-pool/
long_read: true
source_url: https://juntian777.github.io/optimize-vllm/m31f-hbm-pool
published_at: '2026-12-01T08:45:49.665116+08:00'
updated_at: '2026-12-01T08:45:49.665116+08:00'
---
在多轮编码会话里，新一轮提示往往只比上一轮长几行。Juntian Liu 在 GB300 上调优 MiniMax M3.1 Flash 时看到一个反常组合：预填充 GPU 偶尔缺活，主机缓存容量却吃紧。看清原因，要沿着一个缓存块找到下一轮可能接手的 GPU。

## 同一份前缀为什么占了两个位置

AgentX 把多轮编码流量送往分离的预填充和解码工作组。vLLM 把一段 token 的键和值存成块。一个预填充 worker 可以把块写入 Mooncake 后，再在本卡 HBM 保留副本。下一轮恰好回到本卡时，这份副本省去一次远程读取；若负载均衡把请求交给另一张卡，后者只能看到共享存储里的那一份。这时两处空间保住的是同一段历史，另一个没有公共副本的块却可能被逐出，后续只能重算。

<a class="note-image-link" href="/assets/images/tech/vllm-hbm-kv-pool/overview.png" target="_blank" rel="noopener" aria-label="查看原图 ↗ 圆形块已有可共享副本，把 HBM 槽位改存菱形块后，下一张卡可再复用一段历史。"><img src="/assets/images/tech/vllm-hbm-kv-pool/overview.png" alt="圆形块已有可共享副本，把 HBM 槽位改存菱形块后，下一张卡可再复用一段历史。" loading="lazy"><span class="note-image-action">查看原图 ↗</span></a>

*圆形块已有可共享副本，把 HBM 槽位改存菱形块后，下一张卡可再复用一段历史。*

## 让空余 HBM 成为按键可取的存储

Mooncake 已能通过 RDMA 搬运块。作者用 mount_external_segment 将预填充卡和解码卡的部分 HBM 注册到同一存储，预填充 worker 按键查找即可取回远端解码卡上的数据。共享槽位能存另一段历史，且 worker 可以在处理其他请求时读取。这里增加的是整个工作组可找到的不同缓存块数量。

两类卡不能按统一比例分配。预填充端由 vLLM 启动时测算预算，保留容纳一个最大长度请求的本地块、一个空块与一个备用块，草稿模型另留自己的池。日志显示每张卡最终可贡献 140 GiB。解码端要持续保存活跃会话，作者显式保留约 117.1 GiB 本地 KV，向共享池提供 111 GiB，留下约 10 GiB 运行余量。16 张预填充卡和 16 张解码卡合计贡献 3.92 TiB；加上 5.90 TiB 主机 DRAM，共享容量达到 9.82 TiB。

## 读懂 2.14 倍之前，先对齐 GPU 数和交互速度

旧配置在 20 张卡上跑 400 个并发会话，新配置在 32 张卡上跑 950 个，相当于每卡会话从 20 增至 29.7 个。前缀命中率从 92.4% 升至 96.1%，真正需要预填充的提示 token 比例从 7.6% 降到 3.9%。后一个指标更直观：在更高会话密度下，预填充端需要重新处理的份额约减半。

在 P90 用户生成速度匹配为 262 token/s 时，GB300 新提交的每美元 token 数为此前的 2.14 倍。该结果包含并行布局与其他调优；新增 3.92 TiB 是可直接归因给共享池的容量增量。若要分离共享池对命中率和成本的贡献，缺少的对照是在同样的 950 会话配置上只关闭 HBM 池。

Juntian Liu · 2026-11-29 · [MiniMax
M3.1 Flash in vLLM: How HBM KV Pooling Helped Deliver 2.14×
Throughput](https://juntian777.github.io/optimize-vllm/m31f-hbm-pool)
