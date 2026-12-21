---
id: shardiolabs-gb10-solospec-vs-dflash2-2026-12
title: 2026-12-21 | Why SoloSpec’s GB10 decode gains did not carry over to multi-turn
  serving
date: '2026-12-21'
lang: en
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- inference-serving
summary: Four configurations separate speculative speedup from prefill cost and prefix
  reuse. SoloSpec gained 2.54–2.83× against matched autoregression while falling behind
  under four concurrent requests.
long_read: true
source_url: https://github.com/shardiolabs/recipes/tree/main/comparisons/qwen3.8-27b-solospec-vs-dflash2-gb10
translation_source: assistant
permalink: /tech/en/shardiolabs-gb10-solospec-vs-dflash2-2026-12/
published_at: '2026-12-21T08:37:50.701105+08:00'
updated_at: '2026-12-21T08:37:50.701105+08:00'
---
Shardio Labs compared two speculative decoding stacks for Qwen3.8-27B NVFP4 on one GB10. SoloSpec often accepted five or six tokens per verification round. Yet by the third turn over a shared code prefix it still took nearly seven seconds to begin answering. Together the measurements explain why the team retained SGLang with DFlash2 for serving.

## Four configurations answer two questions

The December 18 measurements fixed the target revision, 32,768-token context limit, Keystone endpoint and single GB10 with 128 GB of unified memory. Two configurations ran stock SGLang with DFlash2. One added SM121-specific FP4 matrix multiplication, prefill and decode attention backends, and persistent compilation caches. Two others shared the SoloSpec-patched SGLang runtime and flags, toggling between two-pass speculative decoding and ordinary autoregression. That last pair isolates speculative gains. Comparing the complete stacks addresses deployment.

LiteTree was active in all 2,809 verification rounds with zero fallbacks. It accepted 5.87 tokens per round on average with greedy thinking enabled and 6.81 under sampling with thinking disabled. Thinking-on SoloSpec ran 2.54–2.83× faster than matched autoregression. The verification logs rule out an accidentally inactive tree as an explanation for the serving results.

<a class="note-image-link" href="/assets/images/tech/shardiolabs-gb10-solospec-vs-dflash2-2026-12/think-on.png" target="_blank" rel="noopener" aria-label="Four thinking-on GB10 configurations compared across single streams, concurrency, context and first-token latency"><img src="/assets/images/tech/shardiolabs-gb10-solospec-vs-dflash2-2026-12/think-on.png" alt="Four thinking-on GB10 configurations compared across single streams, concurrency, context and first-token latency" loading="lazy"><span class="note-image-action">View original ↗</span></a>

*Single-stream generation at top left shows the gain over matched autoregression. Increasing concurrent arrivals at top right exposes the scheduling constraint.*

## Repeated turns bring prefill back into the bill

Near 32K, first-token latency was 18.09 seconds for tuned SGLang and 29.12 for SoloSpec. Disabling the draft on the patched runtime still took 28.79 seconds, placing much of the difference in the runtime’s prefill configuration. Reusing an 8K prefix across three turns amplified the effect. Tuned SGLang went from 4.03 seconds to first token on turn one to 0.23 on turn three, finishing the session in 23.91 seconds. The SoloSpec configuration disabled radix caching. Turn three still took 6.97 seconds to start, and the session lasted 38 seconds.

## Four requests at the door

On thinking-on code requests, tuned SGLang delivered 82.5 tokens/s in aggregate at concurrency four. SoloSpec allowed only one active request, so four arrivals queued and delivered 26.8 tokens/s together. Tuned SGLang passed all six chat checks. SoloSpec passed four, missing prefix reuse and JSON Schema output. Peak unified memory was 68.1 and 87.4 GiB respectively.

The ordering varied by workload. SoloSpec decoded slightly faster on single 1K and 4K thinking-on prompts. At the 32K thinking-off point its two runs delivered 25.7 and 56.1 tokens/s. With two observations per point, that spread can alter a ranking. For sustained sessions the more informative differences are reusable prefixes, simultaneous execution and the output constraints clients depend on.

Shardio Labs · Measured December 18, 2026. Report committed December 19.  
[Qwen3.8-27B NVFP4 on GB10: SoloSpec Two-Pass vs. Stock SGLang + DFlash2 and Matched AR](https://github.com/shardiolabs/recipes/tree/main/comparisons/qwen3.8-27b-solospec-vs-dflash2-gb10)
