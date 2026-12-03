---
id: grafana-agento11y-2026-12-02
title: 2026年12月3日｜从本地工具调用追查编码 Agent 的操作
date: '2026-12-03'
lang: zh
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- observability
- coding-agents
summary: 一条命令失败后，工程师需要知道哪个 Agent 在哪个工作区发起了它、调用了哪个工具、随后收到了什么。若 Claude Code、Cursor 和
  Codex 各自把历史留在不同位置，单看模型账单回答不了这些问题。Grafana Labs 的 agento11y 从开发者机器上的会话入手。
translation_source: assistant-authored paired Chinese/English reading notes
permalink: /tech/zh/grafana-agento11y-2026-12-02/
long_read: true
source_url: https://grafana.com/blog/agento11y-open-source-safety-and-observability-for-local-coding-agents-by-grafana-labs/
published_at: '2026-12-03T08:49:35.559369+08:00'
updated_at: '2026-12-03T08:49:35.559369+08:00'
---
一条命令失败后，工程师需要知道哪个 Agent 在哪个工作区发起了它、调用了哪个工具、随后收到了什么。若 Claude Code、Cursor 和 Codex 各自把历史留在不同位置，单看模型账单回答不了这些问题。Grafana Labs 的 agento11y 从开发者机器上的会话入手。

## 从工作区汇总回到具体会话

开发者通过本地 CLI 启动 Agent，会话写入本机存储；内置导入器还可回填此前 90 天的历史。本地界面把工作区、token、估算成本和会话关联起来。工具视图可按 MCP 工具列出调用、失败和相关会话，进而查看请求和返回值。这样可以从「这个仓库用了很多 token」进一步追问，到底是高频访问哪个工具，还是同一调用反复失败。回填的数据只能描述已记录的历史，无法为过去的操作补上执行前检查。

<a class="note-image-link" href="/assets/images/tech/grafana-agento11y-2026-12-02/overview.png" target="_blank" rel="noopener" aria-label="工具视图将调用次数和失败关联到具体会话。"><img src="/assets/images/tech/grafana-agento11y-2026-12-02/overview.png" alt="工具视图将调用次数和失败关联到具体会话。" loading="lazy"><span class="note-image-action">查看原图 ↗</span></a>

*工具视图将调用次数和失败关联到具体会话。*

## 执行前的拦截与记录时的脱敏

守护进程向接入的 Agent 提供统一规则。对包含凭据的文本，脱敏可以保留错误上下文，同时遮蔽识别出的敏感值；对命中受保护文件或破坏性操作的工具调用，可以在执行前拒绝，并把原因返回给模型。规则包列出支持的匹配范围，开发者还可对保存的策略进行无执行测试。这类检查依赖调用是否经过受控接口、输入是否命中规则；文中没有提供跨 Agent 的全量误拦率与漏拦率。

## 团队能看到的范围与成本数字的含义

开发者可选择向团队视图转发元数据。默认转发内容包括模型、token、工具名、耗时和估算费用，提示、回复及工具输出保存在本地。分支视图把会话与合并状态关联，便于从总量回看工作去了哪里，但分支合并不等于改动质量，估算费用也不等于账单。原文引用的泄密比例来自外部研究，不能用来衡量本工具的拦截效果。实际可核验的贡献是将本地会话、策略决策和调用记录放到同一条调查路径。

Ivana Huckova, Jack Gordley, Alexander Akhmetov · 2026-12-02 · [agento11y: open source safety and observability for local coding agents, by Grafana Labs](https://grafana.com/blog/agento11y-open-source-safety-and-observability-for-local-coding-agents-by-grafana-labs/)
