---
date: '2026-12-17'
lang: zh
published: true
layout: article
maintenance: daily-research
translation_source: assistant-authored bilingual notes
id: letta-swarm-harnesses
title: 2026年12月17日｜四个并行 worker 怎样共同优化 vLLM
source_type: tech
source_url: https://www.letta.com/blog/swarm-harness/
long_read: true
tags:
- multi-agent
- inference-serving
summary: 在固定的八卡 B300 回放中，独立上下文、共享记忆和混合模型改变了 vLLM 优化的搜索结果。
permalink: /tech/zh/letta-swarm-harnesses/
published_at: '2026-12-25T08:47:23.970889+08:00'
updated_at: '2026-12-25T08:47:23.970889+08:00'
---
单个编码智能体每尝试一种优化，就会把假设、改动和失败结果写进后续上下文。这个历史避免重做，也会让下一次探索继续围着同一个思路转。Letta 在同一个推理引擎快照上比较单智能体、同模型团队和混合模型团队。评估对象是它们交付的引擎运行得有多快，借此观察增加独立上下文是否改变搜索结果。

## 哪些记忆共享，哪些留在各自分支

实验的协调者分配方向，四个 worker 从新的上下文和代码分支起步。一个 worker 可以专注通信，另一个可以研究注意力或专家执行，每一步选择不必带上其他人的试错历史。它们能互发消息，并通过基于 Git 的记忆文件系统保存共同需要的发现。协调者既能分享已验证的线索，也能让其他分支在不继承长对话的情况下继续探索。

这种组织方式的代价是信息需要有选择地传递。一个 worker 发现某项改动提高吞吐量，其他 worker 需要知道它在哪个基线和负载上有效；分享它的完整上下文又会削弱独立探索。原文展示了各线程尝试的优化方向，将保留与放弃的尝试区分开来。这些轨迹解释了团队为何认为上下文多样性有帮助，但仅凭这组对照还无法分解并行计算量、共享记忆和模型差异各自的贡献。

## 用固定请求回放衡量交付的代码

每次实验给一台八卡 B300 节点，由智能体修改固定版本的 vLLM，为 DeepSeek-V4.1-Flash 提升解码速度，权重和精度固定。团队回放同一组 170 条 AgentX 请求，检查输出一致且延迟没有退化。这样，一个分支不能只靠降低数值精度换取更好的速度数字。这里的提速分母是初始 vLLM 配置，跟 worker 生成代码的速度属于不同指标。

六小时后，单 Opus 5.5 的改动带来 3.7% 解码提速；四个 Opus worker 达到 7.7%，四个 Gemini 4 Carbon worker 达到 7.9%。保持 Opus 协调者，并将 worker 换成两个 Opus 加两个 Carbon，得到 11.5%。十二小时比较中，纯 Opus 团队达到 11.7%，单 Opus 为 5.0%。作者对每条六小时曲线只运行一次。相同墙钟时间也允许多个 worker 同时消费模型调用，因此不能由 11.5% 推出等成本条件下的期望收益。

## 从搜代码转到读历史轨迹

在 FrontierMemory v1.2 上，worker 分读既有轨迹，再把学到的内容合并进后续任务可用的持久记忆。Letta Dream 配合 Fable 5.2 得到 82.2%，配 Gemini 4 Neon 和 Opus 5.5 时分别为 73.3% 和 66.7%。这为并行读取历史资料提供了另一类任务证据。它与优化 vLLM 有共同的设计问题：哪些发现值得写回共享记忆，哪些过早的判断应留在局部分支。两组任务的指标不同，不能把记忆得分当成解码优化的第二次重复实验。

Letta · 2026-12-16 · [Swarm Harnesses](https://www.letta.com/blog/swarm-harness/)
