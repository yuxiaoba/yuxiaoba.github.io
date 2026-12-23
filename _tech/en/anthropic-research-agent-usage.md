---
id: anthropic-research-agent-usage
title: 2026-12-23 | What separates agent usage from research output at Anthropic?
date: '2026-12-23'
lang: en
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- agent-reliability
summary: Researchers use differently priced models, some without public prices, and
  share team agents.
permalink: /tech/en/anthropic-research-agent-usage/
translation_source: assistant-authored bilingual editorial notes
long_read: true
source_url: https://www.anthropic.com/research/ai-changing-ai-research
published_at: '2026-12-23T12:21:41.366414+08:00'
updated_at: '2026-12-23T12:21:41.366414+08:00'
---
Anthropic · Published 2026-12-21 · updated 2026-12-22  
[How AI is changing AI research](https://www.anthropic.com/research/ai-changing-ai-research)

## Normalizing usage before comparing researchers

Researchers use differently priced models, some without public prices, and share team agents. Anthropic values individual and allocated shared usage at API list prices, averaging over the preceding 28 days. On this measure the median researcher's spend grew roughly one hundredfold since January. Alternative assumptions for unpriced models put the increase between about 60 and 350 times. This sensitivity matters when interpreting the estimate. It measures usage at assigned prices rather than internal compute expenditure or a multiplier on research efficiency.

## Counting completed and used work

Merged changes and training runs leave system records. Other research activities lack uniform artifacts. The team inferred work units from internal communications, counting them only when finished and used, with a person requesting, contributing to or approving them. Among workstreams with completed work in both January and the comparison month, median per-person output grew roughly ninefold from January to October, with the middle half growing about three to 25 times. Some activities became more visible over time and individual workstreams have few sampled units. The method captures analysis and operations better than line counts but is sensitive to changes in observability.

<a class="note-image-link" href="/assets/images/tech/anthropic-research-agent-usage/anthropic-2026-12-21-ai-changing-ai-research.png" target="_blank" rel="noopener" aria-label="View original ↗"><img src="/assets/images/tech/anthropic-research-agent-usage/anthropic-2026-12-21-ai-changing-ai-research.png" alt="List-price usage averaged over 28 days shows different trajectories for median and high-usage researchers." loading="lazy"><span class="note-image-action">View original ↗</span></a>

*List-price usage averaged over 28 days shows different trajectories for median and high-usage researchers.*

## Execution and release authority are measured separately

The authors sampled about five work units per workstream. They counted an ingredient as routinely available without assistance when a person supplied it on no more than one of the five. By October, agents routinely had remit in 96% of workstreams, release authority in 19% and necessary context in 29%, weighted by staff time. More frequent use can coexist with human release decisions. The report also observes lower automation in less crisply defined activities including safety research. Its activity measures do not yield an estimate of scientific quality or the rate of capability improvement.
