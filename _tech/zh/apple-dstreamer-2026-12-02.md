---
id: apple-dstreamer-2026-12-02
title: 2026年12月3日｜DStreamer 用目标模型接受的前缀训练草稿器
date: '2026-12-03'
lang: zh
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- inference-serving
summary: 并行起草一整窗 token 时，每个位置单独预测得准，并不保证能一次提交很长的前缀。一处早期偏差就会把后面本来正确的位置一起作废。Apple 的
  DStreamer 把这个验证规则写进草稿器的训练目标。
translation_source: assistant-authored paired Chinese/English reading notes
permalink: /tech/zh/apple-dstreamer-2026-12-02/
long_read: true
source_url: https://huggingface.co/apple/dStreamer
published_at: '2026-12-03T08:49:35.559369+08:00'
updated_at: '2026-12-03T08:49:35.559369+08:00'
---
并行起草一整窗 token 时，每个位置单独预测得准，并不保证能一次提交很长的前缀。一处早期偏差就会把后面本来正确的位置一起作废。Apple 的 DStreamer 把这个验证规则写进草稿器的训练目标。

## 共用目标 KV，减少并发请求的常驻状态

轻量适配器直接读取目标模型已经保存的 KV，一次提出多个位置，再由目标模型验证。解码器只采用验证通过的前缀，保留目标解码规则。少了一套独立草稿 KV，长上下文和高并发下可以把更多显存留给目标模型。发布的 Qwen3-4B 非思考聊天权重分两种：八层、四 token 窗口供 vLLM 与 PyTorch 使用；四层加 GRU 头、十六 token 窗口供 Apple silicon 的 MLX 路径使用，两者不能直接互换。

<a class="note-image-link" href="/assets/images/tech/apple-dstreamer-2026-12-02/overview.gif" target="_blank" rel="noopener" aria-label="项目在并发请求上并列展示四种解码路径的生成进度。"><img src="/assets/images/tech/apple-dstreamer-2026-12-02/overview.gif" alt="项目在并发请求上并列展示四种解码路径的生成进度。" loading="lazy"><span class="note-image-action">查看原图 ↗</span></a>

*项目在并发请求上并列展示四种解码路径的生成进度。*

## 为什么需要三段训练

扩散初始化训练适配器并行填窗口，一致性蒸馏让单步草稿接近更充分的生成过程，最后的强化学习奖励目标验证器实际会接受的前缀。越早的预测错误会截断越多可用工作，这个奖励因此与独立逐位置的正确率不同。在线 RLVR 又带来一层变化：策略每轮都在更新，一个固定草稿器会慢慢失配。DStreamer++ 用同一批 rollout 单独更新草稿器，任务奖励更新策略，按更新前策略计算的接受奖励只更新适配器。

## 分开读服务吞吐与训练墙钟时间

Qwen3-4B 在 H100、vLLM 连续批处理下扫描 64–1,024 并发，作者报告在匹配单请求速率时，聚合吞吐相对自回归解码最高为 3.8 倍。在另一组 GPT-OSS-20B、AIME 2025、批量 128 的实验里，最大长度从 2,048 改到 8,192 时，DStreamer 的加速从 2.33 到 2.65 倍，而 DFlash-4 在长设置下内存不足。在线训练的数字另有分母：八张 H100 上 Qwen3 的 4B、8B、14B 模型相对自回归 GRPO 的端到端加速为 1.93–2.15 倍，最终准确率相近。这些数据分别衡量请求容量和训练耗时，也说明为何草稿状态的大小与接受长度必须同时观察。

Apple · 2026-12-02 · [DStreamer: Acceptance-Aligned Diffusion Streaming for High-Throughput Serving and Online RLVR](https://huggingface.co/apple/dStreamer) · [项目技术报告](https://apple-aiml-research.github.io/ml-dStreamer/)
