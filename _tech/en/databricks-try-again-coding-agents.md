---
id: databricks-try-again-coding-agents
title: 2026-12-04 | How the ranking changes when coding agents can revise a failed
  patch
date: '2026-12-04'
lang: en
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- coding-agents
summary: A developer can recognize that a patch is wrong without knowing which line
  to change.
translation_source: assistant
permalink: /tech/en/databricks-try-again-coding-agents/
long_read: true
source_url: https://www.databricks.com/blog/one-attempt-isnt-enough-letting-coding-agents-try-again-changes-leaderboard
published_at: '2026-12-04T08:52:44.287550+08:00'
updated_at: '2026-12-04T08:52:44.287550+08:00'
---
A developer can recognize that a patch is wrong without knowing which line to change. Databricks isolates that small piece of feedback in a coding benchmark. The first attempt measures what an agent can solve from the starting state. Later attempts also test whether it can abandon a failed hypothesis, which can change the ranking.

## Keep the workspace and limit the feedback

An agent edits the repository and a grader checks the result. After failure it hears how many checks passed and is asked to try again. It receives no failing test identity, diagnosis or reference patch. It edits its previous solution in the same workspace for up to five total attempts, stopping at success. Each point on the curve counts tasks solved at least once by that point. Files and feedback persist, so the fifth point measures iterative revision with memory.

The grader supplies a specific human capability: knowing when to request another attempt. A real user might overlook a defect or offer a precise counterexample. The protocol measures the narrower interaction in which failure is recognized and feedback is sparse. Omitting a simulated user also removes the possibility that its hints leak solutions or vary in helpfulness between agents.

<a class="note-image-link" href="/assets/images/tech/databricks-try-again-coding-agents/figure.webp" target="_blank" rel="noopener" aria-label="View original ↗"><img src="/assets/images/tech/databricks-try-again-coding-agents/figure.webp" alt="At right, limited feedback triggers another edit in the workspace left by the failed attempt." loading="lazy"><span class="note-image-action">View original ↗</span></a>

*At right, limited feedback triggers another edit in the workspace left by the failed attempt.*

## Why the two curves tell different stories

For SWE-bench-Live, the researchers curated 97 tasks whose reference patches passed three independent runs, reducing the chance that a retry merely escapes a flaky test. The 100 internal Databricks Bench V2 tasks come from observed coding-agent usage and include a workspace and rubric. Codex and Claude Code ran at high reasoning effort. Contamination detected in some recent models led the team to use versions with no detected contamination on the public set and newer versions on the internal set.

On the public suite, Sonnet 5 led GPT-6 Sol by nearly ten percentage points initially. After revision, Sol led by five. The GPT-6 configurations solved roughly 55–67% more tasks by the fifth attempt than on the first, a relative increase. The private suite started closer to saturation. Astra initially led Sonnet 5.5 and Sol by 9–11 points, but all three reached 95–97% by attempt five. Additional attempts can reverse an ordering on one workload and compress differences on another.

## When another attempt reinforces the mistake

On a format-detection task, an agent spent all five attempts refining CSV recognition. The failing check concerned invalid inputs throughout. The check count provided a stopping signal without identifying the assumption to revise. A persistent workspace preserves earlier investigation and can also preserve an unproductive line of reasoning. First-attempt success is relevant when only one response is possible. The cumulative curve better represents an iterative workflow, although its horizontal axis measures attempts and cannot establish equal-cost or equal-latency performance.

Databricks AI Research · 2026-12-03 · [One attempt isn't enough: Letting coding agents try again changes the leaderboard](https://www.databricks.com/blog/one-attempt-isnt-enough-letting-coding-agents-try-again-changes-leaderboard)
