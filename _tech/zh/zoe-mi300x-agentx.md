---
id: zoe-mi300x-agentx
title: 2026年12月14日｜在八张 MI300X 上，DeepSeek 多轮会话能跑多快？
date: '2026-12-14'
lang: zh
published: true
layout: article
maintenance: daily-research
source_type: tech
long_read: true
source_url: https://www.zyphra.com/our-work/optimizing-deepseek-v4.1-flash-on-amd-mi300x
tags:
- inference-serving
summary: Zyphra 在相同路由、副本和缓存配置下，把 128 个会话的慢端生成速度从 13.8 提到 56.7 tok/s。并发继续升高，首 token
  等待时间成为约束。
translation_source: assistant
permalink: /tech/zh/zoe-mi300x-agentx/
published_at: '2026-12-14T08:35:24.747463+08:00'
updated_at: '2026-12-14T08:35:24.747463+08:00'
---
在同一台八卡服务器上，多接会话和让每个用户更快看到回答，是两项不同的目标。Zyphra 用 SemiAnalysis AgentX 的多轮编码会话回放测试 DeepSeek-V4.1-Flash-1017。在 128 个并发会话下，原生 vLLM 的慢端单用户生成速度为 13.8 tok/s，换用 Zyphra Optimization Engine（ZOE）后为 56.7 tok/s。这里的慢端指九成请求至少达到的速度。对等到模型开始回答的人来说，另一组数字同样重要：首 token 延迟的第 90 百分位从 1.8 秒降至 0.7 秒。

## 把下一轮送回保有前缀的副本

编码会话每次追加的文本可能很短，历史却越积越长。如果下轮请求落在新副本上，服务端可能要重算已经处理过的前缀。团队先测八卡如何分组：在 32 个会话、600 秒回放中，两个四卡张量并行副本改成四个双卡副本，中位生成速度由 106.3 升至 148.8 tok/s。每个副本承接的到达流量变少，混合处理新提示和进行中解码的步骤占用的时间从 36% 降至 24%。

拆小副本也拆开了缓存。llm-d 按会话标识把后续请求送回原副本，没有标识时再按已见过的最长前缀匹配。32 个会话的一小时测试中，相比此前的缓存感知路由，前缀命中率从 83% 升至 97%。显存放不下时，每个 GPU rank 还有 96 GiB 主机内存保存被逐出的 KV 块。在 128 会话下，单是这一层就承接了全部提示 token 的 30.6%。因此，最终引擎对比给双方都配置了四个双卡副本、同一路由和同一主机缓存层。不能把拆分副本的 40% 收益再乘到 4.1 倍上。

<a class="note-image-link" href="/assets/images/tech/zoe-mi300x-agentx/zoe.png" target="_blank" rel="noopener" aria-label="ZOE 与 vLLM 在不同并发下的单用户生成速度，中位数与慢端分别绘制"><img src="/assets/images/tech/zoe-mi300x-agentx/zoe.png" alt="ZOE 与 vLLM 在不同并发下的单用户生成速度，中位数与慢端分别绘制" loading="lazy"><span class="note-image-action">查看原图 ↗</span></a>

*沿横轴增加同一节点的会话数。右图虚线标出 128 个会话，橙线与蓝线的高度分别是两套引擎能让九成请求达到的生成速度。*

## 同一份四位专家权重，走哪条计算路径

DeepSeek 把路由专家的权重以 MXFP4 存储。MI300X 可以执行 FP8 矩阵指令，却没有对应的原生 FP4 指令。基线内核把权重展开到 16 位再计算，ZOE 的融合内核在寄存器内把四位权重转换到 FP8，随即交给矩阵单元。在 TP=4、16 个并发会话的 600 秒筛选实验中，使用新内核后，24 行 token 的单层专家计算从约 326 微秒降至 100 微秒，中位单用户生成速度从 55.9 升至 102.8 tok/s。这组数字说明专家计算在该负载上的分量，也给出了与最终节点测试不同的测量条件。

多轮负载还会在同一步里混入很长的预填充和很短的解码。团队对至少 8 MB 的预填充 all-reduce 通信使用 INT6 压缩，含 12K 个预填充 token 的混合步从 533 毫秒缩到 469 毫秒。另一处调整发生在投机解码：验证的草稿越长，可能一次接受的 token 越多，验证成本也越高。ZOE 用草稿置信度和实测成本选验证长度，再用 MI300X 双卡的参考曲线约束启动时的成本估计。192 个会话的一小时对照中，仅修正估计就把慢端速度从 36.2 提到 41.8 tok/s。

## 哪些加速能通过质量检查

缩短一次通信的时间很容易测，改变模型分布则可能要到多步生成后才暴露。团队固定输入与后续 token，逐项比较有损改动前后的对数概率。INT6 通过，进一步压到 INT4 的候选没有通过。针对稠密层权重，早期按块最大值重算浮点缩放系数引入了舍入误差；改用二的幂作为共享缩放系数后，重编码才能精确保持原检查点的权重值。最终整栈在作者的 AIME25 测试中为 240/240，基线为 238/240。这个任务得分与逐项概率检查回答的是不同层次的正确性问题。

## 为什么把工作点放在 128 个会话

在一小时本地回放中，128 个会话同时满足慢端每用户超过 50 tok/s 和九成请求在一秒内开始生成。升到 256 个会话，慢端仍有 37.5 tok/s，但首 token 延迟的第 90 百分位已到 17 秒。按文中的 token 定价、缓存归一化和满载假设，ZOE 的每 GPU 小时收入估算反而从 5.57 美元升至 7.82 美元。多接请求有利于节点收入，却会让交互用户等待更久。

这些曲线对应单台节点，不含客户端网络耗时，基线固定为 ROCm nightly 的 vLLM 0.33.0rc1。评估其他部署时，最有价值的参照是同一并发下的慢端速度、首 token 延迟和缓存命中条件。附录中的单内核耗时和短时筛选收益各有分母，不能相加得到整栈收益。

Zyphra，2026 年 12 月 11 日。[Optimizing DeepSeek-V4.1-Flash on AMD MI300X](https://www.zyphra.com/our-work/optimizing-deepseek-v4.1-flash-on-amd-mi300x)
