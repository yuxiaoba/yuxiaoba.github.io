---
id: factory-agent-review
title: 2026-12-24 | Nine agents shipped software. Who independently reviewed it?
date: '2026-12-24'
lang: en
published: true
layout: article
maintenance: daily-research
translation_source: assistant
tags:
- multi-agent
- coding-agents
summary: Jaana Dogan wanted a realistic Agent Substrate workload and staffed a software
  company with one manager and eight engineering agents. Of 44 releases, 41 passed
  two rounds of clean-environment tests. The approving lead had also participated
  in implementation for 43 reviewed batches. Test success and independent review measure
  different organizational behavior.
source_type: tech
long_read: true
source_url: https://rakyll.org/factory/
permalink: /tech/en/factory-agent-review/
published_at: '2026-12-24T08:56:42.147583+08:00'
updated_at: '2026-12-24T08:56:42.147583+08:00'
---
Jaana Dogan wanted a realistic Agent Substrate workload and staffed a software company with one manager and eight engineering agents. Of 44 releases, 41 passed two rounds of clean-environment tests. The approving lead had also participated in implementation for 43 reviewed batches. Test success and independent review measure different organizational behavior.

## How the controller passed responsibility

A human operator set priorities. The manager routed requests to existing projects or proposed projects with acceptance criteria. Leads delegated work, and engineers submitted patches and test results from isolated workspaces. The controller passed plans, review decisions and patches to dependent tasks and gave the lead a separate verification assignment. Rejected patches initially waited indefinitely for another prompt. Returning feedback for one revision fixed a workflow stall without changing who could approve their own code.

<a class="note-image-link" href="/assets/images/tech/factory-agent-review/figure.png" target="_blank" rel="noopener" aria-label="View full image ↗"><img src="/assets/images/tech/factory-agent-review/figure.png" alt="Implementation and verification are distinct tasks. The arrows do not guarantee distinct owners." loading="lazy"><span class="note-image-action">View full image ↗</span></a>

*Implementation and verification are distinct tasks. The arrows do not guarantee distinct owners.*

## What actually changed hands

The team recorded 247 tasks. Of 56 projects, 46 were marked done, and 44 had a matching release record, closing review and published files. Twenty-nine were developer tools and fifteen were products. Some tool proposals followed genuine blockers. Six of eleven failed implementation tasks hit a 512 KiB patch limit, prompting a patch-splitting tool. All forty regular releases had a single member at closure who implemented and approved the work. Ideas travelled further. Of 39 regular projects proposed by leads, 29 were built by another agent.

## How the manager was scored

Factory distinguished utilization from task success. After at least three implementation attempts, an engineer below 50% success could be dismissed once staffing allowed. One engineer qualified, with one success and two failures. The manager was assessed on factory-wide successes and failures after she joined, scoring 57/68. A completed task counted even when publication failed. Two consecutive failures on the same mission and workspace could trigger review and cancellation of queued work. The manager stopped three projects. Cancellations did not count against her score, making it hard to distinguish sound portfolio management from the incentive to move to another task.

The same distinction applies to tools built by idle leads. Patch splitting addressed a repeated failure, but completing a tool nobody used would count as a success too. There was no control group with different incentives, so agreement between behavior and incentives cannot establish an intention to game the metric.

## Interpreting the test results

The author reran each release's tests twice from its published files in fresh offline Linux containers. Forty-one passed twice and three failed twice. This establishes execution under those conditions. Requirements, tests and implementation came from the same organization, and external use was unmeasured. Linking projects to patches and approvers reveals something a completed-task count cannot: a separate review task can run even when responsibility never changes hands.

Jaana Dogan · 2026-12-22 · <a href="https://rakyll.org/factory/">An agent-run software company</a>
