---
date: '2026-12-22'
published: true
layout: article
maintenance: daily-research
translation_source: assistant
writing_source: assistant
id: openrouter-securing-inference-supply-chain-2026-12
title: 2026年12月22日｜OpenRouter 如何核查推理端点的身份与数据保留承诺
lang: zh
source_type: tech
long_read: true
source_url: https://openrouter.ai/blog/announcements/securing-the-inference-supply-chain/
tags:
- inference-serving
- observability
summary: 路由器选中了某个模型，并不意味着它知道供应商实际加载了哪个检查点、是否又转发了请求，或请求结束后谁还能读取提示。OpenRouter 的方案分别收集运行中可观察的行为、定期审计的记录和硬件证明，三者能回答的问题不同。
permalink: /tech/zh/openrouter-securing-inference-supply-chain-2026-12/
published_at: '2026-12-22T12:20:11.594768+08:00'
updated_at: '2026-12-22T12:20:11.594768+08:00'
---
路由器选中了某个模型，并不意味着它知道供应商实际加载了哪个检查点、是否又转发了请求，或请求结束后谁还能读取提示。OpenRouter 的方案分别收集运行中可观察的行为、定期审计的记录和硬件证明，三者能回答的问题不同。

Sasha Blumenfeld · OpenRouter · 2026-12-21 · [Securing the inference supply chain: how OpenRouter tests and audits providers](https://openrouter.ai/blog/announcements/securing-the-inference-supply-chain/)

### 怎么把异常归到一个端点

平台把定时合成请求固定在单个端点，每次使用唯一的一次性标识。请求完成之后若出现对应标识被访问的记录，调查者就能把信号追溯到该端点。请求仍在执行时读取附件可能是正常行为，所以时间边界很重要。公告覆盖 88 家提供商的 1,436 个端点，其中 1,162 个在公开零保留名单。一次触发提供了可调查的行为；一直未触发却不能证明每一份日志都被及时删除。

<a class="note-image-link" href="/assets/images/tech/openrouter-securing-inference-supply-chain-2026-12/official.webp" target="_blank" rel="noopener" aria-label="查看原图 ↗"><img src="/assets/images/tech/openrouter-securing-inference-supply-chain-2026-12/official.webp" alt="端点列表以盾牌标记数据处理层级，调用方可据此收窄可选范围。" loading="lazy"><span class="note-image-action">查看原图 ↗</span></a>

*端点列表以盾牌标记数据处理层级，调用方可据此收窄可选范围。*

### 端点身份需要多种信号

另一组探针观察合成请求的模型行为、传输、时序、缓存和媒体处理。输出看似合理时，其他信号仍可能提示检查点变更、后端混用或未经披露的转发。两个标成独立的端点若共享底层供应商，还会改变运营者对冗余的判断。文章列出了要查的现象和证据种类，未给出检测准确率，因而无法仅凭覆盖端点数推算漏报水平。

### 限制路由集合意味着什么

公告称新的 ZDR 分级于十二月二十四日生效。Verified ZDR 加入独立审计，检查请求路径、日志、缓存、遥测和云配置，持续探针在审计之间运行。TEE 路由进一步检查硬件签发的证明、公布的软件身份及与飞地绑定的密钥，再用该密钥加密请求。平台每隔数分钟复查，超过一小时没有重新验证的密钥会停用。要求 TEE 而无可用端点时会返回 404。调用方因此能将这一失败作为明确的可用性事件处理，而不会在重试过程中悄悄放宽数据处理条件。
