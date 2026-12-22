---
date: '2026-12-22'
published: true
layout: article
maintenance: daily-research
translation_source: assistant
writing_source: assistant
id: vllm-semantic-router-recipes-2026-12
title: 2026-12-22 | How vLLM Semantic Router keeps a tool loop on one model
lang: en
source_type: tech
long_read: true
source_url: https://vllm.ai/blog/2026-12-21-vllm-sr-recipes
tags:
- agent-reliability
- inference-serving
summary: Naming a coding session, planning a cross-file change and reviewing a patch
  make different demands on a model. vLLM Semantic Router expresses the routing decisions
  as testable recipes and identifies sequences that should stay with the model that
  started them.
permalink: /tech/en/vllm-semantic-router-recipes-2026-12/
published_at: '2026-12-22T12:20:11.594768+08:00'
updated_at: '2026-12-22T12:20:11.594768+08:00'
---
Naming a coding session, planning a cross-file change and reviewing a patch make different demands on a model. vLLM Semantic Router expresses the routing decisions as testable recipes and identifies sequences that should stay with the model that started them.

Xunzhuo Liu and the vLLM Semantic Router Team · 2026-12-21 · [Introducing recipes.vllm-sr.ai: Ready-to-Run Routing for Your Agents, on Any Model and Any Hardware](https://vllm.ai/blog/2026-12-21-vllm-sr-recipes)

### A recipe chooses a capability level

Nine scenario recipes route turns to five levels from Free to Max. The software engineering recipe can send naming and other housekeeping to a cheaper model, choose a stronger model for planning or patch review, and set reasoning effort. Deployments bind available models to those levels separately. The same decision can therefore be used with open weights, hosted models or a mixture, and the same probes can check the result after a provider change.

<a class="note-image-link" href="/assets/images/tech/vllm-semantic-router-recipes-2026-12/official.webp" target="_blank" rel="noopener" aria-label="View original image ↗"><img src="/assets/images/tech/vllm-semantic-router-recipes-2026-12/official.webp" alt="The software engineering recipe maps work such as planning to a capability level before binding it to models." loading="lazy"><span class="note-image-action">View original image ↗</span></a>

*The software engineering recipe maps work such as planning to a capability level before binding it to models.*

### Who owns the next tool result?

After a tool call, the next input may contain little more than the result. Classifying that message on its own could hand the result to a model that never issued the call. The software engineering recipe keeps a tool loop with its initiating model, then routes new work again. The harness must identify sessions, subagents and housekeeping calls for this boundary to hold. Router mode handles both classification and dispatch. Engine mode exposes a decision model to an existing application or gateway.

### What the 189 checks establish

Recipes, model bindings, harness declarations and probes live in shared data files consumed by the site, CLI and dashboard. Each routing decision needs a probe. Harness contract checks identify evidence and tested versions. The team reports 189 of 189 connection configuration checks passing across seven harnesses, recipes and styles. This establishes configuration compatibility. Task success, cost per successful task and tail latency against an always-strong model remain separate measurements. The reusable engineering idea is the explicit boundary for each decision and a probe that exercises it.
