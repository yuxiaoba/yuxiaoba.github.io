---
date: '2026-12-10'
published: true
layout: article
maintenance: daily-research
translation_source: assistant
id: rubin-locality
lang: en
title: 2026-12-10 | Why remote HBM reads slow computation on Rubin
source_type: tech
source_url: https://modal.com/blog/reprogramming-rubin
long_read: true
tags:
- inference-serving
summary: Bandwidth, clock and energy measurements show when Kimi K3.1 Pro benefits
  from die-local expert weights.
permalink: /tech/en/rubin-locality/
published_at: '2026-12-10T08:42:54.415535+08:00'
updated_at: '2026-12-10T08:42:54.415535+08:00'
---
A Rubin GPU contains two compute dies, each closer to one set of HBM stacks. Two loads from the same address space can take different physical routes. Modal’s Kimi K3.1 Pro measurements ask how much power a remote read consumes and whether it leaves enough power to sustain the compute clock.

## One roofline hides two read rates

From Blackwell Ultra to Rubin, dense NVFP4 compute rises by about 2.3 times and HBM-to-SM bandwidth by about 2.4 times. Their ratio leaves the ridge point near a thousand floating-point operations per byte. Separating reads by destination changes the picture. Local HBM bandwidth per side rose from 3.6 to 8.6 TB/s, while remote reads rose from 2.4 to 3.6 TB/s. With default interleaved allocation, roughly half the traffic can take the remote path.

In a bandwidth-bound microbenchmark, throughput dropped sharply once about 40% of data was remote. At half remote it reached about 80% of the fully localized rate. Even a compute-bound kernel lost roughly 6% of sustained throughput on VR200 at half remote, against about 3% on B300. Across the sweep, throughput tracked clock speed to within about 0.5%. Moving a reader’s data to the other die at a fixed 4 TB/s added about 200 W of board power. That works out to roughly 6 pJ per bit crossing the link and supports the authors’ explanation for the clock reduction.

<a class="note-image-link" href="/assets/images/tech/rubin-locality/chip-layout.webp" target="_blank" rel="noopener" aria-label="View original image ↗"><img src="/assets/images/tech/rubin-locality/chip-layout.webp" alt="Each die has local HBM stacks. Reads from the other set cross the inter-die link." loading="lazy"><span class="note-image-action">View original image ↗</span></a>

*Each die has local HBM stacks. Reads from the other set cross the inter-die link.*

## Put each half of an expert where its work runs

Routed experts account for about 40% of the Kimi K3.1 Pro decode step. Routing a token to an expert requires streaming substantial weights for a relatively small activation. Modal splits each expert’s weights between the two HBM domains. Thread blocks identify their die and compute the half resident on that side. Both dies still need the token activation, but the much larger weights stay local. Allocation and work assignment must change together.

At larger batches, localization alone explains much of the benefit. At small batches the fixed cost of each call matters more. The team removed about nine microseconds of setup and handoff between routing and expert matrix multiplication. Moving two dependency checks per task off the weight-loading path saved another three microseconds. The full kernel comparison therefore includes gains that cannot be credited to placement alone.

## A kernel call and a verification step have different denominators

With tensor parallelism across eight VR200s, a small model proposes tokens and the main model verifies them in one forward pass. At 80–160 tokens checked together, changing the expert kernel made the entire verification step 4–5% faster and reduced its energy by 2–4%. Below 80 tokens SGLang retained the stock kernel. Against the stock FlashInfer trtllm-gen expert kernel, a single MoE call saved up to 24% in time and 20% in energy. Attention prefill behaved differently again, saving only about 2% in time but up to 14% in energy. Depending on the consumer, the benefit of placement can show up principally in power.

## When the consumer can use a tile directly from shared memory

A fused expert layer introduces a second wait. The first matrix multiplication writes a tile to HBM. A block performing the second multiplication must determine whether it is complete. In software, the buffer starts with sentinel bytes. The consumer loads bytes into registers, checks and votes, retries if any sentinel remains, and moves a complete tile into shared memory. Rubin’s Tensor Memory Accelerator can check the marker during a bulk copy and report validity through a shared-memory barrier. Once the first complete copy arrives, the consumer can use the tile already in place.

The saving comes from avoiding an extra move after inspection. It helps when the next Tensor Core instruction can consume the tile directly from shared memory. If the consumer must first dequantize it in registers, the software path already puts it where that processing happens. The location of the next operand determines which handoff is preferable.

[Reprogramming kernels for Rubin](https://modal.com/blog/reprogramming-rubin) · Arya Tschand, Will Hu, Charles Frye · 2026-12-08
