---
id: specular-slatedb
title: 2026-12-24 | How two valid-looking SlateDB compactions can lose data
date: '2026-12-24'
lang: en
published: true
layout: article
maintenance: daily-research
translation_source: assistant
tags:
- systems-reliability
summary: Jack Vanlightly's earlier TLA+ specification of SlateDB's WAL initially looked
  clean with three writer incarnations. A later check needed four to expose a problem.
  His new study runs Specular on the December 18 upstream revision, covering core
  Linux Rust crates and interactions among compaction, garbage collection and mirroring.
source_type: tech
long_read: true
source_url: https://jack-vanlightly.com/blog/2026/12/22/what-i-found-running-specular-on-slatedb
permalink: /tech/en/specular-slatedb/
published_at: '2026-12-24T08:56:42.147583+08:00'
updated_at: '2026-12-24T08:56:42.147583+08:00'
---
Jack Vanlightly's earlier TLA+ specification of SlateDB's WAL initially looked clean with three writer incarnations. A later check needed four to expose a problem. His new study runs Specular on the December 18 upstream revision, covering core Linux Rust crates and interactions among compaction, garbage collection and mirroring.

## What a single-job check misses

Compaction merges sorted runs. Existing checks covered destination uniqueness and whether one job's inputs existed. Two manually submitted jobs can reference the same source. One can recycle its identifier before the other commits, leaving a valid-looking identifier pointing at different data. The default automatic scheduler reserves sources and destinations, so the example requires the manual submission path. The issue concerns the lifetime of resources shared across jobs.

<a class="note-image-link" href="/assets/images/tech/specular-slatedb/figure.png" target="_blank" rel="noopener" aria-label="View full image ↗"><img src="/assets/images/tech/specular-slatedb/figure.png" alt="Each compaction references a valid run initially. Identifier reuse can make a later commit affect different data." loading="lazy"><span class="note-image-action">View full image ↗</span></a>

*Each compaction references a valid run initially. Identifier reuse can make a later commit affect different data.*

## Counting reproduction, impact and likelihood separately

The tool ran for eight hours on the specified commit. After removing some alerts consistent with the project's fail-stop design, Vanlightly retained 67 reproducible findings. He classified 38 as new, 16 as partially known and 13 as known but unfixed. A separate retrospective classification considered default reachability, required events and timing windows. Sixteen were rated high likelihood, 49 medium and two low. These categories have no production incident denominator. Worst-case data loss does not establish a high probability in a default deployment.

## Which version of the job does a worker see?

A second finding moves the boundary from shared inputs to the relationship between two records. Distributed compaction stores job states in numbered immutable objects, while the database manifest records which data is live. A coordinator schedules jobs and commits their outputs to the manifest. Stateless workers merge data and report a compacted state. Completion and failure should be terminal. In MC-22, an already completed job can become eligible for commitment again and affect data already in use. A locally valid worker write and an internally consistent manifest can each conceal a regression between the two records.

This calls for a different regression check from MC-18. One concerns overlapping inputs held by concurrent jobs. The other asks whether late work can revive a job after its terminal transition. A single assertion about unique output runs cannot cover both.

## Where prior tests and engineering judgment enter

Findings clustered in newer subsystems and interactions among async tasks, distributed compaction and WAL collection. The author reports no novel data-loss finding in the critical, high-likelihood category. Existing tests could validate a single operation while overlooking which other job might still reference its inputs. Conversely, knowledge of default scheduling and intentional fail-stop behavior changed which reports survived review. The deliverable is a set of version-specific counterexamples and conditions that can be checked individually.

Jack Vanlightly · 2026-12-22 · <a href="https://jack-vanlightly.com/blog/2026/12/22/what-i-found-running-specular-on-slatedb">What I found running Specular on SlateDB</a>
