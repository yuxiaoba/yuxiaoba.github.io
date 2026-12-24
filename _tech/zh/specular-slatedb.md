---
id: specular-slatedb
title: 2026年12月24日｜SlateDB 的压实任务为何能各自合法、合在一起却丢数据
date: '2026-12-24'
lang: zh
published: true
layout: article
maintenance: daily-research
translation_source: assistant
tags:
- systems-reliability
summary: Jack Vanlightly 曾为 SlateDB 的 WAL 协议写过 TLA+ 规约，三代写入者的检查没有发现后来用四代才触发的问题。这次他把
  Specular 用在 12 月 18 日的上游代码上，检查 Linux 上的核心 Rust 组件。新的观察对象包括压实、垃圾回收和镜像组件之间的交互。
source_type: tech
long_read: true
source_url: https://jack-vanlightly.com/blog/2026/12/22/what-i-found-running-specular-on-slatedb
permalink: /tech/zh/specular-slatedb/
published_at: '2026-12-24T08:56:42.147583+08:00'
updated_at: '2026-12-24T08:56:42.147583+08:00'
---
Jack Vanlightly 曾为 SlateDB 的 WAL 协议写过 TLA+ 规约，三代写入者的检查没有发现后来用四代才触发的问题。这次他把 Specular 用在 12 月 18 日的上游代码上，检查 Linux 上的核心 Rust 组件。新的观察对象包括压实、垃圾回收和镜像组件之间的交互。

## 一项任务看不到另一项任务的输入

压实把若干有序数据段合成新的段。原有检查覆盖目标唯一性和单个作业的输入是否存在。若管理员并发提交两个作业，而两者引用同一源段，一个作业可能在另一个作业提交之前复用该段的编号。后者看到的标识仍有效，所指的数据已经变了。作者强调默认自动调度器会预留源和目标，示例需要走手工提交入口。这里的工程问题是跨作业资源的有效期。

<a class="note-image-link" href="/assets/images/tech/specular-slatedb/figure.png" target="_blank" rel="noopener" aria-label="查看原图 ↗"><img src="/assets/images/tech/specular-slatedb/figure.png" alt="压实作业各自引用合法数据段；编号复用后，延迟提交可能作用于不同的数据。" loading="lazy"><span class="note-image-action">查看原图 ↗</span></a>

*压实作业各自引用合法数据段；编号复用后，延迟提交可能作用于不同的数据。*

## 重现、严重度和触发机会分别计数

工具在指定提交上运行八小时。作者剔除部分符合项目快速失败设计的告警后，保留 67 个可重现问题，其中 38 个被归为新发现、16 个部分已知、13 个已知未修。随后他按默认配置是否可达、需要哪些运行事件和时间窗口给问题做相对分级。16 个被评为高可能性，49 个中、2 个低。这个分级来自事后判断，没有线上事件频率作分母。即使最坏影响是丢数据，也不等于普通部署很容易触发。

## 分布式 worker 看见了哪一版作业状态

另一项发现把边界从“两个作业共享同一输入”移到“一个作业在两个记录中分别处于什么状态”。分布式压实协议把作业状态写入对象存储上的不可变编号日志，数据库 Manifest 则记录当前有效数据。协调者安排作业并把结果提交进 Manifest，无状态 worker 负责合并数据并写回“已压实”。作业一旦完成或失败，状态就应该是终态。作者给出的 MC-22 反例中，已完成作业又被写成可以继续提交的状态，随后影响已经生效的数据。单看一次合法的 worker 写入或一份自洽的 Manifest，都看不出两份记录之间发生了回退。

这与 MC-18 需要不同的回归检查。前一个例子要关注同时在执行的作业是否还持有重叠输入；后一个例子要检查较晚到达的工作结果能否让早已结束的作业重新生效。它们都涉及压实，但不能用一条“输出段唯一”的断言同时覆盖。

## 为什么还需要已有测试和人工判断

结果集中在较新的子系统，以及异步任务、分布式压实和 WAL 回收等功能交界处。作者没有找到同时属于新发现、严重且高可能性的核心数据丢失问题。已有测试往往对单项操作覆盖很好，交叉运行时谁仍可引用哪个对象却可能无人检查。反过来，若没有项目维护者关于默认调度、配置和快速失败的知识，自动工具也可能把预期行为算成缺陷。这次审计的实际产物，是可以回到固定版本逐一审查的反例与触发条件。

Jack Vanlightly · 2026-12-22 · <a href="https://jack-vanlightly.com/blog/2026/12/22/what-i-found-running-specular-on-slatedb">What I found running Specular on SlateDB</a>
