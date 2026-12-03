---
id: k8s-psi-resource-contention-2026-12-01
title: 2026年12月3日｜同为 2001m，为什么 Kubernetes Pod 等待 CPU 的时间差这么多
date: '2026-12-03'
lang: zh
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- observability
- systems-reliability
summary: 值班时看到 CPU 使用量接近两个核，可能是两项工作各得其所，也可能是六项工作在争两个位置。Nitin Ware 用同一个忙循环做了三组对照，解释
  Linux Pressure Stall Information（PSI）能给推理服务延迟排查补上哪一项信息。
translation_source: assistant-authored paired Chinese/English reading notes
permalink: /tech/zh/k8s-psi-resource-contention-2026-12-01/
long_read: true
source_url: https://kubernetes.io/blog/2026/12/01/using-psi-to-diagnose-kubernetes-resource-contention/
published_at: '2026-12-03T08:49:35.559369+08:00'
updated_at: '2026-12-03T08:49:35.559369+08:00'
---
值班时看到 CPU 使用量接近两个核，可能是两项工作各得其所，也可能是六项工作在争两个位置。Nitin Ware 用同一个忙循环做了三组对照，解释 Linux Pressure Stall Information（PSI）能给推理服务延迟排查补上哪一项信息。

## 利用率的分母与等待时间的分母

CPU 用量统计已经得到的执行时间。CPU PSI 的 some 指标统计至少有一个可运行任务在等待 CPU 的时间比例，avg10 描述约十秒尺度的近期情况。99% 压力表示几乎总有人在等，不能换算成某个请求慢了 99%。Kubernetes 从 v1.36 起稳定提供 kubelet PSI，可在 Summary API 同时读节点、Pod 与容器的用量和压力，也可从 cAdvisor 的容器等待秒数计数器观察趋势。

<a class="note-image-link" href="/assets/images/tech/k8s-psi-resource-contention-2026-12-01/overview.png" target="_blank" rel="noopener" aria-label="A 和 B 占用同样的核数；C 使用的核数最少，等待压力仍然很高。"><img src="/assets/images/tech/k8s-psi-resource-contention-2026-12-01/overview.png" alt="A 和 B 占用同样的核数；C 使用的核数最少，等待压力仍然很高。" loading="lazy"><span class="note-image-action">查看原图 ↗</span></a>

*A 和 B 占用同样的核数；C 使用的核数最少，等待压力仍然很高。*

## 固定两个核，增加竞争者

作者把四核主机上的 kind 工作节点限制在两个核，控制平面使用另两个核。第一组一个 Pod 跑两个忙循环，第二组三个 Pod 各跑两个。每组稳定 60 秒后，每隔十秒读取一次节点压力，取十二次读数的平均值。两组的节点用量都是 2001m，但 CPU 压力由 0.33% 升到 99.63%。第二组各 Pod 只得到约 616m–708m。若从单 Pod 用量下降推断需求下降，结论刚好相反。

## 节点空闲时也可能有压力

第三组恢复为一个 Pod、两个循环，设置 500m CPU 配额。工作节点只使用约 0.51 核，两核的大半容量空闲，压力仍达 75.23%。容器的 CFS 限流周期计数提供了区分线索：忙循环在每个配额周期内耗尽额度后必须等待，空闲的其他核不能改变它的上限。另一个容易误读的数字是节点百分比，工具按整机四核报容量，所以前两组的 2001m 显示为 50%。

## 将现象定位到合适的层次

前两组的区别由同时竞争同一 CPU 集合的任务数造成，第三组由配额造成。节点压力能提示「有人在等」，Pod 或容器数据和限流计数才能把诊断推向不同原因。这套实验使用受控忙循环，没有测真实模型的请求延迟。因此，PSI 可以解释一次尾延迟调查中值得对齐的资源现象，实际请求受到多大影响还要回到同一时段的服务追踪。

Nitin Ware · 2026-12-01 · [Beyond CPU Utilization: Using PSI to Diagnose Kubernetes Resource Contention](https://kubernetes.io/blog/2026/12/01/using-psi-to-diagnose-kubernetes-resource-contention/)
