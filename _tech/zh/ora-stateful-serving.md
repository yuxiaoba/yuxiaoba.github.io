---
id: ora-stateful-serving
title: 2026年12月23日｜SGLang 如何为长时间视觉会话保留状态
date: '2026-12-23'
lang: zh
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- inference-serving
summary: Ora 的服务接口把 6 Hz 重规划与 30 Hz 目标序列联系起来：模型每轮只需生成五个动作 token，由冻结解码器转换为随后五个时刻的目标。
permalink: /tech/zh/ora-stateful-serving/
translation_source: assistant-authored bilingual editorial notes
long_read: true
source_url: https://docs.sglang.io/cookbook/autoregressive/Amazon/Ora
published_at: '2026-12-23T12:21:41.366414+08:00'
updated_at: '2026-12-23T12:21:41.366414+08:00'
---
SGLang · 2026-12-22（项目公告）  
[Amazon Ora](https://docs.sglang.io/cookbook/autoregressive/Amazon/Ora)

## 一次动作更新对应两种时间尺度

Ora 的服务接口把 6 Hz 重规划与 30 Hz 目标序列联系起来：模型每轮只需生成五个动作 token，由冻结解码器转换为随后五个时刻的目标。服务端每次重规划约有 166.7 毫秒预算，同时还要接收图像、预填充视觉 token，有时要生成推理文本。把单步解码的中位耗时直接换算成稳定可服务的客户端数量，会漏掉这些阶段，以及多客户端同时提交造成的排队。

## 清除注意力缓存时保留什么？

一个长会话累计可以超过百万 token，持续追加每帧的全注意力 KV 会超过模型的位置窗口。原生会话接口区分短暂观测与需要保留的推理回合，选择性释放全注意力页，同时让 Gated DeltaNet 的 24 份递归状态继续吸收每一步。写入下一个短暂回合时，从保留前缀的终点重新分配三轴 M-RoPE 位置。仅把文本游标往回挪并不能实现这三种语义；全注意力内容、递归状态和位置三者必须分别维护，每个客户端也要持有自己的状态。

## 怎样证明回收没有串会话？

文档将部分和完全驱逐与显式选择注意力、连续递归状态的 eager 参考实现比较，16/16 项贪心输出匹配。另一组在 B200 的确定性推理配置下，对照单独运行与 4、6 客户端并发，1,770 个 token 全部一致。50 步长跑进一步比较驱逐与不驱逐后的延迟漂移。三组检查各自验证不同性质：当前步能否复现参考、其他会话会不会改变结果、持续运行是否积累额外成本。确定性配置的逐位一致性不能直接外推为默认 FP4 快速路径的逐位保证。
