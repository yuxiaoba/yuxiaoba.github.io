---
id: deepmind-action-oversight
title: 2026-12-23 | What a security monitor checks before an agent acts
date: '2026-12-23'
lang: en
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- agent-reliability
summary: Reading external material and acting on a file can be many steps apart.
permalink: /tech/en/deepmind-action-oversight/
translation_source: assistant-authored bilingual editorial notes
long_read: true
source_url: https://deepmind.google/blog/bringing-real-time-security-oversight-to-ai-agents/
published_at: '2026-12-23T12:21:41.366414+08:00'
updated_at: '2026-12-23T12:21:41.366414+08:00'
---
Pushmeet Kohli, Raluca Ada Popa · 2026-12-21  
[Bringing real-time security oversight to AI agents](https://deepmind.google/blog/bringing-real-time-security-oversight-to-ai-agents/)

## Inspect the action at the execution boundary

Reading external material and acting on a file can be many steps apart. Checking only the final answer gives little opportunity to decide whether an impending transfer serves the original task. DeepMind places oversight before execution, where it can inspect the actual action and track the origins of data and files within a session. Routine work can proceed, a detected threat can be blocked, and a consequential move can pause for authorization. Sending data to an unfamiliar destination and deleting unsaved work carry distinct consequences from a routine read. Identity, isolation and data-loss controls retain their respective roles.

## Where rules and selective reasoning fit

Most decisions run in code. The system invokes a model selectively for contextual judgments and can consult updated software-security information. Well-defined conditions can thus receive repeatable treatment, with reasoning reserved for open-ended cases. The operational tension is that consequential actions warrant additional evidence while routine steps cannot tolerate constant interruptions. Across tens of millions of live internal developer actions, nearly 99% passed without interruption. That measures friction. It does not itself measure per-action latency or recall.

## Three comparisons address different questions

In adversarial evaluation targeting the monitor, attacks succeeded about a quarter as often as against a purely AI-based monitor. Gray Swan's third-party Gemini 3.8 Flash comparison added oversight to existing safeguards and observed nearly a threefold reduction relative to those safeguards alone. A separate coordinated red-team evaluation roughly halved success. The comparators differ, so the ratios cannot be multiplied. Rollout initially covered selected actions in Antigravity Auto mode and the Gemini app. Other tool and permission combinations would require their own evidence.
