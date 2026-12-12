---
id: grafana-o11y-1-flash
title: 2026年12月12日｜O11y-1 Flash 如何学会沿着遥测信号调查
date: '2026-12-12'
lang: zh
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- observability
- agent-reliability
summary: 写出合法查询和查明事故之间，隔着一串现场判断：有哪些信号可用，服务名对应哪个标签，一次空结果究竟说明服务没问题，还是查错了数据源。Grafana
  将这些中间动作作为训练材料，并用连续三次能否完成同一任务衡量稳定性。
translation_source: assistant-authored paired Chinese/English reading notes
permalink: /tech/zh/grafana-o11y-1-flash/
source_url: https://grafana.com/blog/introducing-grafana-o11y-1-flash/
long_read: true
published_at: '2026-12-12T08:47:42.816593+08:00'
updated_at: '2026-12-12T08:47:42.816593+08:00'
---
写出合法查询和查明事故之间，隔着一串现场判断：有哪些信号可用，服务名对应哪个标签，一次空结果究竟说明服务没问题，还是查错了数据源。Grafana 将这些中间动作作为训练材料，并用连续三次能否完成同一任务衡量稳定性。

## 从工作会话中抽取训练回合

Grafana Assistant 在合成遥测环境里执行内部任务。选出的会话保留工具定义、调用参数、返回结果和后续步骤，有些还包含视觉证据。用于 LoRA 微调 Qwen3.8-27B 的 11,976 个样本按助手回合计数，一段多步调查可以贡献多个样本。这样，模型既看到调用工具前有什么信息，也看到上一步返回的数据如何改变下一次选择。模型发布 BF16 和 FP8 权重，沿用基座的 Apache 2.0 许可。

## 同一个任务连续做对三次

公开 o11y-bench 的 64 个任务涉及仪表盘、查询和调查。每项运行三次，三次全对才计入分子。BF16 微调模型通过 52 项，基座在官方榜单上的最好结果为 41 项，分别是 81.3% 和 64.1%。两者使用相同任务、评分配置、推理档位和采样温度 1.0，但由不同服务商运行。因此不能把全部差距精确归因于微调权重。部分任务出现回退，总数也无法说明哪类生产事故最容易改善。

<a class="note-image-link" href="/assets/images/tech/grafana-o11y-1-flash/figure.png" target="_blank" rel="noopener" aria-label="查看原图"><img src="/assets/images/tech/grafana-o11y-1-flash/figure.png" alt="横轴为模型规模，纵轴为三次全对的任务比例；同为 27B 的两个点对应微调前后。" loading="lazy"><span class="note-image-action">查看原图 ↗</span></a>

*横轴为模型规模，纵轴为三次全对的任务比例；同为 27B 的两个点对应微调前后。*

## 自托管改变了哪些运行条件

推理服务负责生成下一步动作，支持 MCP 的智能体运行时负责调用工具，Grafana MCP server 通过限定权限的服务账户接触实际数据。这三处边界决定了模型能看到什么、能改什么，以及错误查询会造成什么后果。FP8 检查点在磁盘上约 30.9 GB，运行时还要为上下文、并发和框架开销留空间。Grafana 对 FP8 做了保真和功能检查，发布时尚未完成全套 o11y-bench；52 项三次全对的结果只属于 BF16。

Sean Porter · Grafana Labs · 2026-12-10 · [Introducing Grafana O11y-1 Flash: an open weight model for OSS observability](https://grafana.com/blog/introducing-grafana-o11y-1-flash/)
