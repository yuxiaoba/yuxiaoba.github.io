---
date: '2026-12-22'
published: true
layout: article
maintenance: daily-research
translation_source: assistant
writing_source: assistant
id: cloudflare-global-rate-limiting-2026-12
title: 2026年12月22日｜Cloudflare 怎样找出真正需要跨机房同步的限流计数器
lang: zh
source_type: tech
long_read: true
source_url: https://blog.cloudflare.com/global-rate-limiting/
tags:
- systems-reliability
summary: 按机房限流时，同一个计数键的请求若分散到很多地点，每处都可能低于阈值，源站承受的总负载却已过高。把每次判定改成远程读会给正常请求增加等待。Cloudflare
  把问题拆成两步：先发现哪些键确实在多地出现，再异步复制它们的增量。
permalink: /tech/zh/cloudflare-global-rate-limiting-2026-12/
published_at: '2026-12-22T12:20:11.594768+08:00'
updated_at: '2026-12-22T12:20:11.594768+08:00'
---
按机房限流时，同一个计数键的请求若分散到很多地点，每处都可能低于阈值，源站承受的总负载却已过高。把每次判定改成远程读会给正常请求增加等待。Cloudflare 把问题拆成两步：先发现哪些键确实在多地出现，再异步复制它们的增量。

Andrew Jeffery, Andrei Berlin, Daniele Molteni · Cloudflare · 2026-12-21 · [Introducing global rate limiting](https://blog.cloudflare.com/global-rate-limiting/)

### 用地理分布缩小复制集合

规则可以按会话或 API key 计数，键空间远大于真正跨区活跃的部分。团队分析采样请求数据，对无法精确计数的键分别作乐观和保守估计。在观测的十分钟和十二小时窗口中，约 99% 的计数器只在一个机房递增；在两个机房出现的键比只在一个机房出现的键少一百倍以上。这个分布改变了工程选择：广泛传递小指纹，比广泛传递每一个计数器的最新值便宜。

<a class="note-image-link" href="/assets/images/tech/cloudflare-global-rate-limiting-2026-12/official.webp" target="_blank" rel="noopener" aria-label="查看原图 ↗"><img src="/assets/images/tech/cloudflare-global-rate-limiting-2026-12/official.webp" alt="各机房本地执行判定，协调层汇总计数，聚合值再返回边缘。" loading="lazy"><span class="note-image-action">查看原图 ↗</span></a>

*各机房本地执行判定，协调层汇总计数，聚合值再返回边缘。*

### 第一次跨机房出现时怎样提升一个键

各地把键的短指纹上报到发现服务，顶层同时记录指纹及上报地点。来自新机房的相同指纹触发提升，相关机房随后才需要向上复制这个键。这里发生哈希碰撞的后果是多提升了键，增加不必要的复制流量；限流判定仍使用真实计数器。因而发现阶段可以用紧凑表示。把“值得复制”与“应该拦截”分开，还让下游聚合不必接收全部本地键。

### 请求处理、增量传播和故障回退

最底层直接位于请求代理 FL2 中。本地立即更新计数，后台周期性地将增量交给机房层汇总，再送往区域层，由区域节点彼此通信。下层订阅上层聚合值，处理不过来时施加背压。所有数据驻留内存，保留哪些值还要结合缓存策略和计数器的过期时间。请求读取本地可见的总量，省下跨地域往返。

突刺发生后，真实总量与各地最新可见总量之间会暂时有差距，多出的请求可能放行。每个机房因此同时检查本地计数，一旦本地达阈值即可执行；全局协调延迟或不可用时，仍有机房级保护。文章披露了超过 340 个机房的网络规模和键分布，没有给出传播窗口的统一上界或实测 P99。这项早期开放能力针对跨地的特征计数，通常落入同一机房的 IP 规则继续使用本地计数。
