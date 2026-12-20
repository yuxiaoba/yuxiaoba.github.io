---
id: vllm-gpu-parity
title: 2026年12月20日｜让 GB200 和 H200 算出逐位相同的前向结果，要付多少代价
date: '2026-12-20'
lang: zh
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- inference-serving
- systems-reliability
summary: 统一分块乘加和归约顺序让 552B 模型的跨代前向输出一致，跟踪数据揭示了内核之外的延迟下限。
translation_source: assistant-authored Chinese and English
permalink: /tech/zh/vllm-gpu-parity/
long_read: true
source_url: https://blog.vllm.ai/2026/12/18/zero-mismatch-gb200-h200-deepseek-v41.html
published_at: '2026-12-20T08:39:29.798896+08:00'
updated_at: '2026-12-20T08:39:29.798896+08:00'
---
## 权重相同，乘加路径仍会分叉

用一种 GPU 采样、另一种 GPU 训练时，同一份权重可能产生不同的 token 概率。即使锁定权重版本，Tensor Core 每次合并多少个乘积、对齐指数后保留多少小数位，也会改变舍入结果。作者在八款 GPU 上用两个参数描述这种分组累加。Hopper 与 Blackwell 的原生 FP8 保留精度不同。相反，在固定工具链和浮点选项后，八代 SM 上被测且受支持的特殊函数指令逐位一致。这把排查重点缩小到矩阵乘法、归约次序和后端选择。

## 把共同的算术约定写进两套内核

对称方案沿 K 维每 32 个元素分块，让两种芯片算出相同的块内结果，再乘缩放因子，以固定次序用 FP32 合并块。稀疏注意力的分块和专家输出的合并顺序也固定。硬件指令可以不同，只要每个边界交付的数值相同。用完整 DeepSeek-V4.1-Flash 552B 权重比较八张 H200 的 DP8 与八张 GB200 的 PCP8 教师强制预填充时，240 个位置和 480 个全词表 FP32 张量均无差异。这验证了选定前向路径；论文附例中两种 GPU 也会一致地偏离高精度参照一个 ULP。

<a class="note-image-link" href="/assets/images/tech/vllm-gpu-parity/method.png" target="_blank" rel="noopener" aria-label="异构前向对齐和独立权重同步验证示意 · 查看原图 ↗"><img src="/assets/images/tech/vllm-gpu-parity/method.png" alt="异构前向对齐和独立权重同步验证示意" loading="lazy"><span class="note-image-action">查看原图 ↗</span></a>

*上方连接两套前向执行路径，下方列出独立检查增量权重的步骤。*

## 一致性协议的耗时去了哪里

对各自的默认服务配置，跨代路径每输出一个 token 的时间增加了 50.7%–147.9%。在每 rank 64 个请求时，H200 的专家通信看似变慢，屏障对照却显示较慢的 MoE 内核拉大了各 rank 到达时间差，较快者把等待记在通信上。GB200 的同一档负载下，非矩阵乘法部分已用去 17.49 ms，超过默认完整步长 14.079 ms 的 1.2 倍。即使继续加速 GEMM，也还需要改注意力、通信和其他路径才能达到 20% 开销目标。

另一条路保留 H200 的算术，让 GB200 软件模拟其截断。第六层单个专家分片使用真实权重和合成激活回放，优化后的模拟仍在大批量 prefill 上慢 18.23 倍。作者另在独立的两步 RL 实验中，用旧新权重异或和无损压缩把变化张量载荷从 48.81 GiB 降至 7.71 GiB。后者检验的是跨集群传输，尚不能把前向一致性和权重同步合并解读为一次已验证的跨代训练闭环。

Zhen Guo, Qiaorui Chen, Yan Bai, Ao Shen · 2026-12-18 · [Toward Zero-Mismatch RL on Any Mix of NVIDIA GPUs](https://blog.vllm.ai/2026/12/18/zero-mismatch-gb200-h200-deepseek-v41.html)
