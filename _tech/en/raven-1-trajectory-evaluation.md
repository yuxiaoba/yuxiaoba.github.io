---
date: '2026-12-17'
lang: en
published: true
layout: article
maintenance: daily-research
translation_source: assistant-authored bilingual notes
id: raven-1-trajectory-evaluation
title: 2026-12-17 | How raven-1 finds evidence in million-token agent trajectories
source_type: tech
source_url: https://www.langchain.com/blog/raven-1-evaluating-agent-trajectories
long_read: true
tags:
- agent-reliability
- observability
summary: A projection model selects trajectory passages for a decision model, sharing
  work across evaluation questions.
permalink: /tech/en/raven-1-trajectory-evaluation/
published_at: '2026-12-25T08:47:23.970889+08:00'
updated_at: '2026-12-25T08:47:23.970889+08:00'
---
A trajectory that ends with “tests passed” cannot tell an investigator whether anyone reran the tests after the fix. Answering that requires connecting an edit to a subsequent tool call and its result in the right branch. LangChain’s raven-1 splits the cost of this investigation between a small model that scans the record and a decision model that reads selected passages and points back to their origins.

## Reconstruct the sequence before selecting evidence

A thread can contain many calls and multiple subagents. Each call may carry earlier messages again. LangSmith orders messages, calls and results by first appearance, deduplicates the history and uses conversation keys to distinguish subagents and context segments. Links to original runs give a returned excerpt an inspectable destination.

<a class="note-image-link" href="/assets/images/tech/raven-1-trajectory-evaluation/figure.png" target="_blank" rel="noopener" aria-label="View original image"><img src="/assets/images/tech/raven-1-trajectory-evaluation/figure.png" alt="Runs in a thread become a deduplicated ordered trajectory while remaining traceable to their origins." loading="lazy"><span class="note-image-action">View original image ↗</span></a>

*Runs in a thread become a deduplicated ordered trajectory while remaining traceable to their origins.*

LangChain sampled 100 threads from each of seven internal agents. Of the 700, 22 exceeded a million tokens and the longest reached 6.6 million. Even this internal sample extends beyond raven-1’s stated five-million-token input limit. Keeping only the start and end of each message can also discard the relevant failure in the middle of a long tool result.

## Share the scan across questions

The technical report describes a 70M-parameter projection model that scores 128-token chunks against each question. The system selects high-ranked chunks within a budget, keeps them in chronological order and expands them with context. In one example, questions about user frustration and post-fix testing require user messages and a sequence of tool results respectively. The projection reduces 23,300 tokens to 1,400 while retaining both lines of evidence. Other questions can require different compression ratios.

The decision model derives from Qwen3.6-35B-A3B with eight of its 40 layers removed. It activates four routed experts per trajectory token and eight per question token. Questions share the cached trajectory prefix. Each answer can point back to field paths and character offsets in the original messages, letting an operator jump from a failed-recovery flag to the relevant exchange. Evidence omitted by projection remains unavailable to the second stage.

## Read accuracy, evidence and price separately

On the company’s internal benchmark, raven-1 scored 77.3 at $1.14 per thousand trajectories. The authors report about 90% of Opus 5.5’s accuracy at roughly one four-hundred-and-fiftieth of its cost. That relative accuracy gives no per-fault recall guarantee. Announced pricing was $0.00075 per request plus $0.0025 per million input tokens, with tokens beyond 200,000 billed at 20% of the standard token rate. Request count, length distribution and question batching all affect the bill.

Evidence offsets distinguish an evaluator that found the relevant event and interpreted it poorly from one that cited an unrelated passage. For rare production faults, the operative measures are missed cases on the specific question and how often the cited passage lets a human verify the diagnosis.

Ankush Gola, Eugene Yurtsev, Nick Hollon · 2026-12-16 · [raven-1: a model for evaluating agent trajectories](https://www.langchain.com/blog/raven-1-evaluating-agent-trajectories) · [Technical report](https://www.langchain.com/blog/how-we-built-raven-1-million-token-trajectories)
