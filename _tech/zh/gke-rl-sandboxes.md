---
id: gke-rl-sandboxes
title: 2026年12月19日｜百万沙箱的 28 秒启动与持久化测试测了什么
date: '2026-12-19'
lang: zh
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- systems-reliability
summary: 两种 GKE 基准分别测量编排上限和持久化镜像工作负载下的尾延迟。
permalink: /tech/zh/gke-rl-sandboxes/
translation_source: assistant
editorial_status: source-checked
long_read: true
source_url: https://cloud.google.com/blog/topics/ai-infrastructure/scaling-agent-substrate-on-gke-1m-rl-sandboxes-in-28s
published_at: '2026-12-19T08:51:02.463797+08:00'
updated_at: '2026-12-19T08:51:02.463797+08:00'
---
两种 GKE 基准分别测量编排上限和持久化镜像工作负载下的尾延迟。

## 把短生命周期对象移出 Pod 调度路径

同步 RL 要等慢 rollout 结束才能更新，异步训练则可能因等待而使用过旧的样本。Google Cloud 在 GKE 上为沙箱建立独立的 actor 控制面。Kubernetes 管理宿主节点和集群资源，同一宿主上复用多个 gVisor 或 microVM 沙箱，由上层处理创建、暂停和恢复。这样一次工具调用结束后重置环境，无需让 Kubernetes 从头调度一个新 Pod；空闲会话也可以快照后释放内存。

## 两种实验有不同的持久化条件

在启动突发测试中，单集群用不到 28 秒创建一百万个并发沙箱，报告零失败。该次数据库采用临时状态设置，测的是编排路径的上界。另一次模拟多轮 SWE-RL 的实验启用持久提交，使用 628 台 VM、11,800 个 vCPU 和 36,840 个不同镜像。55 TB 是不同镜像的总规模；节点按需读取用到的块，不必提前把整个目录拉到每台机器上。镜像流式插件在文中仍属于预览路径。

“每个 vCPU 上能有多少活跃沙箱”取决于等待占比。任务运行测试、等待结果或停下来准备下一次交互时，控制面仍要保留它的身份和状态，这些时刻却不都消耗一整颗 CPU。报告同时给出 219 万个驻留与 101 万个活跃沙箱，正是为了区别状态规模和当前工作规模。若读者关心训练等待了多久，比总数更接近实际体验的指标是冷启动到第一条指令，以及已有会话恢复的分位数。



<a class="note-image-link" href="/assets/images/tech/gke-rl-sandboxes/figure.png" target="_blank" rel="noopener" aria-label="查看原图 ↗"><img src="/assets/images/tech/gke-rl-sandboxes/figure.png" alt="28 秒与 54 秒比较的是一次百万沙箱启动突发。" loading="lazy"><span class="note-image-action">查看原图 ↗</span></a>

*28 秒与 54 秒比较的是一次百万沙箱启动突发。*

## 首条指令与恢复尾延迟

持久化测试记录 101 万个活跃沙箱，五分钟内每秒维持 5,271 次启动或恢复。冷启动到第一条指令的 p50 为 0.37 秒、p95 为 0.68 秒，p99 则为 1.47 秒；同节点恢复的 p99 为 0.59 秒。区分这两种操作，才能判断一次长任务是在等镜像冷启动，还是在等已有环境恢复。该负载含模拟的工具思考时间，活跃沙箱密度也不能解释成同等数量的 CPU 密集任务同时满速运行。

原文 · Tomer Glottmann, Tinsley Shi · 2026-12-18 · [1M sandboxes in under 28 seconds: Scaling Agent Substrate on GKE for RL](https://cloud.google.com/blog/topics/ai-infrastructure/scaling-agent-substrate-on-gke-1m-rl-sandboxes-in-28s)
