---
id: primeintellect-intellect-4-2026-12
title: 2026年12月21日｜INTELLECT-4 怎样把数万条长会话接到同一个训练循环
date: '2026-12-21'
lang: zh
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- inference-serving
- multi-agent
summary: 双向 KV 传输让新一轮对话复用上一轮生成的状态；版本上限和按需拉取样本则让慢任务有机会完成。24 卡消融展示了吞吐与轮次延迟不同步的过程。
long_read: true
source_url: https://www.primeintellect.ai/blog/intellect-4
translation_source: assistant
permalink: /tech/zh/primeintellect-intellect-4-2026-12/
published_at: '2026-12-21T08:37:50.701105+08:00'
updated_at: '2026-12-21T08:37:50.701105+08:00'
---
一个编码智能体可能正在跑测试，另一个已经要求模型读取测试结果。两者都属于进行中的轨迹，但只有后者此刻需要 GPU。Prime Intellect 在 12 月 18 日发布的 INTELLECT-4 把这一区别落实到训练系统里。模型从 DeepSeek-V4-Flash 基座出发，总参数 284B、每 token 激活 13B，支持 1M 上下文。它与可委派子任务、压缩上下文的递归语言模型执行环境共同训练。长会话的工程问题横跨推理和训练：先要让每一轮少算重复前缀，再决定训练器能接收多旧的样本。

## 把一条轨迹留在执行它的工作进程

编排器把任务派给环境工作进程。工作进程通过推理服务逐轮请求模型，在隔离沙箱中执行工具。任务结束后，token 级样本暂存在工作进程，编排器只接收分数和引用。训练器各个计算进程按引用直接拉取所需样本，避免长轨迹都绕经编排器。训练一步结束，权重按层汇集、广播，推理引擎收到一层就重新量化一层，以最大单层的临时空间完成更新。

这样的异步设计容许快任务先回流，也让慢任务跨越多次更新。系统给派发的轨迹标记策略版本，落后当前超过 64 步则丢弃。实际 RL 使用 192 张 B200 训练、264 张 B200 推理，9.5 天完成 1,130 步，处理超过 500 万条 rollout。系统内同时进行的轨迹超过两万条，其中包括仍在等待工具结果的任务。

## 上一轮生成的状态怎样回到预填充端

推理服务把预填充和解码放到不同节点，使长提示的处理不会长期占用正在解码的引擎。会话首轮由路由器选择负载较低的一对引擎，后续轮次尽量返回同一对。只做单向 KV 传输时，预填充端把提示状态交给解码端，却缺少解码中新生成部分的状态。工具返回一行结果后再提问，系统就可能为一大段旧上下文重新付费。

解码端为结束轮次的 KV 保留 480 秒租期，下一轮预填充通过 NIXL 读回旧状态，只计算新增文本。若使用投机解码，复用范围限于已经接受的 token。作者报告跨轮约 99% 的提示 token 得到复用。路由器还能把专家路由信息并入记录，使训练端能够重放推理时的选择。

<a class="note-image-link" href="/assets/images/tech/primeintellect-intellect-4-2026-12/session.png" target="_blank" rel="noopener" aria-label="INTELLECT-4 的跨轮 KV 回读与四阶段推理消融"><img src="/assets/images/tech/primeintellect-intellect-4-2026-12/session.png" alt="INTELLECT-4 的跨轮 KV 回读与四阶段推理消融" loading="lazy"><span class="note-image-action">查看原图 ↗</span></a>

*从左图的解码端沿回读箭头返回预填充端，可以看到下一轮省下的工作。右图给出相同硬件上逐项加入优化后的每卡输出速率。*

## 吞吐翻倍时，尾部的等待也可能增加

报告用 24 张 B200（一台预填充节点、两台解码节点）做多轮服务消融。基础配置在可持续的 400 会话下，每卡每秒输出 462 token，轮次延迟 p90 为 10.9 秒。加上双向传输后，1,300 会话下达到 992 tok/s/GPU，此时 p90 升到 21.9 秒。把路由信息存入 KV 缓存、再优化主机端路径后，在相同 1,300 会话下达到 1,561 tok/s/GPU，p90 回落到 9.4 秒。最终的 3.37 倍是同硬件不同可承载负载的吞吐比；中间那一行尤其能说明为什么要一起看延迟和并发。

运行时控制器也用两种信号调节在途轨迹数：增加并发是否仍带来输出吞吐，以及等待引擎处理的请求占在途轨迹的比例。正在执行外部工具的轨迹不会被计为引擎排队。若完成的轨迹已多到训练器来不及消费，控制器停止加量，以免样本在缓冲区内变旧。DeepSWE 上最高推理力度的成绩从 38.0% 升至末五个检查点平均 56.6%，是整个后训练流程的结果。推理消融给出了各环节的服务成本，不能从该任务分数中单独分离缓存策略的贡献。

Prime Intellect Team · 2026 年 12 月 18 日  
[INTELLECT-4](https://www.primeintellect.ai/blog/intellect-4)
