---
id: grafana-o11y-1-flash
title: 2026-12-12 | How O11y-1 Flash learns to follow telemetry
date: '2026-12-12'
lang: en
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- observability
- agent-reliability
summary: A valid query is only one part of an investigation. The agent must discover
  which signals exist, match a service to its labels and decide whether an empty result
  clears the service or points to the wrong source. Grafana trained on those intermediate
  decisions and measured whether the same task succeeded three times.
translation_source: assistant-authored paired Chinese/English reading notes
permalink: /tech/en/grafana-o11y-1-flash/
source_url: https://grafana.com/blog/introducing-grafana-o11y-1-flash/
long_read: true
published_at: '2026-12-12T08:47:42.816593+08:00'
updated_at: '2026-12-12T08:47:42.816593+08:00'
---
A valid query is only one part of an investigation. The agent must discover which signals exist, match a service to its labels and decide whether an empty result clears the service or points to the wrong source. Grafana trained on those intermediate decisions and measured whether the same task succeeded three times.

## Turning working sessions into training turns

Grafana Assistant ran internal tasks on synthetic telemetry. Selected sessions retained tool definitions, arguments, results and subsequent actions, sometimes including visual evidence. The 11,976 examples used for LoRA tuning of Qwen3.8-27B are assistant turns. One multi-step investigation can yield several examples. The model thus sees the information available before a call and how its result changes the next choice. Both BF16 and FP8 weights use the base model’s Apache 2.0 license.

## What three consecutive passes measure

The public o11y-bench contains 64 dashboarding, query and investigation tasks. A task counted only if all three runs passed. The BF16 fine-tune passed 52, against 41 for the best base-model result on the official leaderboard, or 81.3% versus 64.1%. The tasks, grader, reasoning effort and sampling temperature of 1.0 matched, but the providers differed. That prevents a clean attribution of the entire gap to the weights. Some tasks regressed, and the aggregate cannot identify which production incidents would benefit most.

<a class="note-image-link" href="/assets/images/tech/grafana-o11y-1-flash/figure.png" target="_blank" rel="noopener" aria-label="View original"><img src="/assets/images/tech/grafana-o11y-1-flash/figure.png" alt="The two 27B points compare base and tuned models by the fraction of tasks passed on all three attempts." loading="lazy"><span class="note-image-action">View original ↗</span></a>

*The two 27B points compare base and tuned models by the fraction of tasks passed on all three attempts.*

## What changes in a self-hosted deployment

The model server proposes an action, an MCP-capable runtime issues the tool call and the Grafana MCP server accesses data through a scoped service account. Those boundaries govern visibility, write access and the consequences of a mistaken query. The FP8 checkpoint occupies about 30.9 GB on disk. Context, concurrency and runtime state require more memory when serving it. Grafana reports separate fidelity and functional checks for FP8. The full o11y-bench result of 52 three-time passes belongs to BF16.

Sean Porter · Grafana Labs · 2026-12-10 · [Introducing Grafana O11y-1 Flash: an open weight model for OSS observability](https://grafana.com/blog/introducing-grafana-o11y-1-flash/)
