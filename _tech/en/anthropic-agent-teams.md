---
id: anthropic-agent-teams
title: 2026-12-16 | How much sooner can a larger agent team reach the same score?
date: '2026-12-16'
lang: en
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- multi-agent
- self-improvement
summary: When an organization can run tens of thousands of agents, deployment counts
  and time to a useful result require different measurements. The Anthropic Institute
  pairs internal platform observations with experiments that vary team size under
  controlled conditions.
translation_source: assistant-authored paired Chinese/English reading notes
long_read: true
source_url: https://www.anthropic.com/institute/scaling-agents
permalink: /tech/en/anthropic-agent-teams/
published_at: '2026-12-16T08:48:36.747319+08:00'
updated_at: '2026-12-16T08:48:36.747319+08:00'
---
When an organization can run tens of thousands of agents, deployment counts and time to a useful result require different measurements. The Anthropic Institute pairs internal platform observations with experiments that vary team size under controlled conditions.

## Platform records describe how work is organized

By October about 43,000 agents ran concurrently on Anthropic’s most-used internal platform, alongside about 5,300 employees company-wide. The share of agents working in teams of at least ten rose from 1% in March to 72% in October. The estimated share of work on tasks requiring at least a human workweek rose from about 4% to 70%. Those estimates can include human guidance and depend on task selection and model-based estimates of human time. Parallel instances, team membership and estimated task duration do not translate directly into a count of employees replaced.

<a class="note-image-link" href="/assets/images/tech/anthropic-agent-teams/figure.png" target="_blank" rel="noopener" aria-label="With the same model, scaling exponents range from 0.38 to 0.91 across 14 tasks."><img src="/assets/images/tech/anthropic-agent-teams/figure.png" alt="With the same model, scaling exponents range from 0.38 to 0.91 across 14 tasks." loading="lazy"><span class="note-image-action">View original ↗</span></a>

*With the same model, scaling exponents range from 0.38 to 0.91 across 14 tasks.*

## Hold score constant and measure time to reach it

In controlled tests the authors vary team size and compare wall time to the same score. On a training-step optimization task, 20 agents reached comparable performance in about half the time required by five. Four times the team for twice the speed implies a scaling exponent near 0.5. At equal resource use per active instance, total agent time to target would rise. This distinguishes the compute premium for meeting a deadline from the performance a smaller team can eventually attain.

## Setup time and coordination limit extrapolation

The report compares teams of ten, 30 and 100 on 14 internal tests and explores fitting a fixed setup delay separately. Independent regions of a codebase can be explored in parallel, whereas dependent edits require waiting or coordination. Scaling factors vary even with the model held fixed. Anthropic also classifies 26% of its internal AI R&D in August as Claude-led, up from under 1% in February. That is an institutional classification. Controlled time-to-score experiments support a trade between compute and elapsed time, while isolating the cause of organization-wide research progress would require different evidence.

The Anthropic Institute · 2026-12-15 · [Evidence from scaling agents at Anthropic](https://www.anthropic.com/institute/scaling-agents)
