---
id: bitsevolve-harmony
title: 2026年12月24日｜BitsEvolve 怎样判断一次内核优化值得上线
date: '2026-12-24'
lang: zh
published: true
layout: article
maintenance: daily-research
translation_source: assistant
tags:
- observability
- inference-serving
summary: 一次故障调查会反复调用模型和工具。Datadog 给自研推理引擎 Harmony 设的目标，是让等待较久的调查也足够快，同时控制生成 token
  的 GPU 成本。BitsEvolve 把这个目标带进了智能体改代码的循环。
source_type: tech
long_read: true
source_url: https://www.datadoghq.com/blog/ai/building-high-interactivity-inference-stack-with-bitsevolve/
permalink: /tech/zh/bitsevolve-harmony/
published_at: '2026-12-24T08:56:42.147583+08:00'
updated_at: '2026-12-24T08:56:42.147583+08:00'
---
一次故障调查会反复调用模型和工具。Datadog 给自研推理引擎 Harmony 设的目标，是让等待较久的调查也足够快，同时控制生成 token 的 GPU 成本。BitsEvolve 把这个目标带进了智能体改代码的循环。

## 从调查时间线找值得改的一段

直接看 GPU 上某个内核花了多久，很容易挑错目标。两段计算可能重叠，模型返回之后还要等工具，下一次请求也可能因为 KV 缓存命中而省掉大部分预填充。团队同时记录调查、请求、缓存以及 GPU 上的 kernel span。把单层 MoE 取出来回放时，还可以保留真实的专家路由分布。这样既能快速试验，也能回到原时间线检查这项改动是否缩短了等待。

<a class="note-image-link" href="/assets/images/tech/bitsevolve-harmony/figure.png" target="_blank" rel="noopener" aria-label="查看原图 ↗"><img src="/assets/images/tech/bitsevolve-harmony/figure.png" alt="子智能体试验局部变更，主智能体用带负载的完整引擎决定是否合并。" loading="lazy"><span class="note-image-action">查看原图 ↗</span></a>

*子智能体试验局部变更，主智能体用带负载的完整引擎决定是否合并。*

第 10 层的时间线给了一个可算清楚的例子。两个专家 grouped GEMM 分别记录的执行时长合计 36.26 微秒，但在程序化依赖启动下，实际只用了 24.54 微秒就全部结束。若一个候选把某个 GEMM 做快了几微秒，却破坏两者原有的重叠，用户仍可能等得更久。团队允许智能体热加载内核修改，直接在同一服务器上重新采集完整解码步的轨迹。权重、量化方式与采样参数保持固定，保留输出分布是候选变更的约束。

## 从局部试验回到完整引擎

主智能体读轨迹并把竞争方案交给子智能体。子智能体可以改引擎和微基准；主智能体负责将有希望的修改组合起来，在完整解码循环和端到端回放上验收。一个例子是投机解码：沿单链一直猜下去，早期猜错会浪费后续计算。自适应草稿树可以把预算分给较早出现的分支，交给目标模型成块验证。团队报告，对朴素线性草稿，解码吞吐约增加 5%。这个数字只度量一项优化对解码的影响。

草稿分叉也有明确的成本约束。DSpark 可以同时给多个位置生成基础 logits，随后由较轻的顺序预测头把它们转成 token；尝试另一条分支时，只需重跑后者。假设第二个 token 被拒绝，只有目标模型采样的替代 token 恰好落在预备分支上，第三个位置的计算才用得上。因此优化涉及两次采样如何共享随机性，同时保持目标模型要求的替代分布。盲目增加分支数只会扩大验证工作，并不保证用户更早收到下一个 token。

## GPU 明明在等待，为何不改它正在跑的内核

同一条可观测链路还找到了两种不同的空转。团队拿八个合成 token 在四张卡上回放一层专家计算，看到 GPU 2 的归约耗时 23.9 微秒。归约大部分时间是在等 GPU 0 的专家算完。让六个专家的工作使用 GPU 1 和 2 上的副本后，归约时间降到 2.4 微秒，归约内核本身一行未改。再回到完整模型，以始终使用主副本为基线，动态选择副本使单用户解码吞吐提高 3.4%，双用户提高 4.7%。

另一处等待发生在一张卡内部。即便验证批大小固定为 16，路由到 18 个还是 19 个不同专家，最忙线程块要处理的输出块数也会变化。固定四个 warpgroup 时，负担不均且共享内存被切得很细；遇到六个输出块，改为三个组、每组处理两块，便能给权重和激活多留预取缓冲，而最忙组的工作量没有增加。在 19 个专家的单 GPU 微基准中，这让下投影耗时降低 20%。它与上一段的 4.7% 分别来自局部投影和完整解码，不能相加。

## 200 token/s/user 的含义

对每条请求，团队把含排队、预填充和解码的时间除以输出长度，取这一耗时分布的第 90 百分位，再取倒数。这个定义使排队慢的小请求也能影响结果。在四张 B200 的 Scout 调查中，优化后的 Harmony 以原托管端点两倍的并发达到相同交互速度目标，团队估算每个输出 token 的 GPU 成本可降低 45%。这是按特定调查流量和 GPU 成本推算的结果。公开 AgentX 回放另有输入、输出与成本口径，把两组结果分开才看得出变化来自工作负载、价格假设还是引擎本身。

Walid El bouchikhi, Guillaume Bertrand, Yash Gupta, Gabriel Schwab, Ani Ray, Julien Launay · 2026-12-23 · <a href="https://www.datadoghq.com/blog/ai/building-high-interactivity-inference-stack-with-bitsevolve/">Building the fastest, cheapest high-interactivity inference stack with BitsEvolve</a>
