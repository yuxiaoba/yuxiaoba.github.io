---
date: '2026-12-22'
published: true
layout: article
maintenance: daily-research
translation_source: assistant
writing_source: assistant
id: artificial-analysis-aa-agentperf-kimi-k31-2026-12
title: 2026年12月22日｜AA-AgentPerf 如何比较三套 Kimi 推理系统的每兆瓦吞吐
lang: zh
source_type: tech
long_read: true
source_url: https://artificialanalysis.ai/hardware-inference-stack/datacenter
tags:
- inference-serving
summary: 同样是“每秒多少 token”，一端可能表示数据中心服务了多少上下文，另一端表示等待答案的人看到多快的输出。Artificial Analysis
  把二者画在同一条曲线上。Kimi K3.1 Pro 的首批结果说明，只有同时标出每个请求的速度和整个系统的功耗口径，跨硬件比较才有意义。
permalink: /tech/zh/artificial-analysis-aa-agentperf-kimi-k31-2026-12/
published_at: '2026-12-22T12:20:11.594768+08:00'
updated_at: '2026-12-22T12:20:11.594768+08:00'
---
同样是“每秒多少 token”，一端可能表示数据中心服务了多少上下文，另一端表示等待答案的人看到多快的输出。Artificial Analysis 把二者画在同一条曲线上。Kimi K3.1 Pro 的首批结果说明，只有同时标出每个请求的速度和整个系统的功耗口径，跨硬件比较才有意义。

Artificial Analysis · 2026-12-21 · [AA-AgentPerf: Datacenter Inference Systems](https://artificialanalysis.ai/hardware-inference-stack/datacenter) · [首批结果](https://x.com/ArtificialAnlys/status/2135114583123935348)

### 回放持续增长的编码会话

基准回放多轮编码轨迹，保留工具调用之间的间隔。后续轮次会带回大量前缀，设备只需预填充新到的部分，却必须能及时取回已有状态。页面给出的输入范围是 1K–131K token，平均约 27K；输出中位数约 150，P95 约 2K。用相同长度的独立请求连续压满设备，会抹去这类缓存复用机会。

### 两条坐标轴如何计量

总吞吐把输入和输出都纳入，输入还包括命中 KV 缓存的 token，分母是加速器功率。它描述每兆瓦加速器能承接的工作量，不能直接当作整座机房的耗电效率。横轴默认取请求输出速度的第 25 百分位，即约四分之三的请求达到或超过该速度；计时从首 token 之后开始。因此这条曲线不会显示首 token 等待过久的情况。

### 在同一速度点上读硬件差异

在每个 Agent 约 230 token/s 的点，40 张 GB300 的分离式配置达到约 2000 万 token/s/MW，约为 SN50+B200 的 1.25 倍、MI355X 的 2.3 倍。这里的 GB300 配置使用 NVFP4 和 DFlash2。异构系统用 192 张 B200 做预填充、128 颗 SN50 解码，在 220 token/s 左右达到 1700 万 token/s/MW；单看该点的解码阶段，其每兆瓦吞吐反而约为 GB300 的 1.6 倍。MI355X 使用一台八卡节点，降至 24 token/s 时达到约 4000 万 token/s/MW。硬件规模、软件栈、推测解码与工作点一起变化，结果支持比较受测整套系统，也揭示了为何解码阶段领先仍可能在全系统指标上落后。
