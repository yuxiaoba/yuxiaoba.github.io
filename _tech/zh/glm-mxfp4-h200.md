---
id: glm-mxfp4-h200
title: 2026年12月19日｜H200 上省出的专家显存如何变成解码吞吐
date: '2026-12-19'
lang: zh
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- inference-serving
summary: 专家压缩、通信前量化和草稿 KV 环形复用怎样改变 H200 的容量与吞吐。
permalink: /tech/zh/glm-mxfp4-h200/
translation_source: assistant
editorial_status: source-checked
long_read: true
source_url: https://lmsys.org/blog/2026-12-16-glm53-mxfp4-h200/
published_at: '2026-12-19T08:51:02.463797+08:00'
updated_at: '2026-12-19T08:51:02.463797+08:00'
---
专家压缩、通信前量化和草稿 KV 环形复用怎样改变 H200 的容量与吞吐。

## 压缩权重之后，内核仍要完成乘法

蚂蚁国际比较 GLM-5.3-Flash 在 H200 上的 FP8 与混合精度部署。专家权重用 MXFP4 存储，执行时展开为 FP8，与 FP8 激活相乘。这个区别决定了收益从哪里来：较小的权重文件和驻留占用先腾出空间；若解包产生更多中间张量或通信，存储节省未必转化为更快的前向。在每阶段四卡、KV 与 SSM 精度等条件匹配的比较中，目标模型在 prefill 和 decode 侧的显存占用分别下降 43.14% 和 38.51%。

## Prefill 减少重复准备，decode 减少无效占位

MegaMoE 将专家激活分发、计算与结果回收连起来；静态布局则分别采样 prefill 和 decode 的专家负载，无需额外复制专家。长输入阶段将 KDA 投影的数据量化移到通信之前，避免各接收方再做一遍。解码端还有第二个容量来源：草稿模型的滑动窗口只需要近期位置，按请求分配环形 KV 后，过期槽位可循环覆盖，不同请求仍保持隔离。DPA4 让注意力按请求并行，减少原有张量并行路径中的同步。

权重展开的对照说明了为什么局部优化可能只适合作为可选项。长 prefill 中，多个 M tile 会重复展开同一专家权重。TP4 下，提前展开所有本地专家和只展开本轮访问的专家，分别达到 51,438.99 和 51,388.24 输入 token/s，均只比不复用高约 1.1%。两者却都要为每卡预留 1.6875 GiB 临时缓冲，使目标 KV 容量少约 2.54%。因此最终双 TP2 部署关掉了这项复用，把空间让给更有收益的配置。



<a class="note-image-link" href="/assets/images/tech/glm-mxfp4-h200/figure.png" target="_blank" rel="noopener" aria-label="查看原图 ↗"><img src="/assets/images/tech/glm-mxfp4-h200/figure.png" alt="逻辑位置持续增加，物理槽位只在同一请求内部绕回。" loading="lazy"><span class="note-image-action">查看原图 ↗</span></a>

*逻辑位置持续增加，物理槽位只在同一请求内部绕回。*

## 按阶段和部署读数字

工程报告对照了相同资源上的中间配置与最终部署。最终 prefill 输入吞吐增幅为 33.23%；最终 decode 输出达到每秒 14,675 token，较文中基线提高 66.36%。前者包含 prefill 实例组织方式的选择，后者也包含能容纳更高并发后的收益。将两项增幅相加，或把它们解释成单次 FP4 乘法的加速，都会改变比较对象。读者需要根据自己服务的输入长度、并发和 prefill/decode 配比判断哪一段会成为瓶颈。

原文 · Zhongze Jiang, Zhenkun Yang, Yongxu Ai, Kaixin Shen, Jingtong Wu, Jiangming Yang, Chunmao Zhu · 2026-12-16 · [Efficient GLM-5.3-Flash-MXFP4 Serving on H200: Turning Memory Savings into Throughput](https://lmsys.org/blog/2026-12-16-glm53-mxfp4-h200/)
