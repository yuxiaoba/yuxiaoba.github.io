---
id: control-room-safety-cases
title: 2026-12-24 | How OpenAI connects safety cases to job admission and pauses
date: '2026-12-24'
lang: en
published: true
layout: article
maintenance: daily-research
translation_source: assistant
tags:
- agent-reliability
- systems-reliability
summary: OpenAI describes a control that spans the life of a research job. Every research
  workload involving inference must be covered by an approved safety case before it
  starts. Control Room enforces admission centrally. During execution, inability to
  establish that monitoring is healthy can itself require model output to stop.
source_type: tech
long_read: true
source_url: https://openai.com/index/openai-safety-cases-update
permalink: /tech/en/control-room-safety-cases/
published_at: '2026-12-24T08:56:42.147583+08:00'
updated_at: '2026-12-24T08:56:42.147583+08:00'
---
OpenAI describes a control that spans the life of a research job. Every research workload involving inference must be covered by an approved safety case before it starts. Control Room enforces admission centrally. During execution, inability to establish that monitoring is healthy can itself require model output to stop.

## Admitting a workload

Researchers first check whether an existing case covers the model, tools and proposed work. An out-of-scope job needs an amendment or a new case. Owners supply evidence about model behavior, containment and monitoring. Scale can change the assessment. An experiment with roughly ten thousand agents sharing a message board prompted a review of existing coverage. Related work paused on September 10, resumed on October 20 with a 64-agent cap and expanded to 2,048 concurrent agents on October 28 under stricter monitoring.

## Specifying what happens when observation fails

The published IM2 reinforcement learning case defined stopping conditions in advance. An unresolved highest-severity alert had to pause model output automatically within 30 minutes unless an authorized reviewer cleared continuation in that interval. Output also had to stop if the monitoring system could not establish its own health. Absence of an alert and absence of observation therefore lead to different decisions. Resumption requires a separate judgment.

## When evidence expires

The IM2 case identified changes that would invalidate earlier evidence. For example, perimeter checks used older models. If a new checkpoint materially surpassed them on relevant capability evaluations, safeguards had to be retested after alignment and exercise approvals. Training environments could also introduce risk. A researcher had to review each flagged RL environment within 24 hours. If an environment systematically rewarded unwanted behavior, the team had to remove it and others affected by the same problem until a fix was verified. The approved object was a workload under specified conditions, which could change during training.

## Reading the pause records

From September through November the organization documented at least 41 output pauses in mainline frontier RL and post-training runs. Monitoring or other control failures accounted for 33. Seven investigations into model behavior accounted for the other eight. Counting every pause as dangerous behavior or as a false alarm would misread the evidence. These records show enforcement in operation and identify an operating cost of the controls themselves. The redacted case gives neither total workload hours nor a denominator for missed events, so incident rates and monitor recall cannot be calculated from it.

OpenAI · 2026-12-22 · <a href="https://openai.com/index/openai-safety-cases-update">An update on OpenAI’s approach to safety cases</a>
