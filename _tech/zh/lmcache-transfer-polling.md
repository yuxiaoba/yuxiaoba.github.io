---
id: lmcache-transfer-polling
title: 2026年12月24日｜数据已到，为什么调度器还要再等一步
date: '2026-12-24'
lang: zh
published: true
layout: article
maintenance: daily-research
translation_source: assistant
tags:
- inference-serving
- observability
summary: LMCache 的一次修复针对一段容易漏测的时间：KV 数据可能已经可用，而 vLLM 调度器还不知道这个请求可以运行。对一个正等首 token
  的请求，这段时间和传输本身一样真实。
source_type: tech
long_read: true
source_url: https://github.com/LMCache/LMCache/pull/7450
permalink: /tech/zh/lmcache-transfer-polling/
published_at: '2026-12-24T08:56:42.147583+08:00'
updated_at: '2026-12-24T08:56:42.147583+08:00'
---
LMCache 的一次修复针对一段容易漏测的时间：KV 数据可能已经可用，而 vLLM 调度器还不知道这个请求可以运行。对一个正等首 token 的请求，这段时间和传输本身一样真实。

## 一次检查为什么会错过完成通知

旧的多进程连接器在 worker 把本步 GPU 工作排入队列后检查已完成的加载。如果加载恰好在 GPU 计算期间结束，检查已经过去，调度器可能晚一到两步才收到通知。整条时间线至少有三个时间戳：加载完成、worker 观察到完成、调度器收到结果。仅用搬了多少字节或链路带宽解释 TTFT，会漏掉最后一段。

## 在送出本步结果之前再检查

PR 借用 vLLM 新增的连接器钩子。只要还有待完成加载，worker 在本步 GPU 工作结束、返回结果之前再检查一次。已有接口确保同一次完成只报告一次。在默认单卡 uni 执行器中，这就是全部额外动作；mp 执行器还可在步间以 0.4 毫秒为间隔轮询，原实验没有测这个分支。LMCache 多进程连接器和 vLLM 的 mp 执行器是两个不同的开关。

## 哪些请求少等了 50 毫秒

作者用单张 L40S、vLLM 0.35.0rc1、Qwen2.5-7B-Instruct 的 dummy 权重，预热 40 个会话后按 1 QPS 发出 8K–30K 输入的后续请求，按关、开、开、关重复同一序列。对确实从 LMCache 加载的请求，worker 平均观察时间只从 83 降到 80 毫秒，调度器观察时间从 132 降到 80 毫秒，TTFT 中位数从 265 降到 215 毫秒。其他请求没有一致方向，平均 token 间隔维持 30.5–30.7 毫秒。这组对照把收益定位到完成通知的时机；多卡及真实权重下的服务吞吐仍需另测。

theminjunchoi · 2026-12-14 · <a href="https://github.com/LMCache/LMCache/pull/7450">[MP] Let vLLM poll for finished transfers between steps</a>
