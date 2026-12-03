---
id: grafana-agento11y-2026-12-02
title: 2026-12-03 | Tracing a coding agent's actions from local tool calls
date: '2026-12-03'
lang: en
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- observability
- coding-agents
summary: After a command fails, an engineer may need the agent, workspace, tool and
  returned result. Claude Code, Cursor and Codex maintain different local histories,
  and a model bill cannot answer these questions. Grafana Labs starts agento11y at
  the developer's machine.
translation_source: assistant-authored paired Chinese/English reading notes
permalink: /tech/en/grafana-agento11y-2026-12-02/
long_read: true
source_url: https://grafana.com/blog/agento11y-open-source-safety-and-observability-for-local-coding-agents-by-grafana-labs/
published_at: '2026-12-03T08:49:35.559369+08:00'
updated_at: '2026-12-03T08:49:35.559369+08:00'
---
After a command fails, an engineer may need the agent, workspace, tool and returned result. Claude Code, Cursor and Codex maintain different local histories, and a model bill cannot answer these questions. Grafana Labs starts agento11y at the developer's machine.

## From a workspace total to a session

Launching an agent through the CLI records its session in a local store. An importer can backfill the preceding 90 days. The local interface associates workspaces, tokens and estimated cost with sessions. Its MCP tool view lists calls, failures and the sessions involved, with request and response details available for inspection. An engineer can move from an expensive repository to a frequently used tool or a repeated failure. Importing old history supports retrospective analysis but cannot add pre-execution checks to past events.

<a class="note-image-link" href="/assets/images/tech/grafana-agento11y-2026-12-02/overview.png" target="_blank" rel="noopener" aria-label="The tools view associates call and failure counts with individual sessions."><img src="/assets/images/tech/grafana-agento11y-2026-12-02/overview.png" alt="The tools view associates call and failure counts with individual sessions." loading="lazy"><span class="note-image-action">View original image ↗</span></a>

*The tools view associates call and failure counts with individual sessions.*

## Blocking before execution and redacting sensitive values

A local daemon applies shared rules to connected agents. Redaction masks recognized credentials while preserving surrounding error context. A matching protected-file or destructive-operation call can instead be denied before execution, returning an explanation to the model. Guard packs document their matching scope, and a policy test checks a saved rule without executing the action. Coverage depends on what passes through the checked interface and what the rules recognize. The report supplies no cross-agent false-block or miss-rate measurement.

## What a team sees and what the cost means

Developers may forward metadata to a team view. By default this includes the model, tokens, tool names, timing and estimated cost, while prompts, responses and tool outputs stay local. A branch view associates sessions with merge status, making it possible to follow spending into specific work. Merging a branch does not measure its quality, and cost estimates do not establish billed amounts. The leakage rates cited in the article come from external research and cannot measure the guards' effectiveness. The demonstrated contribution is a traceable path between local sessions, policy decisions and recorded calls.

Ivana Huckova, Jack Gordley, Alexander Akhmetov · 2026-12-02 · [agento11y: open source safety and observability for local coding agents, by Grafana Labs](https://grafana.com/blog/agento11y-open-source-safety-and-observability-for-local-coding-agents-by-grafana-labs/)
