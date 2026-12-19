---
id: profiler-reliability
title: 2026年12月19日｜进程内采样器为何通过测试后仍会拖垮 PHP 服务
date: '2026-12-19'
lang: zh
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- observability
- systems-reliability
summary: 一次 PHP 采样崩溃将缓存所有权、测试入口与运行时覆盖联系起来。
permalink: /tech/zh/profiler-reliability/
translation_source: assistant
editorial_status: source-checked
long_read: true
source_url: https://www.datadoghq.com/blog/continuous-profiler-reliability-testing/
published_at: '2026-12-19T08:51:02.463797+08:00'
updated_at: '2026-12-19T08:51:02.463797+08:00'
---
一次 PHP 采样崩溃将缓存所有权、测试入口与运行时覆盖联系起来。

## 采样数据比保存它的线程活得更久

Datadog 在一次 PHP 生产崩溃中发现，非线程安全构建里的第三方扩展在原生后台线程执行 PHP 回调，主线程此时正等待扩展返回。两个线程没有同时运行 PHP，仍然共享函数的运行时缓存。性能采样器为省去重复处理，把函数名和文件名字符串存在线程本地内存，再把指针写进共享缓存。后台线程退出时字符串被释放；主线程后来再次执行同一函数，从仍然存在的缓存项取出指针，采样就引起了崩溃。

## 让所有者与缓存项具有相同寿命

团队把字符串所有权移入 PHP 模块全局区，其作用域在非线程安全构建中是整个进程，在支持线程的构建中跟随 PHP 线程。检测到该扩展时还禁用 I/O profiling，避免主线程被采样时回调正在改变共享栈。两项修改解决了采样器自身的失效路径；扩展仍可能在不受支持的线程上下文运行 PHP。工程上的边界由此很具体：能够修好自己持有的数据，并不能为整个宿主运行时保证安全。

## 回归测试为什么改用 CGI

原集成测试主要走 CLI，而 CLI 程序可能以一个请求长期运行，为避免缓存无限增长，采样器在该模式下恰好关闭了出错的优化。新的 CGI 测试使缓存处于启用状态，观察后台线程退出后同一闭包在主线程再次运行，除了进程是否存活还检查返回值和调用次数。团队在其他运行时还检查采样文件确实到达接收端、类卸载后能否写出栈、开关 profiling 时应用吞吐和延迟如何变化。这样，“应用还活着”和“采样器确实在正确工作”都有独立证据。

原文 · Florian Engelhardt · 2026-12-17 · [How we make Continuous Profiler reliable in production](https://www.datadoghq.com/blog/continuous-profiler-reliability-testing/)
