---
id: research-oversight
title: 2026-12-19 | Can researchers identify the decisions their agents made?
date: '2026-12-19'
lang: en
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- agent-reliability
summary: Session classification, recall tests and interviews measure visibility into
  agent-made research decisions.
permalink: /tech/en/research-oversight/
translation_source: assistant
editorial_status: source-checked
long_read: true
source_url: https://openai.com/index/human-oversight-of-ai-research
published_at: '2026-12-19T08:51:02.463797+08:00'
updated_at: '2026-12-19T08:51:02.463797+08:00'
---
Session classification, recall tests and interviews measure visibility into agent-made research decisions.

## Identifying decisions that change an experiment

Changing a loss or data filter can change the hypothesis being tested even when the code finishes on schedule. OpenAI applied a prompted classifier to 150,000 internal context windows from April through November, distinguishing parameter choices, methodological decisions, experiment design, research questions and direction. Excluding bulk workflows, design-decision counts grew 16× from April to November versus 8× traffic growth. Many decisions were low-level, with few examples in the highest categories.

## Why objections do not measure comprehension

For higher-level decisions in October and November, researchers later objected about 6% of the time. Fewer than half were disclosed in the agent’s final answer. Silence can mean a decision went unnoticed. The team constructed questions from recent sessions, asking researchers to identify the actual action among three alternatives with an option to abstain. Accuracy was 45% on 266 attempted questions after excluding uncertain, uncomprehended and skipped responses. Even for decisions respondents rated maximally important, accuracy on attempted questions was 51%, against about 33% for a random choice.

Disclosure and recognition also occur on different clocks. Among decisions that eventually drew an objection, the median delay was 1.5 hours and 35% of objections arrived after six hours. A change to data or rewards can already have affected computation in that interval. Self-rated familiarity showed no statistically significant difference in quiz accuracy between groups. Human approval is more informative when consequential choices are visible before they take effect.

## Separating recall, oversight and accountability

The test turns a self-report of familiarity into a checkable choice. Retrospective recognition still differs from intervening at the moment of error, and a single organization cannot establish an industry-wide rate. Interviews with ten employees responsible for consequential decisions add another perspective. They described agents gathering context, preparing plots and checking evidence while people decided what to adopt. An oversight interface needs to expose the choices that changed the experiment and their basis alongside the final artifact.

Source · OpenAI · 2026-12-18 · [Staying in the loop: Measuring human oversight of agent-mediated AI research](https://openai.com/index/human-oversight-of-ai-research)
