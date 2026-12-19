---
id: nacra-control-plane
title: 2026-12-19 | How Nacra commits one trial result after a worker failure
date: '2026-12-19'
lang: en
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- agent-reliability
- systems-reliability
summary: Fenced leases, task versions and ratification permissions preserve evaluation
  records across retries.
permalink: /tech/en/nacra-control-plane/
translation_source: assistant
editorial_status: source-checked
long_read: true
source_url: https://github.com/mendotaAI/nacra
published_at: '2026-12-19T08:51:02.463797+08:00'
updated_at: '2026-12-19T08:51:02.463797+08:00'
---
Fenced leases, task versions and ratification permissions preserve evaluation records across retries.

## Establishing who can commit

When a long-running worker loses contact, another worker may already have taken its task by the time it returns. Counting both results would distort the evaluation. Nacra assigns runs, leases, verdicts and decisions to one control daemon backed by SQLite WAL and an append-only event log. Reassignment advances the epoch so a late commit with the old lease is refused. Operation IDs deduplicate retries. The guarantee concerns authority to commit, while execution itself may have occurred twice.

## Test versions determine which old evidence remains valid

Tasks are versioned by logical subtree. Editing a task’s tests marks dependent historical trials stale, whereas changing only its reference solution preserves valid trajectories. An MCP controller can plan runs, inspect rollouts and propose verdicts. Approval and ratification remain separate human permissions. This preserves the distinction between the recorded execution and a later decision about its validity as evaluation rules change.



<a class="note-image-link" href="/assets/images/tech/nacra-control-plane/figure.png" target="_blank" rel="noopener" aria-label="View full image ↗"><img src="/assets/images/tech/nacra-control-plane/figure.png" alt="The control plane owns verdicts and leases while workers execute through adapters." loading="lazy"><span class="note-image-action">View full image ↗</span></a>

*The control plane owns verdicts and leases while workers execute through adapters.*

## The denominator of the control-plane benchmark

The project reports 344 commits per minute in a 40-minute soak with one nacrad, SQLite full synchronization, six execution slots and three concurrent 1 Hz readers. This measures trial commits alongside durable writes and reads. It does not measure model token throughput. Compressed rollout storage and a rebuildable query catalog also separate operational state from training scans. The single-daemon benchmark leaves multi-controller failover performance open.

Repository snapshot · mendotaAI · 2026-12-19 · [Nacra: Open-Source Control Plane for Agent Evaluation and RL Environments](https://github.com/mendotaAI/nacra/tree/db693c99b6624089cb7052a8ada321b3576773cf)
