---
id: bpftime-otel-profiler
title: 2026年12月20日｜在用户态采集调用栈，采样与探针各需要什么权限
date: '2026-12-20'
lang: zh
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- observability
summary: bpftime 的更新示例验证了两条 OpenTelemetry Profiles 导出路径，能否观察目标进程取决于采集方式和宿主机策略。
translation_source: assistant-authored Chinese and English
permalink: /tech/zh/bpftime-otel-profiler/
long_read: true
source_url: https://github.com/eunomia-bpf/bpftime/tree/master/example/otel-ebpf-profiler
published_at: '2026-12-20T08:39:29.798896+08:00'
updated_at: '2026-12-20T08:39:29.798896+08:00'
---
## 保留采集器，更换执行环境

连续剖析要回答 CPU 时间消耗在哪些调用栈。容器里的观测程序往往没有加载内核 eBPF 的权限。bpftime 的示例固定了上游 OpenTelemetry eBPF Profiler 的版本 v0.0.202632，保留原有采集器源码，在动态链接的 Go 采集器一侧接收其系统调用请求。这样，上层仍然组织并导出 OpenTelemetry Profiles，底层将采样和展开栈的部分工作转到用户态。仓库此前已有用户态探针示例，这次修订明确区分了两条采集路径。

## 对 CPU 采样，验证导出的栈帧

CPU 模式通过每线程的用户空间软件性能事件，对同一用户的目标进程采样，排除内核态执行，再由用户态展开器还原调用栈。目标程序可维持原来的加载方式。示例既检查原生 C 程序的 DWARF 栈回溯，也检查 Python 3 的符号化结果。退出条件包含导出的 Profiles 里出现 C 目标帧，以及能辨认出 Python 从入口到热点函数的四个指定栈帧。采集器成功启动与性能数据能标出真正的热点，之间还隔着这层验收。

<a class="note-image-link" href="/assets/images/tech/bpftime-otel-profiler/method.png" target="_blank" rel="noopener" aria-label="采集器经 bpftime 分流到 CPU 采样与进程内探针 · 查看原图 ↗"><img src="/assets/images/tech/bpftime-otel-profiler/method.png" alt="采集器经 bpftime 分流到 CPU 采样与进程内探针" loading="lazy"><span class="note-image-action">查看原图 ↗</span></a>

*上方按线程采样目标，下面一支经共享内存将处理器连接到目标内的 agent。*

## 分配探针有另一种可见性边界

要观察 malloc 和 free 的调用栈，示例在目标进程内加载 bpftime agent，使目标中的探针处理器能够记录分配与释放事件。测试分别检查处理器挂接和 Profiles 导出。CPU 采样可以回答线程运行时被采到了哪里；探针记录选定函数发生调用时的栈，两者的事件分布不能直接比较。

示例对宿主机有明确前提。每线程 perf 事件必须已获准使用，读取同一用户下兄弟进程的内存也受系统策略约束。容器内不需要内核 eBPF 能力，与采集器能够观察任意进程是两回事。当前一手证据支持特定目标上采样、符号化和导出的功能可行性；示例没有对照测量持续采样开销或不同负载下的丢样率。

eunomia-bpf · 示例更新于 2026-12-19 · [OpenTelemetry eBPF Profiler on bpftime (Rootless Userspace)](https://github.com/eunomia-bpf/bpftime/tree/master/example/otel-ebpf-profiler)
