---
id: cloudflare-tepd
title: 2026年12月24日｜Cloudflare 把分词和视觉编码移到预填充之前
date: '2026-12-24'
lang: zh
published: true
layout: article
maintenance: daily-research
translation_source: assistant
tags:
- inference-serving
summary: 预填充和解码拆开后，负载均衡器仍可能把一个长请求送到没有相关缓存的 GPU。Workers AI 把分词、视觉编码、预填充、解码拆成可独立扩展的四段。最重要的变化是选择预填充实例时，路由器已经知道请求由哪些
  token 构成。
source_type: tech
long_read: true
source_url: https://blog.cloudflare.com/tepd-disaggregation/
permalink: /tech/zh/cloudflare-tepd/
published_at: '2026-12-24T08:56:42.147583+08:00'
updated_at: '2026-12-24T08:56:42.147583+08:00'
---
预填充和解码拆开后，负载均衡器仍可能把一个长请求送到没有相关缓存的 GPU。Workers AI 把分词、视觉编码、预填充、解码拆成可独立扩展的四段。最重要的变化是选择预填充实例时，路由器已经知道请求由哪些 token 构成。

## 在选择 GPU 之前查缓存

CPU 分词服务先产生 token ID，路由器据此前缀查找可复用的块，选择预填充 GPU。命中本地显存可以省掉远端缓存搬运；图像已被命中的前缀覆盖时，连编码也能省掉。QuALITY 的同一篇文章配多个问题，适合隔离这个因素。48 并发、五次完整验证集回放中，显存命中率从 58.2% 升到 87.3%，需要从 Mooncake 读取的输入 token 占比从 33.2% 降到 5.0%，首 token 中位数却没有变化。

<a class="note-image-link" href="/assets/images/tech/cloudflare-tepd/figure.png" target="_blank" rel="noopener" aria-label="查看原图 ↗"><img src="/assets/images/tech/cloudflare-tepd/figure.png" alt="路由器先拿到 token ID 与缓存信息，再决定预填充位置和哪些图像需要编码。" loading="lazy"><span class="note-image-action">查看原图 ↗</span></a>

*路由器先拿到 token ID 与缓存信息，再决定预填充位置和哪些图像需要编码。*

路由器怎样知道“同一前缀”？它复用 vLLM 的分页哈希，把当前页的 token ID、图像标识和前一页哈希结合起来，从开头找最长连续命中。本地 GPU、主机内存里的页与某个预填充实例绑定，分布式 Mooncake 里的页则可由其他实例取回。一次预发布环境测量里，远端读取本身中位只花 8 毫秒，需要读取的请求从到达到获调度却花了 486 毫秒，本地命中的请求为 11 毫秒。远端路径要经过四到五次调度步，本地路径只需一次。只按网络传输时间给远端命中定价，会严重低估这一差别。

## 把图像送达和请求结束关联起来

编码器独立后，视觉嵌入可以比调度更早到达预填充 GPU。每张卡预留 4 GiB 接收缓冲。若一个多图请求等最后一张图时超时，先到的嵌入可能一直占住空间，最终妨碍新请求。团队提交的修复在请求结束时释放不再被其他活动请求引用的数据。多页文档实验给 TEPD 增配四张单卡 H200 编码器，在并发 32 时吞吐达到原 PD 的 4.2 倍，按活跃 GPU 折算为 3.1 倍。两个分母揭示了新增硬件的作用。

路由决定与真正执行之间还有短暂空隙。缓存目录最终一致，在路由器决定跳过一张图的编码之后，对应前缀可能正好被逐出。预填充端若发现所需的嵌入不存在，就尽快返回失败，由负载均衡器按较新的缓存视图重试。编码成功时，嵌入用独立传输标识直接到预填充卡，负载均衡器只需并行送出 token、图像位置和标识。由此，慢图像可以晚些到达，已命中的文本页可以先装入；释放规则和重试路径共同保证这段重叠可用。

## 用同一批文档区分缓存命中和视觉编码

团队用 512 个多页文档问题做了另一组对照，每题含四到六页，输出限制为八个 token，分别在并发 4、16、32 下测三次。原有 PD 与新架构都复用了 99.36% 的输入 token，因而文本缓存本身难以解释吞吐差距。在并发 32 时，TEPD 需要编码的图像从原路径的 1,485 张降至 278 张，同时还能并行处理余下图片。并发 4 时两组吞吐相差 2.3 倍，到 32 时差距更大。缓存统计的是 token，排队的资源却可能是视觉编码器；只有同时数两种工作才能解释这一现象。

## 生产时延与远端分词的代价

生产切换前后，p95 首 token 时间由 10.31 秒降到 4.96 秒，prompt token 吞吐增加 24.2%。这两个窗口的流量组成和集群规模都在变化。单独控制条件又揭示出相反的一面：百万 token 请求在每秒 4.5 个请求时，用两个远端分词副本，首 token 中位数从本地分词的 1.01 秒升到 1.43 秒。一个副本平均只花 10 毫秒分词，却花 73 毫秒把 token ID 转成 JSON。是否值得分离，要看早知道前缀省下的 GPU 工作能否覆盖这段传输与序列化。

Kaushik Chatterjee, Kevin Flansburg · 2026-12-23 · <a href="https://blog.cloudflare.com/tepd-disaggregation/">Beyond prefill-decode: scaling open-weight multimodal LLMs with TEPD disaggregation</a>
