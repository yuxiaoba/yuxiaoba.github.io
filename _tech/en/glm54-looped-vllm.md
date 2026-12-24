---
id: glm54-looped-vllm
title: 2026-12-24 | How vLLM runs the same GLM-5.4 weights twice
date: '2026-12-24'
lang: en
published: true
layout: article
maintenance: daily-research
translation_source: assistant
tags:
- inference-serving
summary: GLM-5.4 stores 78 layers but executes 106 positions in a forward pass. Its
  middle 28 layers run twice. The serving problem is that a second pass can reuse
  weights even though the token representation reaching those weights has changed.
source_type: tech
long_read: true
source_url: https://blog.vllm.ai/blog/2026-12-23-glm54-day0
permalink: /tech/en/glm54-looped-vllm/
published_at: '2026-12-24T08:56:42.147583+08:00'
updated_at: '2026-12-24T08:56:42.147583+08:00'
---
GLM-5.4 stores 78 layers but executes 106 positions in a forward pass. Its middle 28 layers run twice. The serving problem is that a second pass can reuse weights even though the token representation reaching those weights has changed.

## Separating execution slots from stored weights

At model construction, vLLM expands the passes into a fixed slot sequence. A second-pass slot points at its partner's weights, so loading, quantization and expert balancing happen once. Attention state and KV belong to the individual execution slot. The forward path can still traverse slots in order, with gate updates at region boundaries.

<a class="note-image-link" href="/assets/images/tech/glm54-looped-vllm/figure.png" target="_blank" rel="noopener" aria-label="View full image ↗"><img src="/assets/images/tech/glm54-looped-vllm/figure.png" alt="Historical positions selected on the first pass and the second pass&#x27;s recent window share one normalization." loading="lazy"><span class="note-image-action">View full image ↗</span></a>

*Historical positions selected on the first pass and the second pass's recent window share one normalization.*

## Reading two cache banks with one normalization

In the first cycle a sparse indexer selects up to 2,048 historical positions, and successive layers can reuse a selection. The second cycle skips the indexer. It reads selected positions from the corresponding first-cycle cache and the latest 128 tokens from its own cache, with a joint softmax across both banks. Independently normalizing and adding them would alter their relative weights. This explains both why weight sharing cannot imply wholesale KV sharing and why the second cycle need not keep its own full history.

## Checking agreement across training and rollout

Slot schedules and two cache banks introduce another requirement for RL. A trainer evaluating the same emitted token may compute different probabilities if its operation order differs. In a rank-32 LoRA experiment, each update was merged into base weights, requantized to MXFP8 and transferred to vLLM. Checks covered both passes and inputs longer than the 2,048-position selection. Over the first 41 steps on 32 GB200s, all 18.6 million generated tokens had bit-identical log probabilities in rollout and training. This is evidence of numerical agreement in the tested configuration, separate from the GB300 serving benchmark.

## Single-session speed and high-concurrency throughput

On GB300 NVL72, the team runs the MXFP8 checkpoint with Dynamo, vLLM and DFlash2 and replays 393 coding sessions with about 97% prefix-cache hits. Single-session interactivity reaches 465 tokens/s/user, defined as the inverse of p90 inter-token latency. The high-concurrency figure of 65K tokens/s/GPU counts input and output. They represent different operating points. Cold caches and different devices change the comparison. The AMD and Ascend implementations establish platform support with their own execution paths.

Inferact and the vLLM Team · 2026-12-23 · <a href="https://blog.vllm.ai/blog/2026-12-23-glm54-day0">GLM-5.4 on vLLM: Day-0 Support for Large Looped Model</a>
