---
id: sglang-h200-prefill-tail
title: 2026年12月24日｜长前缀命中之后，SGLang 还在等什么
date: '2026-12-24'
lang: zh
published: true
layout: article
maintenance: daily-research
translation_source: assistant
tags:
- inference-serving
summary: 蚂蚁国际团队在八张 H200 上，把四卡预填充和四卡解码组成一对服务实例。目标前缀命中率为 93% 时，少量剩余行的准备、验证阶段反复读同一份键，以及两端交换缓存位置的等待，都变得值得单独测量。
source_type: tech
long_read: true
source_url: https://www.lmsys.org/blog/2026-12-23-deepseek-v41-flash-h200-1p1d
permalink: /tech/zh/sglang-h200-prefill-tail/
published_at: '2026-12-24T08:56:42.147583+08:00'
updated_at: '2026-12-24T08:56:42.147583+08:00'
---
蚂蚁国际团队在八张 H200 上，把四卡预填充和四卡解码组成一对服务实例。目标前缀命中率为 93% 时，少量剩余行的准备、验证阶段反复读同一份键，以及两端交换缓存位置的等待，都变得值得单独测量。

## 为预填充尾部保留多张图

长前缀已经命中，实际要跑的尾部行数却因请求而异。启动时，预填充 worker 为支持的行数分别捕获 CUDA Graph；请求到来后选择对应桶，刷新有效行及其全局位置。依赖请求的注意力与 KV 元数据更新留在可中断的位置，无法匹配时走 eager 路径。这使图重放覆盖常见尾部，又不要求所有请求用同一套位置数据。在解码端，DSpark 的多行验证查询会访问同一段历史，团队把可复用的 key tile 只解包一次，但保留每行自己的因果边界与选择。

<a class="note-image-link" href="/assets/images/tech/sglang-h200-prefill-tail/figure.png" target="_blank" rel="noopener" aria-label="查看原图 ↗"><img src="/assets/images/tech/sglang-h200-prefill-tail/figure.png" alt="尾部行数命中捕获桶就更新有效行并重放，否则回到即时执行。" loading="lazy"><span class="note-image-action">查看原图 ↗</span></a>

*尾部行数命中捕获桶就更新有效行并重放，否则回到即时执行。*

尾部图实验还揭示了一个归因陷阱。团队在三个重新部署的实例上分别运行八种负载，共计 10,752 个计时请求。但相对基线，这组配置还固定了随机种子与两端 KV 容量，并打开更细的请求计时。即使跨负载重复观察到改善，也不能把整段差值全记给 CUDA Graph。解码侧共享 key tile 同样只是减少重复读取，每个查询仍保留不同的可见历史；若把查询结果也当作公共缓存，优化就改变了注意力计算的含义。

## 让握手和计算重叠

原先预填充需要先知道解码端有哪些块、应往哪里发。改动后可以先算；地址和缓存前缀信息迟到时，只推迟发送。解码端同时从 Mooncake 异步恢复本地缺失的可复用前缀，发送端跳过已有块，只发后缀。这改变的是两端等待的先后关系。两机 AgentX 回放在并发 96 时，相对已经优化的引擎，中位首 token 时间又减少 9.36%，均值减少 4.80%。

## 同样的目标缓存命中率，不一定是同样的工作量

这篇复盘的附录记录了一次容易影响结论的测量失误。较早的 50% 和 70% 目标命中率实验中，清理路由器没有清掉 worker 缓存，预热留下的块仍在。作者保留了这些历史对照，同时把重新测量的 93% 条件单列。后者在同一并发下核对了六个配置各三次运行的输入长度序列和实际新算的 token 数，而不只比较仪表盘上的命中率。若这个数量变了，所谓“算子快了”就可能只是本轮碰巧少算了输入。

在第 3–5 节的比较中，作者轮换配置的执行顺序；一次解码侧传输失败后重新部署，使用替代运行。这样的记录也为负结果留了位置：某个阶段的 TTFT 有波动，即使最终组合的整体时延稳定下降，也不能把每个中间阶段描述成每档负载都获益。

## 单机组合收益如何解释

另一个实验固定单机八卡和 93% 目标命中率，在四档并发下比较基线与组合优化。尾部图、FP8 索引评分以及针对 Hopper 的融合算子合起来，使平均端到端时延下降 21.05%–24.12%。并发 32 时从 3,882.58 降至 2,976.02 毫秒。GSM8K 单次评测从 1,277/1,319 到约 96.89% 正确，支持这个测试集上相近的表现，不能单凭一次测量断定两种数值路径等价。两机传输结果也有自己的基线，不能与单机端到端百分比直接相加。

Bofeng Jiang, Bingjia Wang, Siyuan Chen, Jincong Chen, Xiangxiang Gao, Yongxu Ai, Kaixin Shen, Jingtong Wu, Chunmao Zhu, Jiangming Yang · 2026-12-23 · <a href="https://www.lmsys.org/blog/2026-12-23-deepseek-v41-flash-h200-1p1d">Optimizing DeepSeek‑V4.1‑Flash on H200 with SGLang PD Disaggregation — Part II</a>
