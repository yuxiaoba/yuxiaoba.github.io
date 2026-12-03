---
id: mindlab-multi-lora-sglang-2026-11-26
title: 2026年12月3日｜跨 LoRA 复用前缀，需要先固定哪些状态
date: '2026-12-03'
lang: zh
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- inference-serving
summary: 同一份系统提示交给十六个专用适配器，通常会留下十六份互不可见的缓存。Mind Lab 在 DeepSeek-V4.1-Flash 上从状态来源入手，找出哪些
  KV 可以共享、哪些必须按请求重建，并在 SGLang 的解码路径中处理两者。
translation_source: assistant-authored paired Chinese/English reading notes
permalink: /tech/zh/mindlab-multi-lora-sglang-2026-11-26/
long_read: true
source_url: https://www.mindlab.im/updates/toward-zero-cost-scaling-of-multi-lora-serving-on-causal-encoder-decoder-models
published_at: '2026-12-03T08:49:35.559369+08:00'
updated_at: '2026-12-03T08:49:35.559369+08:00'
---
同一份系统提示交给十六个专用适配器，通常会留下十六份互不可见的缓存。Mind Lab 在 DeepSeek-V4.1-Flash 上从状态来源入手，找出哪些 KV 可以共享、哪些必须按请求重建，并在 SGLang 的解码路径中处理两者。

## 可共享状态的边界

因果编码器产生持久的全局 KV。团队冻结编码器和第 20 层写入 KV 的投影，只将 LoRA 加在解码侧。这样，在相同 token 前缀上切换适配器仍能得到相同的持久 KV，缓存查找便可跨适配器命中。解码侧的局部滑窗仍带有适配器差异，需要在现有验证步骤中重建提示末尾。若适配器改变了负责写全局 KV 的投影，这个共享条件也随之消失。

<a class="note-image-link" href="/assets/images/tech/mindlab-multi-lora-sglang-2026-11-26/overview.png" target="_blank" rel="noopener" aria-label="底行的预填充池只运行编码器层，短滑窗状态在解码端分段重建。"><img src="/assets/images/tech/mindlab-multi-lora-sglang-2026-11-26/overview.png" alt="底行的预填充池只运行编码器层，短滑窗状态在解码端分段重建。" loading="lazy"><span class="note-image-action">查看原图 ↗</span></a>

*底行的预填充池只运行编码器层，短滑窗状态在解码端分段重建。*

## 无适配器的预填充如何接到混合解码

预填充实例仅装入第 0–19 层，把压缩 KV 传给带完整模型与常驻适配器槽位的解码实例。两侧由此可以独立配比。在一个混合批次内，每个 token 都有各自的适配器编号。FusedMoL 在消费低秩更新的计算内核中直接应用相应权重，避免为每个 token 先向显存复制权重、逐投影再发一个内核。常驻槽固定了图的形状；第十七种适配器到达而十六槽全忙时，请求要等待可用槽。

## 约一千 RPM 的回放测到了什么

一个单元用四张 GPU 预填充、另四张解码。作者将同样的 3,074 条生产聊天请求以目标 1,000 RPM 重放，一组只用基座，另一组轮流分给十六个适配器。提示长度中位数约 140K，范围 4K–373K；各臂去掉启动段与结束段后比较稳态。十六适配器约为 989–998 RPM，与基座差异在跨运行波动内。设定了到达速率，这一结果说明系统能跟上这批长前缀流量，尚不能据此推出最大容量完全相同。

## 解码税仍可在单步中观察到

控制批量后，十六个同时活跃的适配器相对单适配器使解码步耗时增加约 6.8%–13.4%。单适配器可以在 L2 中反复访问同一份权重，多适配器的读操作分散到不同权重平面。长前缀的共享足以让回放完成速率看起来持平，但每 token 延迟仍会暴露解码端的局部性损失。这是解读「零成本扩展」时需要同时看的两项测量。

Smith Li, Song Cao, Yuhua Zhou, Kieran Liu, Adrian Zhou, Andrew Chen, Pony Ma, Mind Lab · 2026-11-26 · [Toward Zero-Cost Scaling of Multi-LoRA Serving on Causal Encoder–Decoder Models](https://www.mindlab.im/updates/toward-zero-cost-scaling-of-multi-lora-serving-on-causal-encoder-decoder-models)
