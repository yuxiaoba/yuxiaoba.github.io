---
id: anthropic-finding-logic-bugs-2026-12-02
title: 2026-12-03 | Measuring whether a model recognized a logic defect
date: '2026-12-03'
lang: en
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- coding-agents
- systems-reliability
summary: 'A program can compute a wrong result without crashing. A test that recognizes
  only abnormal termination misses errors that violate a domain or algorithmic constraint.
  Anthropic''s historical evaluation raises two separate questions: how a report is
  matched to a known defect, and whether a model may already remember it.'
translation_source: assistant-authored paired Chinese/English reading notes
permalink: /tech/en/anthropic-finding-logic-bugs-2026-12-02/
long_read: true
source_url: https://www.anthropic.com/research/finding-logic-bugs
published_at: '2026-12-03T08:49:35.559369+08:00'
updated_at: '2026-12-03T08:49:35.559369+08:00'
---
A program can compute a wrong result without crashing. A test that recognizes only abnormal termination misses errors that violate a domain or algorithmic constraint. Anthropic's historical evaluation raises two separate questions: how a report is matched to a known defect, and whether a model may already remember it.

## Scoring against previously fixed behavior

The authors selected 21 public defects fixed between 2016 and 2026, including nine in SQLite, three in zstd, one in brotli and eight in image-png. Models saw the pre-fix source while evaluators retained the patch and checked findings against the known errors. An informed condition supplied information about the relevant invariant. The blind condition withheld that hint. The columns test different capabilities: checking a supplied rule and identifying which rule matters from code and task semantics.

<a class="note-image-link" href="/assets/images/tech/anthropic-finding-logic-bugs-2026-12-02/overview.png" target="_blank" rel="noopener" aria-label="Historical defects recovered by four methods with one model, with invariant hints in light blue and blind testing in dark blue."><img src="/assets/images/tech/anthropic-finding-logic-bugs-2026-12-02/overview.png" alt="Historical defects recovered by four methods with one model, with invariant hints in light blue and blind testing in dark blue." loading="lazy"><span class="note-image-action">View original image ↗</span></a>

*Historical defects recovered by four methods with one model, with invariant hints in light blue and blind testing in dark blue.*

## Credit depends on when a finding appeared

With Mythos 5 in the blind setting, agentic code review recovered eleven defects and informal correctness arguments recovered eight. The other two tool-assisted approaches recovered none. With invariant hints, one symbolic-execution experiment credited thirteen findings in its final output. Inspection showed that the model had already identified the problems while reading code, and symbolic execution confirmed only two. Evaluations of reliability tools need to distinguish independent discovery, subsequent confirmation and judgments made earlier by a model within the surrounding workflow.

## A memory control changes the model comparison

Researchers separately asked about the same defects in conversations without source code. Newer models recalled eight to ten of the ten older defects made public in 2016–2024, and at most one of the eleven later ones. On the nine defects no model demonstrably remembered, earlier models recovered zero to one while Opus 5 and later models recovered two to five. The difference persists on a small sample, and a recall probe measures only whether a model can articulate its prior knowledge. Reporting hint conditions, memory controls and actual tool contributions separately makes the historical findings easier to interpret.

Marius Fleischer, Alex Matrosov, Nicholas Carlini, Milad Nasr · 2026-12-02 · [Finding logic bugs without general-purpose bug oracles](https://www.anthropic.com/research/finding-logic-bugs)
