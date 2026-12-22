---
date: '2026-12-22'
published: true
layout: article
maintenance: daily-research
translation_source: assistant
writing_source: assistant
id: anthropic-claude-opus-5-6-sonnet-5-6-2026-12
title: 2026-12-22 | Choosing Claude 5.6 by cost per task and the route a request takes
lang: en
source_type: tech
long_read: true
source_url: https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6
tags:
- inference-serving
- agent-reliability
summary: Opus 5.6 and Sonnet 5.6 keep their predecessors' token prices, but the cost
  of a coding task also depends on reasoning effort, tool use and context growth.
  Anthropic plots capability against cost per rollout and describes conditions under
  which a different model may handle a request.
permalink: /tech/en/anthropic-claude-opus-5-6-sonnet-5-6-2026-12/
published_at: '2026-12-22T12:20:11.594768+08:00'
updated_at: '2026-12-22T12:20:11.594768+08:00'
---
Opus 5.6 and Sonnet 5.6 keep their predecessors' token prices, but the cost of a coding task also depends on reasoning effort, tool use and context growth. Anthropic plots capability against cost per rollout and describes conditions under which a different model may handle a request.

Anthropic · 2026-12-21 · [Introducing Claude Opus 5.6 and Claude Sonnet 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)

### Equal token prices can produce different bills

Opus costs $4 per million input tokens and $20 per million output tokens, with Sonnet at $2 and $10 respectively. Anthropic reports that Sonnet 5.6 brings more tool information into context and costs around 10% more at defaults in Claude Code. On FrontierCode 2.0 at medium effort, Sonnet rose from 15% to 47% while cost per rollout rose from $0.37 to $0.59. At low effort it scored 42% for $0.48. On the same benchmark, medium-effort Opus improved from 31% to 56% at lower cost per rollout. The price list alone cannot predict these changes.

<a class="note-image-link" href="/assets/images/tech/anthropic-claude-opus-5-6-sonnet-5-6-2026-12/official.webp" target="_blank" rel="noopener" aria-label="View original image ↗"><img src="/assets/images/tech/anthropic-claude-opus-5-6-sonnet-5-6-2026-12/official.webp" alt="The provider lists which models may take over when safeguards trigger for different request categories." loading="lazy"><span class="note-image-action">View original image ↗</span></a>

*The provider lists which models may take over when safeguards trigger for different request categories.*

### Compare effort at a common task definition

The summary table generally uses the highest reported effort, whereas the cost curves expose multiple operating points. Judging whether more effort pays requires adjacent points on the same task and success criterion. Anthropic's internal computational materials science evaluation shows a different curve: medium-effort Opus 5.6 scored 46 versus 33 for its predecessor at roughly two thirds of the cost per task. An internal task distribution can illustrate the shape of a trade-off without predicting an engineering team's workload.

### Routing can change the executing model

Classifiers redirect some requests in high-risk categories to older models. For example, some pretraining research requests on Opus 5.6 go to Opus 5.5, with a switch notice in the conversation. Anthropic estimates that the pretraining classifier affects fewer than 0.1% of sessions and acknowledges false positives on legitimate work. That estimate concerns one classifier across sessions; a specialist team's rate could differ. For a long-running agent, the entry model, the model actually handling a step and the effort setting are distinct operating conditions. Aggregating costs and successes solely by entry model can mix changes in tool trajectories with service-side rerouting.
