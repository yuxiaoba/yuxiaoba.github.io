---
id: ergo-sparse-decode
title: 2026年12月23日｜Ergo 在解码时跳过哪些专家权重？
date: '2026-12-23'
lang: zh
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- inference-serving
summary: 在混合专家模型里，路由器已经只让 token 访问部分专家。
permalink: /tech/zh/ergo-sparse-decode/
translation_source: assistant-authored bilingual editorial notes
long_read: true
source_url: https://vllm.ai/blog/2026-12-22-ergo-activation-sparsity
published_at: '2026-12-23T12:21:41.366414+08:00'
updated_at: '2026-12-23T12:21:41.366414+08:00'
---
Roberto L. Castro · 2026-12-22  
[Exploiting Activation Sparsity in Amazon Ergo](https://vllm.ai/blog/2026-12-22-ergo-activation-sparsity)

## 零值能省下哪一次读取？

在混合专家模型里，路由器已经只让 token 访问部分专家。Ergo 的第二层稀疏性出现在已选专家内部：平方 ReLU 让下投影的输入中有 84%–97% 的元素精确为零。下投影原本要为这些通道读权重再相乘。若本步分给同一专家的所有 token 在某个通道都是零，整行权重都可以不读，输出仍等价。这里无需按阈值截断小值，也无需为稀疏性重新训练。实际可跳过的行取决于多个 token 的非零通道并集；单个 token 有很多零，还不足以断定一批请求可以节省多少流量。

## 为什么读更多字节反而更快？

Hopper 上单独的步骤为各专家建立活动行清单，乘法内核利用软件解量化把不同缩放组的行打包。Blackwell 能做原生块缩放运算，却要求每个块的比例因子布局符合张量核心约定。简单跳过空行并不能把不同组的有效行塞进同一个块。作者在载入模型时重编码权重，使乘法可以重新紧密排列活跃行。在 B300、batch 16 的比较中，8 位稀疏路径每步读 82 MB，多于 4 位方案的 45 MB，但送进张量核心的行从约 33,000 降到 10,000。密集方案仍需读 146 MB。三个数字解释了为什么减少访存和提高有效计算比例要一起衡量。

## 什么负载会切回密集路径？

在 B200 的 AgentX 编程负载上，4–32 个并发会话的每用户解码速度提高 7%–10%。随机提示的最高提升是 16%，不能替代 AgentX 的实测。并发增大后，更多 token 被路由到同一专家，非零行并集扩大，还要支付建表与打包成本。原型默认在每步超过 64 个 token 时切回密集路径，草稿 token 也计入。作者提高门槛寻找交叉点，在输入输出各 1,024 token 的随机负载下，密集路径在 96–128 个并发请求之间反超。前一个门槛按步内 token 计，后一个按并发请求计，两者不能当作同一个参数。
