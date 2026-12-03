---
id: flashduty-ai-sre-im-reply-iterations-2026-12-02
title: 2026-12-03 | How Flashduty keeps an AI SRE investigating after a chat reply
date: '2026-12-03'
lang: en
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- agent-reliability
- observability
summary: 'Answering the on-call engineer and completing an investigation are separate
  events. Flashduty encountered a concrete failure in its second chat integration:
  someone asked a follow-up, the agent answered it, and the original investigation
  ended.'
translation_source: assistant-authored paired Chinese/English reading notes
permalink: /tech/en/flashduty-ai-sre-im-reply-iterations-2026-12-02/
long_read: true
source_url: https://www.flashduty.com/en/now/blog/ai-sre-im-reply-iterations
published_at: '2026-12-03T08:49:35.559369+08:00'
updated_at: '2026-12-03T08:49:35.559369+08:00'
---
Answering the on-call engineer and completing an investigation are separate events. Flashduty encountered a concrete failure in its second chat integration: someone asked a follow-up, the agent answered it, and the original investigation ended.

## Make speaking a tool action

The first version streamed reasoning, tool calls and conclusions into one card. New questions waited for the turn to finish, while chat platforms supported different refresh rates. The second version collapsed intermediate work into a task list and posted conclusions separately. It exposed a framework convention: text output without a tool call terminates the turn. After prompt changes failed, the team implemented replying as a tool call. The model can post a message and continue its original task. Follow-ups enter after the current batch of calls completes without interrupting a running query.

<a class="note-image-link" href="/assets/images/tech/flashduty-ai-sre-im-reply-iterations-2026-12-02/overview.png" target="_blank" rel="noopener" aria-label="A plain text answer terminates the turn, whereas the reply tool lets the investigation continue."><img src="/assets/images/tech/flashduty-ai-sre-im-reply-iterations-2026-12-02/overview.png" alt="A plain text answer terminates the turn, whereas the reply tool lets the investigation continue." loading="lazy"><span class="note-image-action">View original image ↗</span></a>

*A plain text answer terminates the turn, whereas the reply tool lets the investigation continue.*

## First acknowledgment and later evidence

Removing the tool stream sometimes left the group waiting minutes for a sign of progress. Version three first sends a sentence naming what the agent will check. Across six evaluation cases, first replies moved from 260–457 seconds to 5–23 seconds, improving in every case without reducing the fraction of correct answers. This measures time to meaningful acknowledgment. The report gives no corresponding change in time to repair. A rule forcing a message after two silent minutes mostly produced empty status updates. The deployed version sends progress when a new timing relationship, scope or other finding emerges.

## Write for colleagues who did not see the queries

In one rollout incident, the investigation found a mismatch between connection shutdown and container termination windows. Its reply buried the actionable fact in millisecond timestamps, endpoints and configuration names. The team changed the response order to answer the question first, then describe the event, impact, action and unresolved facts. Identifiers needed for verification stay in the reply, with other evidence in an incident comment. The article's before-and-after examples concern different incidents and illustrate readability only.

## Multiple incidents still share a context

Unrelated incidents in one group can still accumulate in the same model context. The proposed fourth version assigns a dispatcher to the main group and gives each investigation thread its own context, task list and report. The dispatcher would read a thread's record to answer status queries. That planned change addresses topic isolation. The deployed iterations address turn termination and the information content of messages, which require different evaluations.

Flashduty Engineering · 2026-12-02 · [How we iterate on AI SRE replies in chat](https://www.flashduty.com/en/now/blog/ai-sre-im-reply-iterations)
