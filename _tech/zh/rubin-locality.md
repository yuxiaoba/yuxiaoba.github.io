---
date: '2026-12-10'
published: true
layout: article
maintenance: daily-research
translation_source: assistant
id: rubin-locality
lang: zh
title: 2026年12月10日｜Rubin 的跨裸片读取为何拖慢计算
source_type: tech
source_url: https://modal.com/blog/reprogramming-rubin
long_read: true
tags:
- inference-serving
summary: 从双裸片带宽、频率和功耗实测，看 Kimi K3.1 Pro 的专家内核何时受益于本地化。
permalink: /tech/zh/rubin-locality/
published_at: '2026-12-10T08:42:54.415535+08:00'
updated_at: '2026-12-10T08:42:54.415535+08:00'
---
一块 Rubin GPU 里有两个计算裸片，各自靠近一组 HBM。对运行在其中一侧的线程块，同一个指针空间里的数据，可能就在本侧，也可能要经过裸片间链路。Modal 的 Kimi K3.1 Pro 测量提出了一个比峰值算力更具体的问题：这次加载经过哪条路，又花掉了原本可以用来维持计算频率的多少功率？

## 同一条屋顶线下面有两种读取速度

从 Blackwell Ultra 到 Rubin，稠密 NVFP4 算力约增至 2.3 倍，HBM 到 SM 的带宽约增至 2.4 倍。两者相除，计算与访存瓶颈的分界仍在每字节约一千次浮点运算附近。可是把一次读取按目的地拆开，表格就不同了：单侧本地 HBM 读速率从 3.6 升至 8.6 TB/s，读另一侧从 2.4 升至 3.6 TB/s。默认交错分配下，约一半流量可能走后一条路径。

在限制访存的微基准中，远端比例达到约四成后吞吐明显下降；一半数据在远端时，只剩全本地速率的约八成。更意外的是计算受限的内核。相同远端比例下，VR200 的持续吞吐下降约 6%，B300 约 3%。整个扫描过程中，吞吐与频率的变化相差不超过约 0.5%。作者再把读速率固定为 4 TB/s，把数据移到另一侧，测得板卡功耗增加约 200 W，据此估算过链路的额外代价约为每比特 6 pJ。频率与功耗读数支持了他们对降速原因的解释。

<a class="note-image-link" href="/assets/images/tech/rubin-locality/chip-layout.webp" target="_blank" rel="noopener" aria-label="查看原图 ↗"><img src="/assets/images/tech/rubin-locality/chip-layout.webp" alt="每个裸片连接一组本地 HBM；读取另一组需要经过裸片间链路。" loading="lazy"><span class="note-image-action">查看原图 ↗</span></a>

*每个裸片连接一组本地 HBM；读取另一组需要经过裸片间链路。*

## 权重在哪一侧，工作就分到哪一侧

Kimi K3.1 Pro 的路由专家计算约占解码步的四成。一个 token 选中专家后，内核要读大量权重，实际传入的激活相对小。Modal 将每个专家的权重分半，分别放在两侧 HBM，让线程块按所在裸片领取本地的那一半计算。两侧仍需取得 token 激活，但每次路由不再牵动大批远端权重。单改内存布局还不够，工作分配也要随之改变。

大批量时，单独打开本地化已经能解释大部分收益。小批量时，每次调用的固定开销占比更高。团队从路由到专家矩阵乘法的准备与交接中省去约 9 微秒，又把每个任务的两次依赖检查移出权重加载路径，再省约 3 微秒。这也解释了为何整套内核相对原有实现的差距，不能全部归于裸片本地化。

## 一次内核调用能省多少，一次校验步又能省多少

在 8 张 VR200、张量并行度 8 的投机解码配置里，小模型先提出 token，主模型在同一次前向中校验。一次校验 80–160 个 token 时，替换专家内核后，整个校验步快 4–5%，能耗低 2–4%；低于 80 个 token 时 SGLang 仍选原内核。对照原有 FlashInfer trtllm-gen 专家内核，单次 MoE 调用最多节省 24% 时间、20% 能耗。这两个分母差别很大。注意力预填充又是另一种情况：时间只降约 2%，能耗最多降约 14%。同一项布局改动，有时体现为速度，有时主要体现为功耗。

## 当消费者能直接使用共享内存里的数据

融合专家层还暴露出另一个等待点。第一层计算把结果块写回 HBM，第二层的线程块要知道这块数据是否写完。软件方案先用保留的标记值填充缓冲区，消费者把数据读进寄存器，逐字节检查并投票；若还有标记就重试，完整后再搬进共享内存。Rubin 的 TMA 能在一次批量复制中完成标记检查，并把状态报告给共享内存屏障。首次读到完整数据块后，消费者就能使用已经就位的数据。

这里省去的是检查完成后的额外搬运。若下一步 Tensor Core 可以直接吃共享内存中的块，这个变化缩短了生产者与消费者的交接；若下一步本来就需要在寄存器里反量化，软件路径已经把数据送到处理位置，硬件检查的优势会缩小。对同一块芯片，决定采用哪条路径的，最终是下一条指令从哪里读数据。

[Reprogramming kernels for Rubin](https://modal.com/blog/reprogramming-rubin) · Arya Tschand, Will Hu, Charles Frye · 2026-12-08
