---
id: nacra-control-plane
title: 2026年12月19日｜Nacra 如何让 worker 失败后只提交一次试验结果
date: '2026-12-19'
lang: zh
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- agent-reliability
- systems-reliability
summary: 带 epoch 的租约、任务版本与判定权限如何保护重试后的评测记录。
permalink: /tech/zh/nacra-control-plane/
translation_source: assistant
editorial_status: source-checked
long_read: true
source_url: https://github.com/mendotaAI/nacra
published_at: '2026-12-19T08:51:02.463797+08:00'
updated_at: '2026-12-19T08:51:02.463797+08:00'
---
带 epoch 的租约、任务版本与判定权限如何保护重试后的评测记录。

## 先决定谁有权提交

长时间运行的评测 worker 与控制面失联后，任务可能已经派给另一台机器。旧 worker 随后恢复，若两份结果都计入评测，成功率就会失真。Nacra 将运行、租约、判定和决策交给单一控制进程，用 SQLite WAL 和只追加事件记录保存状态。任务重派时进入新的 epoch，旧租约迟到的提交会被拒绝；相同操作 ID 的重试则去重。这里保证的是提交权唯一，不能据此认为计算只执行过一次。

## 测试版本决定哪些旧证据仍有效

任务按逻辑子树版本化，修改某道题的测试集会使依赖旧测试的试验过期；单独编辑参考解答则可保留有效轨迹。控制器可通过 MCP 规划试验、检查 rollout 并提出判定，但批准和最终确认由具有相应权限的人执行。这让“当时跑出了什么”和“后来如何解释该结果”能够分开追踪，尤其适合测试规则会持续修改的智能体评测。



<a class="note-image-link" href="/assets/images/tech/nacra-control-plane/figure.png" target="_blank" rel="noopener" aria-label="查看原图 ↗"><img src="/assets/images/tech/nacra-control-plane/figure.png" alt="控制面持有判定与租约，worker 通过独立适配器执行任务。" loading="lazy"><span class="note-image-action">查看原图 ↗</span></a>

*控制面持有判定与租约，worker 通过独立适配器执行任务。*

## 控制面基准的分母

项目报告单个 nacrad、SQLite 完全同步、六个执行槽和三个以 1 Hz 查询的读者，在 40 分钟持续测试中每分钟提交 344 次。这个数字衡量状态持久化与并发读者共存时的试验提交速率，不能换算成模型每秒生成多少 token。项目同时将 rollout 压缩存储与可重建的查询目录分开，允许评测控制状态和训练扫描路径各自优化。单进程基准尚未回答多控制面故障转移时的性能。

仓库快照 · mendotaAI · 2026-12-19 · [Nacra: Open-Source Control Plane for Agent Evaluation and RL Environments](https://github.com/mendotaAI/nacra/tree/db693c99b6624089cb7052a8ada321b3576773cf)
