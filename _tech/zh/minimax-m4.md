---
id: minimax-m4
title: 2026年12月4日｜MiniMax M4 如何提前两层为稀疏注意力取回 KV
date: '2026-12-04'
lang: zh
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- inference-serving
summary: 长上下文会话即使每一步只读少量历史，也可能在下一步重新需要久未访问的块。
translation_source: assistant
permalink: /tech/zh/minimax-m4/
long_read: true
source_url: https://www.minimax.io/blog/m4
published_at: '2026-12-04T08:52:44.287550+08:00'
updated_at: '2026-12-04T08:52:44.287550+08:00'
---
长上下文会话即使每一步只读少量历史，也可能在下一步重新需要久未访问的块。MiniMax M4 将完整历史与当前工作集分开：多数 KV 可保存在 SSD，需要参与本次注意力的块才移入 HBM。能否及时把它们取回来，取决于模型何时知道下一层要读哪些位置。

## 缩小每层实际要读的数据

M4 共有 2.74 万亿参数，每 token 激活 660 亿，支持一百万 token 上下文。68 层注意力都采用 MSA2。主分支有 128 个查询头、一个共享 KV 头，以 16 个 token 为一块，每次查询取回 2048 个 token。压缩的多头索引分支决定要取哪些块。共享 KV 减小每个位置的状态量，块稀疏则减少一次查询读取的历史，两者缓解的是不同的成本。

完整历史仍有用。一个块在这一层被选中，下一次可能沉寂，也可能在用户追问早先细节时再次变热。MFlashKV 的 SSD 配置保留可再访问的历史，在 HBM 内留下热块和索引。这个设计让并发长会话有机会超过单靠高带宽内存能容纳的规模。

## 如何把一次 SSD 读取藏进计算

技术报告给出了明确的时间线。通常，第 n 层所需块在第 n−2 层计算时已由索引器选定；最前两层没有足够的先行层，使用自己的输入完成选择。服务端据此确定哪些块已在热缓存，哪些需要从 SSD 补齐。它把提交 I/O 和检查完成拆成不同内核，中间让模型继续计算，无需让一个轮询内核一直占着计算资源。

提前量是可重叠的时间预算。冷块数量和读取完成时间若能落在这个窗口内，注意力启动时数据就已到位。报告中的「隐藏加载」对应这种流水组织；不同存储、并发和会话访问模式下能隐藏多少，需要连同命中情况一起解释。

<a class="note-image-link" href="/assets/images/tech/minimax-m4/figure.webp" target="_blank" rel="noopener" aria-label="查看原图 ↗"><img src="/assets/images/tech/minimax-m4/figure.webp" alt="索引计算先行两层，使异步读取与中间层计算重叠。" loading="lazy"><span class="note-image-action">查看原图 ↗</span></a>

*索引计算先行两层，使异步读取与中间层计算重叠。*

## 如何读吞吐与价格

MiniMax 发布页报告，与上一版相比，每 token 的 KV 需求降至四分之一，预填充和解码吞吐分别达到 4.48 倍和 8 倍。这是模型与服务实现一起变化后的比较，不能将全部增益归给一次 SSD 预取。报告还讨论了非超节点设备上分离注意力和专家计算，以便分别安排批量，说明同一模型在不同部署下可以有不同瓶颈。

发布时 API 每百万输入、输出、缓存命中输入 token 分别为 0.80、3.10 和 0.05 美元。这里的缓存命中是对调用方的计费类别，MFlashKV 的热块则是服务内部状态，两者不宜直接换算。对长会话路由，前者影响账单，后者影响在给定并发下能维持的生成速度；比较服务时需要同时指定会话长度、重复前缀和每用户速率。

MiniMax · 2026-12-03 · [MiniMax M4: The Intelligence Frontier Under Compute Constraints](https://www.minimax.io/blog/m4) · [技术报告](https://github.com/MiniMax-AI/MiniMax-M4/blob/main/docs/MiniMax_M4_Technical_Report.pdf)
