---
id: shardiolabs-gb10-solospec-vs-dflash2-2026-12
title: 2026年12月21日｜GB10 上，SoloSpec 的解码加速为何没有换来更快的多轮服务
date: '2026-12-21'
lang: zh
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- inference-serving
summary: 四组对照把投机解码收益、运行时预填充开销和跨请求缓存拆开。一个算法可以在匹配基线上快 2.54–2.83 倍，同时在四请求并发时落后。
long_read: true
source_url: https://github.com/shardiolabs/recipes/tree/main/comparisons/qwen3.8-27b-solospec-vs-dflash2-gb10
translation_source: assistant
permalink: /tech/zh/shardiolabs-gb10-solospec-vs-dflash2-2026-12/
published_at: '2026-12-21T08:37:50.701105+08:00'
updated_at: '2026-12-21T08:37:50.701105+08:00'
---
Shardio Labs 给同一块 GB10 上的 Qwen3.8-27B NVFP4 换了两种投机解码栈。看单条代码提示，SoloSpec 一轮常能接受五六个 token；把同一段代码连续问三轮，首轮以后它仍要花近七秒才开始回答。两种读数解释了团队为何保留 SGLang 加 DFlash2 的服务配置。

## 四个实验组回答两个问题

12 月 18 日的测试固定了目标权重修订、32,768-token 上下文上限、Keystone 服务入口和单台 128 GB 统一内存 GB10。前两组用原版 SGLang 加 DFlash2，其中一组按 SM121 调整 FP4 矩阵乘后端、预填充与解码注意力后端及编译缓存。后两组使用 SoloSpec 修改过的 SGLang，在相同运行参数下分别开启两阶段草稿验证和普通自回归解码。后两组相除能估计投机算法的增量，前后两套完整系统相比才回答部署选择。

诊断日志里，2,809 轮验证全部启用 LiteTree，没有回退。开启思考、贪心解码时平均每轮接受 5.87 个 token，关闭思考并采样时为 6.81 个。开启思考时，SoloSpec 相对匹配的自回归配置快 2.54–2.83 倍。接受率和对照组共同排除了一个简单解释：性能差距并非来自验证树意外失效。

<a class="note-image-link" href="/assets/images/tech/shardiolabs-gb10-solospec-vs-dflash2-2026-12/think-on.png" target="_blank" rel="noopener" aria-label="开启思考时 GB10 四组配置的单流、并发、上下文和首 token 指标"><img src="/assets/images/tech/shardiolabs-gb10-solospec-vs-dflash2-2026-12/think-on.png" alt="开启思考时 GB10 四组配置的单流、并发、上下文和首 token 指标" loading="lazy"><span class="note-image-action">查看原图 ↗</span></a>

*左上比较单流生成，右上改变同时到达的请求数。匹配的自回归基线揭示算法收益，并发曲线揭示服务调度的差距。*

## 多轮交互把预填充重新算进账

在 32K 附近，调优后的 SGLang 首 token 等待为 18.09 秒，SoloSpec 为 29.12 秒。关掉 SoloSpec 草稿但保留修改版运行时，这一指标仍有 28.79 秒。这个对照把大部分差距定位在两套运行时的预填充配置。多轮交互进一步放大差异。两套配置处理同一段 8K 前缀的三轮对话，调优后的 SGLang 从首轮的 4.03 秒降到第三轮的 0.23 秒，整个会话 23.91 秒。SoloSpec 配置关闭了 radix cache，第三轮仍需 6.97 秒，整段会话 38 秒。

## 同时到来四个请求时

开启思考的代码负载上，调优后的 SGLang 在四并发下合计 82.5 tok/s。SoloSpec 最多允许一个请求执行，四个请求排队后合计 26.8 tok/s。功能检查同样影响选择：前者通过全部六项，后者通过四项，缺失前缀复用和 JSON Schema 输出。峰值统一内存分别为 68.1 和 87.4 GiB。

差距会随负载改变。开启思考的 1K 和 4K 提示，SoloSpec 单流解码略快；关闭思考的 32K 点，两次 SoloSpec 结果为 25.7 和 56.1 tok/s。每点只有两次测试，这样的波动足以改变排序。对持续会话，更有解释力的是可重复利用的前缀、允许同时执行的请求数，以及客户端依赖的输出约束。

Shardio Labs · 2026 年 12 月 18 日测量，12 月 19 日提交报告。  
[Qwen3.8-27B NVFP4 on GB10: SoloSpec Two-Pass vs. Stock SGLang + DFlash2 and Matched AR](https://github.com/shardiolabs/recipes/tree/main/comparisons/qwen3.8-27b-solospec-vs-dflash2-gb10)
