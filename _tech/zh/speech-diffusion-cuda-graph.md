---
id: speech-diffusion-cuda-graph
title: 2026年12月20日｜语音服务的 CUDA Graph 为什么只在整合后捕获失败
date: '2026-12-20'
lang: zh
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- inference-serving
summary: Diffio 把确定性去噪轨迹交给 CUDA Graph，并用固定转录文本逐样本比较 232 段解码音频。
translation_source: assistant-authored Chinese and English
permalink: /tech/zh/speech-diffusion-cuda-graph/
long_read: true
source_url: https://pytorch.org/blog/capturing-a-diffusion-trajectory-in-a-cuda-graph-inside-a-running-speech-service/
published_at: '2026-12-20T08:39:29.798896+08:00'
updated_at: '2026-12-20T08:39:29.798896+08:00'
---
## 图的边界落在去噪循环

Diffio 的语音降噪模型有自回归语言模型和扩散两个部分。扩散轨迹反复启动相同的 GPU 内核，每次从主机发起调度都有成本。CUDA Graph 可以记录这组操作，以稳定的内存地址重放。作者把每个请求要用的初始随机噪声留在捕获范围之外，图里只保留确定性去噪。输入使用专用缓冲区，由一个去噪调度器管理；解码器缓存索引放回 CPU，消除反复从 GPU 读回索引的开销。

## 另一条线程改变了捕获条件

独立测试中的图可以顺利捕获。接入完整服务后，负责词对齐的另一条线程也在同一时段进行 CUDA 操作，触发默认全局捕获模式对不安全操作的检查。作者把检查范围收窄为捕获线程，保留单调度器和专用缓冲区，服务中的捕获才成功。这里有两个独立条件：驱动检查哪些线程，由捕获模式决定；重放时谁能写入固定地址，由程序的缓冲区所有权决定。改动前者不会自动解决后者。

## 把波形一致性与计时放在同一张成绩单上

在 PyTorch 2.9、CUDA 12.8 和一张 RTX PRO 6000 Blackwell 上，一分钟输入的请求中位耗时从 16.445 秒降至 12.916 秒，减少约 21%。计时包括本地转录、对齐和输出生成，网关、存储和评分在计时之外。作者冻结转录文本，在 232 段音频上逐样本比对解码后的 PCM，所有样本都与基线一致。直接比较 WAV 文件会把时间戳变化也算成差异，回答不了波形有没有改变。

团队也试过编译整个语言模型路径。首次编译花约 117 秒，新形状约 62 秒；即使能在捕获前付清这笔成本，已测配置仍未显示完整请求延迟下降。较窄的捕获边界有一个实际优势：它既避开了每请求随机性，又能在服务真正运行的线程组合下核对延迟和输出。

Nathan Harmon (Diffio AI) · 2026-12-18 · [Capturing a Diffusion Trajectory in a CUDA Graph Inside a Running Speech Service](https://pytorch.org/blog/capturing-a-diffusion-trajectory-in-a-cuda-graph-inside-a-running-speech-service/)
