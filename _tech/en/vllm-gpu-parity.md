---
id: vllm-gpu-parity
title: 2026-12-20 | What bitwise forward parity costs on GB200 and H200
date: '2026-12-20'
lang: en
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- inference-serving
- systems-reliability
summary: Shared block arithmetic aligns a 552B model across generations. Traces expose
  a latency floor outside matrix multiplication.
translation_source: assistant-authored Chinese and English
permalink: /tech/en/vllm-gpu-parity/
long_read: true
source_url: https://blog.vllm.ai/2026/12/18/zero-mismatch-gb200-h200-deepseek-v41.html
published_at: '2026-12-20T08:39:29.798896+08:00'
updated_at: '2026-12-20T08:39:29.798896+08:00'
---
## Identical weights can take different arithmetic paths

Sampling on one GPU type and training on another can produce different token probabilities even with a single weight version. Tensor Cores group products before accumulation and retain a limited number of fractional bits after aligning exponents. The team characterized those two parameters across eight GPUs. Native FP8 accumulation retains different precision on Hopper and Blackwell. By contrast, the supported special functions tested across eight SM architectures agreed bitwise with a pinned toolchain and floating-point flags. That focused the investigation on matrix arithmetic, reduction order and dispatch.

## Establish a contract at each block boundary

The symmetric protocol splits the K dimension into blocks of 32, produces matching partial results on both chips, then applies block scales and combines results in fixed FP32 order. Sparse-attention chunking and expert-output combination order are fixed too. Different instructions can implement the same arithmetic at each boundary. Comparing eight H200s in DP8 with teacher-forced prefill on eight GB200s in PCP8, the full DeepSeek-V4.1-Flash 552B checkpoint yielded zero differences across 240 positions and 480 full-vocabulary FP32 tensors. Agreement holds on the chosen forward path. An appendix example has both chips one ULP away from the high-precision reference.

<a class="note-image-link" href="/assets/images/tech/vllm-gpu-parity/method.png" target="_blank" rel="noopener" aria-label="Forward alignment and independent weight-delta verification · View original image ↗"><img src="/assets/images/tech/vllm-gpu-parity/method.png" alt="Forward alignment and independent weight-delta verification" loading="lazy"><span class="note-image-action">View original image ↗</span></a>

*The upper paths compare forward execution. The lower path checks a separate delta-transfer experiment.*

## Trace the cost beyond the matrix multiply

Time per output token rose by 50.7%–147.9% against each cluster’s default serving baseline. At 64 requests per rank on H200, expert communication appeared to slow down. A barrier control traced the extra waiting to arrival skew from slower MoE kernels. On GB200 at the same load, non-GEMM work alone took 17.49 ms, already more than 1.2 times the full default step of 14.079 ms. Reaching the 20% overhead target requires work on attention, communication and other paths as well as GEMM.

An alternative kept Hopper arithmetic and emulated its truncation on Blackwell. In a layer-six single-expert-shard replay with real weights and synthetic activations, optimized emulation was still 18.23 times slower for large-batch prefill. Separately, a two-step RL experiment used weight XOR and lossless compression to shrink the changed-tensor payload from 48.81 to 7.71 GiB. That experiment validates a transfer mechanism. Backward execution and weight updates in a complete GB200–H200 training loop remain open.

Zhen Guo, Qiaorui Chen, Yan Bai, Ao Shen · 2026-12-18 · [Toward Zero-Mismatch RL on Any Mix of NVIDIA GPUs](https://blog.vllm.ai/2026/12/18/zero-mismatch-gb200-h200-deepseek-v41.html)
