---
id: irontla-trace-validation
title: 2026-12-23 | Checking counterexamples across TLA+ backends
date: '2026-12-23'
lang: en
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- systems-reliability
summary: Specular integrated IronTLA as an optional backend, retaining TLC as the
  default.
permalink: /tech/en/irontla-trace-validation/
translation_source: assistant-authored bilingual editorial notes
long_read: true
source_url: https://github.com/specular-org/Specular
published_at: '2026-12-23T12:21:41.366414+08:00'
updated_at: '2026-12-23T12:21:41.366414+08:00'
---
Specular Team · 2026-12-21  
[Specular: An agentic tool for finding deep bugs in system code using TLA+ (with IronTLA)](https://github.com/specular-org/Specular)

## A common specification makes backends comparable

Specular integrated IronTLA as an optional backend, retaining TLC as the default. For a distributed-system specification, a second implementation makes comparisons possible on a shared model and configuration. A process finishing, its exit code indicating a violation and its state sequence actually demonstrating the violation are three distinct outcomes. The December 21 integration tested error propagation and handling of unsupported options. That establishes interface behavior while leaving the validity of individual counterexamples to a separate check.

## Replay checks both the states and the invariant

A follow-up change passes another checker's reported violation to TLC with the original specification and configuration. Confirmation requires the same invariant and the same sequence of states. Finding some other violation in a new search would establish a different claim. If TLC cannot confirm the trace, the tool issues a warning and preserves the original exit code. Reviewers therefore retain both observations rather than receiving an automatic verdict about the specification.

## One discrepancy in ten configurations

The project compared three optional backends on ten configurations. For each, five clean runs skipped confirmation. All five reported traces from WarpSpec and all five from Manyan were confirmed. Four of IronTLA's five were confirmed. In the remaining case TLC replayed nine states without observing the claimed invariant violation. A replayable sequence is a weaker condition than a sequence witnessing the violation. With a small suite and no replay of clean runs, these figures neither rank the backends nor establish that any of them finds every counterexample.

[IronTLA backend PR](https://github.com/specular-org/Specular/pull/320) · [TLC trace confirmation PR](https://github.com/specular-org/Specular/pull/343)
