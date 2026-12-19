---
id: gke-rl-sandboxes
title: 2026-12-19 | What the 28-second sandbox burst and durability run each measured
date: '2026-12-19'
lang: en
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- systems-reliability
summary: Two GKE benchmarks distinguish orchestration burst capacity from durable
  cold-start and resume tails.
permalink: /tech/en/gke-rl-sandboxes/
translation_source: assistant
editorial_status: source-checked
long_read: true
source_url: https://cloud.google.com/blog/topics/ai-infrastructure/scaling-agent-substrate-on-gke-1m-rl-sandboxes-in-28s
published_at: '2026-12-19T08:51:02.463797+08:00'
updated_at: '2026-12-19T08:51:02.463797+08:00'
---
Two GKE benchmarks distinguish orchestration burst capacity from durable cold-start and resume tails.

## Moving short-lived actors above Pod scheduling

Synchronous RL waits for slow rollouts. Asynchronous training can accumulate stale samples while environments start. Google Cloud places a dedicated actor control plane above GKE. Kubernetes manages the host fleet and cluster resources, while each host multiplexes gVisor or microVM sandboxes. The actor layer creates, pauses and resumes sessions. Resetting a short-lived environment avoids a fresh Pod scheduling cycle, and idle sessions can leave memory after snapshotting.

## Two runs use different durability settings

In the burst benchmark one cluster launched one million concurrent sandboxes in under 28 seconds with zero reported failures. Ephemeral database settings expose the upper bound of orchestration in that run. A separate simulated multi-turn SWE-RL workload enabled durable commits across 628 VMs, 11,800 vCPUs and 36,840 distinct images. The 55 TB figure is the image catalog size. On-demand streaming reads only touched blocks rather than preloading the catalog on each node. The streaming plugin was described as a preview implementation.

Active sandboxes per vCPU depend on how much time the workload spends waiting. While a task waits for results or another interaction, its identity and state still need to survive even though it does not consume a full CPU. The durable run reports 2.19 million resident sandboxes alongside 1.01 million active ones. For training delays, cold time to first instruction and the resume quantiles are closer to the user-visible event than either population count.



<a class="note-image-link" href="/assets/images/tech/gke-rl-sandboxes/figure.png" target="_blank" rel="noopener" aria-label="View full image ↗"><img src="/assets/images/tech/gke-rl-sandboxes/figure.png" alt="The 28- and 54-second measurements compare a million-sandbox launch burst." loading="lazy"><span class="note-image-action">View full image ↗</span></a>

*The 28- and 54-second measurements compare a million-sandbox launch burst.*

## Time to first instruction and resume tails

The durable run recorded 1.01 million active sandboxes and sustained 5,271 starts or resumes per second for five minutes. Cold time to first instruction was 0.37 seconds at p50, 0.68 at p95 and 1.47 at p99. Same-node resume reached 0.59 seconds at p99. Distinguishing cold starts from resumes identifies which delay a long-running rollout faces. The simulated workload includes think time, so active-sandbox density does not equal the number of CPU-bound jobs running at full speed.

Source · Tomer Glottmann, Tinsley Shi · 2026-12-18 · [1M sandboxes in under 28 seconds: Scaling Agent Substrate on GKE for RL](https://cloud.google.com/blog/topics/ai-infrastructure/scaling-agent-substrate-on-gke-1m-rl-sandboxes-in-28s)
