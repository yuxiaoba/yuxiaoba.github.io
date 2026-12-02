---
id: lmcache-v0-5-8
title: 2026年12月2日｜LMCache 升级时，缓存身份与访问边界要一起迁移
date: '2026-12-02'
lang: zh
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- inference-serving
- systems-reliability
summary: LMCache 团队于 11 月 22 日发布 v0.5.8，12 月 1 日的运维指南解释了一个重启服务无法解决的问题：旧缓存对象可能比写入它们的进程活得更久。在多个
  LoRA 适配器共用服务时，必须同时处理运行版本、存储中的历史状态和请求访问权限。
translation_source: assistant
permalink: /tech/zh/lmcache-v0-5-8/
long_read: true
source_url: https://blog.lmcache.ai/en/2026/12/01/lmcache-v0-5-8-release/
published_at: '2026-12-02T08:46:35.365429+08:00'
updated_at: '2026-12-02T08:46:35.365429+08:00'
---
LMCache 团队于 11 月 22 日发布 v0.5.8，12 月 1 日的运维指南解释了一个重启服务无法解决的问题：旧缓存对象可能比写入它们的进程活得更久。在多个 LoRA 适配器共用服务时，必须同时处理运行版本、存储中的历史状态和请求访问权限。

LMCache Team · 2026-12-01 · [LMCache v0.5.8: Security Fixes, One Multiprocess Architecture, and API Keys for ZMQ and gRPC](https://blog.lmcache.ai/en/2026/12/01/lmcache-v0-5-8-release/)

## 适配器属于缓存身份

相同模型名与相同前缀 token，在不同 LoRA 权重下会产生不同的 KV。旧的多进程连接器没有将适配器纳入键，因此可能返回按另一套权重计算的状态。新版本用适配器标签区分匹配，但过去写入 L2 的条目原本就没有这个标签，升级后的基础模型请求仍可能读到它们。官方要求曾用同一 L2 服务多个适配器的部署在升级前清理该层。另一个独立保护针对启用 AES-GCM 的存储对象：加密对象与缓存键绑定，若在其他键下找到则加载失败并重算。

## 进程拆分改变部署依赖

主包以独立多进程服务运行，旧的进程内实现迁到单独的软件包。升级前要盘点 vLLM 使用的连接器和已有工作进程拓扑。协调器默认只监听回环地址，同主机部署可直接沿用；跨主机的工作进程则需要明确指定协调器可达的绑定地址，并核对网络隔离。这里的变化影响健康检查、注册和服务连通性，即便缓存数据本身没有变化也可能中断请求。

## 声明可达节点，并核对传输鉴权

新版前端将代理目的地限制为已声明的 Unix socket。运维指南仍要求升级、配置前端 API key，并将前端绑定在私有地址。允许的目的地集合与调用者身份是两项独立条件。ZMQ、gRPC 请求现在也支持 API key，未配置密钥时这项认证保持关闭。已经为 HTTP 配置服务端密钥的部署，要在切换前同步准备相关客户端，否则版本正确也会出现认证失败。该报告提供的是具体升级行为和修复边界；没有给出吞吐、事故率或恢复时间的前后对照。

<a class="note-image-link" href="/assets/images/tech/lmcache-v0-5-8/lmcache-v0-5-8.png" target="_blank" rel="noopener" aria-label="升级对照表把默认行为、受影响的部署和对应迁移动作放在同一行。"><img src="/assets/images/tech/lmcache-v0-5-8/lmcache-v0-5-8.png" alt="升级对照表把默认行为、受影响的部署和对应迁移动作放在同一行。" loading="lazy"><span class="note-image-action">查看原图 ↗</span></a>

*升级对照表把默认行为、受影响的部署和对应迁移动作放在同一行。*
