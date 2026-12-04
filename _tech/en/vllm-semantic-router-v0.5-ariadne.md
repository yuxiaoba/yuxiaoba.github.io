---
id: vllm-semantic-router-v0.5-ariadne
title: 2026-12-04 | Tracing model choices and costs through a coding session
date: '2026-12-04'
lang: en
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- agent-reliability
- inference-serving
summary: A coding task can issue hundreds of model calls.
translation_source: assistant
permalink: /tech/en/vllm-semantic-router-v0.5-ariadne/
long_read: true
source_url: https://vllm.ai/blog/2026-12-02-v0.5-vllm-sr-ariadne-release
published_at: '2026-12-04T08:52:44.287550+08:00'
updated_at: '2026-12-04T08:52:44.287550+08:00'
---
A coding task can issue hundreds of model calls. The main loop chooses an action, subagents do delegated work, and compaction and session titles consume calls of their own. If a gateway treats them as one traffic class, an expensive compaction is difficult to explain. vLLM Semantic Router v0.5 Ariadne ties a choice to its session, request class and routing rule.

## From a typed question to a route

An operator writes a typed question. A decision model returns probabilities and a rule acts on them. Questions can request a choice, score, set or text span, with boxes and tracks for visual inputs. Configuration loading fails if the assigned model cannot answer the question type. The default vela3-fast runs on a CPU, allowing simple decisions close to the gateway.

One model can supply signals for routing, guards and judges, while plugins act on the result. System One Auto can try a small model first and escalate difficult cases. Request classes let a recipe send compactions and titles to a small model, keep each subagent on its own model, and escalate after repeated tool failures. These classes explain a bill more precisely than a session-wide average price.

## Reconstructing a session at the gateway

The Router can serve the API directly, authenticate client keys, apply model allowlists per listener and drain existing requests. Deployments using an external proxy can select extproc mode. A built-in runtime serves decision models across hardware platforms. The team distinguishes supported deployments from the Ascend path, which awaits validation.

Client integration sets the gateway, subagent aliases and context window. Its session tree relates main calls, subtasks and compactions, letting an operator trace a model switch back to its initiating step. A response guard introduces a separate latency choice. If it must inspect the complete answer, it buffers even a streamed response until that check finishes.

## Reading a cost record

Each record carries the route, its cost and a baseline. By default the baseline is the most expensive model in the recipe pool, so savings depend on that comparison. Accounting includes the Router’s own calls and provider-specific cache read and write prices. An unpriced model cannot silently count as free.

<a class="note-image-link" href="/assets/images/tech/vllm-semantic-router-v0.5-ariadne/figure.webp" target="_blank" rel="noopener" aria-label="View original ↗"><img src="/assets/images/tech/vllm-semantic-router-v0.5-ariadne/figure.webp" alt="Live answers and shadow trials follow separate paths, with records and evaluation preceding human promotion." loading="lazy"><span class="note-image-action">View original ↗</span></a>

*Live answers and shadow trials follow separate paths, with records and evaluation preceding human promotion.*

The live answer stands while shadow dispatch tries alternatives under a shared deadline, spend cap and token bound. Recipe-lab can then evaluate a proposed rule on sr-bench. A timeout leaves the trial inconclusive and promotion requires a person. Routing metadata is recorded by default, with prompt text requiring an explicit capture mode. The release documents how to audit decisions. Its illustrative prices leave actual savings dependent on traffic mix and baseline choice.

vLLM Semantic Router · 2026-12-02 · [vLLM Semantic Router v0.5 Ariadne: Routing the World's Intelligence](https://vllm.ai/blog/2026-12-02-v0.5-vllm-sr-ariadne-release)
