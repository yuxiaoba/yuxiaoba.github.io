---
date: '2026-12-22'
published: true
layout: article
maintenance: daily-research
translation_source: assistant
writing_source: assistant
id: reasonable-anneal-unsafe-rust-eval-2026-12
title: 2026-12-22 | What Anneal's first evaluation measures about proving unsafe Rust
lang: en
source_type: tech
long_read: true
source_url: https://reasonable.io/blog/anneal-proof-first-look/
tags:
- coding-agents
- systems-reliability
summary: Fluency in Lean does not establish that a model can prove pointer-manipulating
  Rust correct under a new memory model. Days after Anneal's release, Reasonable tested
  frontier models on the toolchain as supplied. Each task had a passing reference
  proof, and the team reported success, cost and completion time.
permalink: /tech/en/reasonable-anneal-unsafe-rust-eval-2026-12/
published_at: '2026-12-22T12:20:11.594768+08:00'
updated_at: '2026-12-22T12:20:11.594768+08:00'
---
Fluency in Lean does not establish that a model can prove pointer-manipulating Rust correct under a new memory model. Days after Anneal's release, Reasonable tested frontier models on the toolchain as supplied. Each task had a passing reference proof, and the team reported success, cost and completion time.

Ferenc Huszár · Reasonable · 2026-12-12 · [Proving unsafe Rust with Anneal: A first look eval of frontier models](https://reasonable.io/blog/anneal-proof-first-look/)

### Why pointers and loops form separate subsets

Ownership and borrow checking rule out a class of memory errors in safe Rust, allowing tools to translate many functions into pure computations. Anneal also represents allocation, bounds, alignment and initialization for unsafe code. Raw-pointer loops add the problem of finding invariants that survive each iteration. The 100 synthetic tasks are divided into five equal groups: three increasingly difficult safe-function subsets, raw pointers, and loops over pointer data. Some difficult cases adapt real examples into correct programs with provable specifications.

### What counts as a valid submission

Each model used the same single-shell-tool agent harness and could invoke Anneal repeatedly within 80 steps and 45 minutes per task. Its final proof had to pass the checker. The evaluation also guarded the program and specification against edits and inspected traces for attempts to circumvent the task. Each model attempted each task once. Bootstrap intervals resampled tasks within subsets and do not measure variability across repeated model runs.

### Three metrics with different denominators

GPT-6.3 Astra proved 100/100 and GPT-6.2 Sol proved 97/100. Claude Fable 5.2 passed every safe task and 10/20 unsafe loop tasks. Average API cost across all attempts was $0.58 for Sol and $6.61 for Fable. Median time to a passing proof was 4.4 and 8.2 minutes respectively. Failed attempts count toward cost but have no passing completion time. Reading both measures helps distinguish broader proof coverage from longer unsuccessful searches. The tasks supply correct programs and specifications; the results do not measure the ability to derive a trustworthy specification from requirements.
