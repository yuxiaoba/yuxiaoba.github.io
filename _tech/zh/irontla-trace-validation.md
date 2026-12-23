---
id: irontla-trace-validation
title: 2026年12月23日｜更换 TLA+ 检查器后，怎样核对反例？
date: '2026-12-23'
lang: zh
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- systems-reliability
summary: Specular 的集成把 IronTLA 作为可选后端，TLC 仍为默认。
permalink: /tech/zh/irontla-trace-validation/
translation_source: assistant-authored bilingual editorial notes
long_read: true
source_url: https://github.com/specular-org/Specular
published_at: '2026-12-23T12:21:41.366414+08:00'
updated_at: '2026-12-23T12:21:41.366414+08:00'
---
Specular Team · 2026-12-21  
[Specular: An agentic tool for finding deep bugs in system code using TLA+ (with IronTLA)](https://github.com/specular-org/Specular)

## 可替换的是求解后端，验收对象是规约

Specular 的集成把 IronTLA 作为可选后端，TLC 仍为默认。对于分布式系统规约，采用另一实现的价值之一，是能够用相同模型和配置比较检查结果。但是，进程正常完成、退出码表示违反不变量、以及给出的状态序列确实证明了违反，是三个不同层次。12 月 21 日合入的后端改动已经覆盖错误码传播和不支持选项的处理。它解决的是接口兼容，单凭接通后端还不能判定每条反例都成立。

## 复核要匹配状态序列和不变量

后续合入的复核改动将另一个检查器产生的违反报告送给 TLC，以原始规约和配置复核。确认的条件不仅是某次搜索也发现了错误，还要指向相同不变量和相同的状态序列。这样评审者看的仍是同一条证据。如果 TLC 无法确认，工具发出警告并保留原退出码。这种设计保留了两方结果，避免把后端分歧自动转写成规约正确或规约错误。

## 十个配置里的一条不一致

项目在十个配置上比较三个可选后端。各有五个无违反的运行跳过复核。WarpSpec 与 Manyan 各五条反例全部得到确认，IronTLA 的五条中四条确认、一条未确认。该例的九个状态可由 TLC 重放，却没有触发所报不变量。这说明“序列能重放”还弱于“序列见证了违反”。测试规模很小，无违反的运行又不触发这项检查，因此这组数据既不能用来排名后端，也不能证明任何后端不会遗漏反例。

[IronTLA backend PR](https://github.com/specular-org/Specular/pull/320) · [TLC trace confirmation PR](https://github.com/specular-org/Specular/pull/343)
