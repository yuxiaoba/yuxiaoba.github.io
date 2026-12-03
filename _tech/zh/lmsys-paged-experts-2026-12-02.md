---
id: lmsys-paged-experts-2026-12-02
title: 2026年12月3日｜SGLang 如何在 16 GB 显存里调入 MoE 专家
date: '2026-12-03'
lang: zh
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- inference-serving
summary: 专家的总大小决定了传统加载器需要多少显存，单步路由却只访问其中一部分。Paged Experts 利用两者之间的差距，让模型按原有路由计算，把代价从显存容量转移到缺页时的传输。
translation_source: assistant-authored paired Chinese/English reading notes
permalink: /tech/zh/lmsys-paged-experts-2026-12-02/
long_read: true
source_url: https://www.lmsys.org/blog/2026-12-02-paged-experts
published_at: '2026-12-03T08:49:35.559369+08:00'
updated_at: '2026-12-03T08:49:35.559369+08:00'
---
专家的总大小决定了传统加载器需要多少显存，单步路由却只访问其中一部分。Paged Experts 利用两者之间的差距，让模型按原有路由计算，把代价从显存容量转移到缺页时的传输。

## 每一层保留 K 个槽位

加载时，系统先按原格式完成权重重排，把专家以计算内核可直接读取的布局存入锁页主机内存。GPU 上每层只分配 K 个专家槽。路由器仍可选择所有专家，分页层负责把逻辑专家编号映射到物理槽号，后面的融合 MoE 内核继续处理同样的权重和路由结果。只要相邻步骤反复选中少数专家，大部分调用就在显存内完成。

<a class="note-image-link" href="/assets/images/tech/lmsys-paged-experts-2026-12-02/overview.png" target="_blank" rel="noopener" aria-label="路由选专家，分页层选槽，缺页才从主机或磁盘补入权重。"><img src="/assets/images/tech/lmsys-paged-experts-2026-12-02/overview.png" alt="路由选专家，分页层选槽，缺页才从主机或磁盘补入权重。" loading="lazy"><span class="note-image-action">查看原图 ↗</span></a>

*路由选专家，分页层选槽，缺页才从主机或磁盘补入权重。*

## 让缺页决策进入 CUDA graph

解码时第一个 GPU 内核检查本步路由，保住当前需要的槽，再从其余槽中挑选最近最少使用者。它输出拷贝清单和供计算内核读取的槽号。第二个内核按清单从主机内存搬运权重。两者都随解码图一起重放，CPU 无需在每层读取路由结果再发起拷贝。一次预填充或较大批量需要的专家超过 K 时，则分多波执行，先写各专家已乘路由权重的贡献，最后统一求和。

## 量化格式也会改变缺页率

同为 Qwen3-30B，GPTQ 配置能在每层 128 个专家中保留 91 个，FP8 配置只能留 44 个。关闭提前拷贝时，作者测得每 token 平均分别搬运 7.4 MB 和 179 MB，占单步时间的 4.5% 和 36%。差距来自单个专家的大小和能留下多少热点专家。使用重复文本构造长提示会让路由集中到更少专家，从而低估自然提示的预填充延迟。

## 从 RAM 转到 NVMe 后的速度

16 GB RTX 5070 Ti 配 62 GB 主机 RAM 时，48 GB 的 Qwen3-Next-80B-A3B NVFP4 单请求解码达到 116.2 tok/s。167 GB 的 DeepSeek-V4-Flash-0731 则需第三层存储：磁盘中的专家先读入锁页内存，再搬到 GPU，每层仅驻留 8 个专家时测得 13.0 tok/s。二者回答的是「模型能否在这台机器上以何种速度运行」。多人服务还需计入路由集合扩大带来的分波开销和请求排队。

Jan Schalkamp, Xiaoyu Zhang, SGLang Team · 2026-12-02 · [Paged Experts: Serving MoE Models Larger Than Your GPU in SGLang](https://www.lmsys.org/blog/2026-12-02-paged-experts)
