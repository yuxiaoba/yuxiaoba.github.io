---
id: tracebench-agentic
title: 2026-12-24 | Why Particle discarded a 45% improvement for short requests
date: '2026-12-24'
lang: en
published: true
layout: article
maintenance: daily-research
translation_source: assistant
tags:
- inference-serving
- observability
summary: Particle gave its scheduler one extra opportunity to admit short requests.
  In a small test, p99 time to first token for those requests fell from 155 to 85
  ms. On a coding-agent replay, the same edit raised all-request p99 from 371 to 443
  ms and cut output throughput by 3.6%.
source_type: tech
long_read: true
source_url: https://particle.ai/blog/tracebench-agentic
permalink: /tech/en/tracebench-agentic/
published_at: '2026-12-24T08:56:42.147583+08:00'
updated_at: '2026-12-24T08:56:42.147583+08:00'
---
Particle gave its scheduler one extra opportunity to admit short requests. In a small test, p99 time to first token for those requests fell from 155 to 85 ms. On a coding-agent replay, the same edit raised all-request p99 from 371 to 443 ms and cut output throughput by 3.6%.

## The queueing pattern the small test amplified

One request in five carried 32K–64K previously unseen tokens. The server broke prompts into 16K chunks, preparing the next batch on CPU while the GPU processed the current one. Leaving the batch open longer let a late short request join. The team suspects it also left less time for CPU preparation to overlap GPU work. On four B200s running SGLang with DSpark, two paired replays both reversed the apparent win. Reduced overlap is the authors' explanation. The reversal itself was measured.

## Preserving dependencies across requests

TraceBench Agentic contains 5,000 production coding episodes. Replay retains paired input and output lengths, prefix sharing and pauses between turns. A faster answer advances the next turn. Parallel child launches and parent waits retain their dependencies. Of 5,000 opening requests, 2,999 shared at least their first 4,096 tokens with an earlier opening in the same window. Reusing prefixes only within a session would miss why related branches compete for one replica.

Parallel children can turn cache affinity into load imbalance. Siblings may share a 4K–137K-token opening with one another and only 256 tokens with the parent. Routing each simultaneous child to the best prefix hit can send them all to one busy replica. Across fifteen parallel cases, distributing siblings and prefilling the shared opening once cut p95 time from fork to final child completion by 19%. An individual child’s TTFT does not tell the parent when the group’s results will be ready.

## When a burst actually ends

With sixteen closed-loop clients, completing one episode starts the next. A slow server automatically gets fewer arrivals. To represent a new user every half second, the benchmark starts episodes on a clock while preserving response dependencies within each one. A burst raised the rate from one to four starts per second for thirty seconds. In the first paired trial the final new episode was due at second 186. All 1,951 calls finished at second 246 on SGLang and 287 on vLLM. Existing agents continued to return with tool results after the final arrival. Ending the timer when the load generator stopped starting episodes would miss that drain time.

## Removing shared prefixes while keeping lengths fixed

At two evenly spaced episode starts per second, the team replayed each call with fresh token IDs while holding lengths, output budgets, arrivals and pauses fixed. Restoring recorded prefix sharing raised SGLang from 190 to 461 output tokens/s/GPU and vLLM from 180 to 401. Both engines reported cache hit rates near 84% on the shared workloads. The rates alone concealed the practical effect on waiting and throughput. These results characterize coding episodes with long prefixes and turn dependencies. Independent calls or different arrival rates exercise different trade-offs.

Particle team · 2026-12-23 · <a href="https://particle.ai/blog/tracebench-agentic">TraceBench Agentic: An inference benchmark built for hillclimbing</a>
