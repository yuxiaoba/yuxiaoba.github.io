---
id: vllm-suffix-decoding-mrv2
title: 2026年12月2日｜vLLM 如何在 GPU 上从历史回复起草下一段
date: '2026-12-02'
lang: zh
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- inference-serving
summary: 代码修改、结构化输出与多轮对话常会复用已有 token 序列。后缀解码利用这种重复，直接把相同片段之后出现过的 token 作为草稿，再交目标模型验证。旧版
  vLLM 每步把最新 token 送回主机查询后缀树，必须关闭异步调度。Model Runner V2 要让 CPU 提前调度下一轮，关键改动便是把检索和草稿状态一起留在设备上。
translation_source: assistant
permalink: /tech/zh/vllm-suffix-decoding-mrv2/
long_read: true
source_url: https://vllm.ai/blog/2026-11-30-suffix-decoding-mrv2
published_at: '2026-12-02T08:46:35.365429+08:00'
updated_at: '2026-12-02T08:46:35.365429+08:00'
---
代码修改、结构化输出与多轮对话常会复用已有 token 序列。后缀解码利用这种重复，直接把相同片段之后出现过的 token 作为草稿，再交目标模型验证。旧版 vLLM 每步把最新 token 送回主机查询后缀树，必须关闭异步调度。Model Runner V2 要让 CPU 提前调度下一轮，关键改动便是把检索和草稿状态一起留在设备上。

Nishant Revur · 2026-11-30 · [Suffix Decoding on the GPU: Draft-Model-Free Speculation in vLLM's Model Runner V2](https://vllm.ai/blog/2026-11-30-suffix-decoding-mrv2)

## 两份历史提供候选

一条路径在当前请求自己的提示与输出中找最长匹配，再取当时的后续 token。另一条路径将已完成回复写入 GPU 环形缓冲区，默认容纳一百万 token。索引按前两个或前四个 token 散列，每桶各保留八个位置，因此一次查询至多检查 16 个跨请求候选。内核回看实际 token 确认匹配长度，哈希碰撞或已覆盖的旧数据自然失去支持。频次投票帮助选出后续片段；目标模型仍负责接受或拒绝，结果不由缓存里的旧回复决定。

## 定宽草稿不必全长验证

固定槽位便于 CUDA 图重放和异步执行；匹配不足时用最近的采样 token 填充，若把所有槽位都送去验证，高并发下就会浪费大量目标模型计算。实现按来源、匹配长度桶及草稿位置统计实际接受数，平滑计数并定期减半，让旧流量的影响逐渐消退。验证器据此结合当批的成本裁短尾部。张量并行的各个 rank 按相同顺序摄入已完成请求，用整数计数维护相同状态，因而生成候选时无需额外集合通信。

## 高并发时，省下哪一段等待

作者在单张 L4 上测试 BF16 的 Qwen2.5-1.5B 和 7B，贪心解码最多 256 个输出 token，输入混合聊天、数学、代码编辑及模板 JSON 等请求。相同注意力后端下，v0.34.0 配合自适应验证，相对 v0.33.0 旧实现直到 64 并发的离线吞吐为 1.05–1.22 倍，128–256 并发为 1.19–1.33 倍。主机同步、调度器和验证长度一起变化，因此整机速度比不能归因于哈希查找本身。高重复流量提供候选，负载高时少验证不可靠尾部，才让两端成本同时下降。

<a class="note-image-link" href="/assets/images/tech/vllm-suffix-decoding-mrv2/vllm-suffix-decoding-mrv2.png" target="_blank" rel="noopener" aria-label="两种 Qwen 模型分别按并发画出相对关闭投机的吞吐，便于辨认高负载转折。"><img src="/assets/images/tech/vllm-suffix-decoding-mrv2/vllm-suffix-decoding-mrv2.png" alt="两种 Qwen 模型分别按并发画出相对关闭投机的吞吐，便于辨认高负载转折。" loading="lazy"><span class="note-image-action">查看原图 ↗</span></a>

*两种 Qwen 模型分别按并发画出相对关闭投机的吞吐，便于辨认高负载转折。*

## 写入语料库的成本也要算在服务路径里

回复结束后，要在释放请求槽位前写入环形语料库。若一批完成的回复比整个环还长，程序会跳过本批内稍后必定被覆盖的位置，避免多份写入竞争同一槽。在默认容量下，256 份各 4,096 token 的回复一并写入耗时 0.57 毫秒。提议本身在 1–256 个请求的批量上使用 11–34 微秒 GPU 时间，但目前起草器没有使用 CUDA 图，4K 上下文里每步实际约 90 微秒。对低延迟单流应用，区分设备内核运行与整步启动成本尤其重要。
