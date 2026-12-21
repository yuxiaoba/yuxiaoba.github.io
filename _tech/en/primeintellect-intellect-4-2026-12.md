---
id: primeintellect-intellect-4-2026-12
title: 2026-12-21 | How INTELLECT-4 feeds tens of thousands of long sessions into
  one training loop
date: '2026-12-21'
lang: en
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- inference-serving
- multi-agent
summary: Bidirectional KV transfer reuses the previous turn’s generated state. Sample
  references and a policy-age limit accommodate slow tasks. A 24-GPU ablation shows
  throughput and turn latency moving at different rates.
long_read: true
source_url: https://www.primeintellect.ai/blog/intellect-4
translation_source: assistant
permalink: /tech/en/primeintellect-intellect-4-2026-12/
published_at: '2026-12-21T08:37:50.701105+08:00'
updated_at: '2026-12-21T08:37:50.701105+08:00'
---
One coding agent may be running tests while another is already asking a model to interpret the results. Both trajectories are in flight, but only the second currently needs inference. Prime Intellect’s December 18 release builds that distinction into INTELLECT-4. Post-trained from DeepSeek-V4-Flash, the model has 284B parameters, 13B active per token and a 1M context window. Its recursive language model harness supports delegation and context compaction. Long sessions pose two coupled problems: avoiding redundant prompt work and deciding how old a sample the trainer can use.

## Keeping a trajectory where it was collected

The orchestrator dispatches a task to an environment worker. The worker requests inference turn by turn and executes tools in an isolated sandbox. When the task finishes, the worker retains the token-level sample and returns a score and reference. Trainer ranks fetch their samples directly, keeping large trajectories out of the orchestrator. After an update, weights are gathered and broadcast layer by layer. Engines requantize each arriving layer, limiting temporary space to the largest layer.

Fast tasks can return while slower ones span updates. Each dispatched rollout carries its policy version and is dropped if it falls more than 64 steps behind. The RL run used 192 B200s for training and 264 for inference. It processed over five million rollouts in 1,130 steps across 9.5 days. More than 20,000 trajectories were in flight, including tasks waiting for tools.

## Returning generated state to prefill

Separating prefill and decode nodes prevents long prompts from occupying engines that are decoding. The router assigns an initially lightly loaded pair and keeps subsequent turns on that pair. With one-way KV transfer, prefill sends prompt state to decode but lacks the state generated during decoding. A single new line of tool output can therefore trigger repeated work over a long shared context.

Decode retains completed-turn KV under a 480-second lease. On the next turn prefill reads the state back over NIXL and computes only appended text. With speculative decoding it reuses only accepted tokens. The team reports roughly 99% prompt-token reuse across turns. The router also merges expert-route information for training to replay the choices made during inference.

<a class="note-image-link" href="/assets/images/tech/primeintellect-intellect-4-2026-12/session.png" target="_blank" rel="noopener" aria-label="INTELLECT-4 cross-turn KV read-back and the four-stage inference ablation"><img src="/assets/images/tech/primeintellect-intellect-4-2026-12/session.png" alt="INTELLECT-4 cross-turn KV read-back and the four-stage inference ablation" loading="lazy"><span class="note-image-action">View original ↗</span></a>

*Follow the read-back arrow from decode to prefill to see what the next turn avoids recomputing. The right panel tracks output rate per GPU as optimizations are added on the same hardware.*

## Doubling throughput can also increase the wait

The multi-turn ablation used 24 B200s across one prefill and two decode nodes. At its sustainable load of 400 sessions the baseline generated 462 tokens/s/GPU, with p90 turn latency of 10.9 seconds. Bidirectional transfer reached 992 tokens/s/GPU at 1,300 sessions, while p90 rose to 21.9 seconds. Storing routes with cached KV and improving the host path took the same 1,300-session workload to 1,561 tokens/s/GPU and 9.4 seconds p90. The final 3.37× ratio compares sustainable throughput on identical hardware at different loads. The intermediate result shows why latency belongs beside concurrency and throughput.

The runtime adjusts in-flight trajectories using both decode throughput and the share waiting in engine queues. A trajectory executing tools consumes no place in that queue. If completions already outpace the trainer, the controller stops raising the cap to keep samples from aging in the buffer. At maximum reasoning effort DeepSWE rose from 38.0% to 56.6%, averaged over the final five checkpoints for the latter figure. That measures the whole post-training run. The serving ablation supplies separate evidence about the cost of handling each turn.

Prime Intellect Team · December 18, 2026  
[INTELLECT-4](https://www.primeintellect.ai/blog/intellect-4)
