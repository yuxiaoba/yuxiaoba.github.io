---
id: oss-scanner-maintainer-review
title: 2026-12-23 | How OSS Scanner reports, severity ratings and patches were assessed
date: '2026-12-23'
lang: en
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- agent-reliability
- systems-reliability
summary: Delivery, confirmation, a suggested patch and a merged repair are distinct
  events.
permalink: /tech/en/oss-scanner-maintainer-review/
translation_source: assistant-authored bilingual editorial notes
long_read: true
source_url: https://www.anthropic.com/research/oss-scanner-dec-2026
published_at: '2026-12-23T12:21:41.366414+08:00'
updated_at: '2026-12-23T12:21:41.366414+08:00'
---
Anthropic Frontier Red Team · 2026-12-22  
[OSS Scanner : Early results and updates](https://www.anthropic.com/research/oss-scanner-dec-2026)

## What happened after maintainers received reports?

Delivery, confirmation, a suggested patch and a merged repair are distinct events. Anthropic's two-month report covers 594 opt-in projects and 85,077 reports, with 21,337 issues patched by maintainers. Of the reports, 71,199 included a candidate that passed model review, while 12,213 included only rejected attempts. This distinction preserves context for maintainers without counting every generated edit as a usable repair. Reports with a candidate were more likely to be resolved within two weeks, although easier issues may also be more likely to receive one.

## Which judgment did external review measure?

In a December sample, 99 of 100 high or critical findings met the coordinated-disclosure bar. The remaining finding had already been reported publicly. The corresponding counts were 46/49 for medium and 39/51 for low. The bar includes security impact and novelty, and sampling reported cases leaves missed issues unmeasured. On 186 confirmed findings, scanner and external reviewer agreed on severity in 78% of cases. Reviewers could see the original rating, and maintainers could reasonably assess project impact differently.

<a class="note-image-link" href="/assets/images/tech/oss-scanner-maintainer-review/anthropic-2026-12-22-oss-scanner.png" target="_blank" rel="noopener" aria-label="View original ↗"><img src="/assets/images/tech/oss-scanner-maintainer-review/anthropic-2026-12-22-oss-scanner.png" alt="The severity matrix separates exact agreement from one-level and larger discrepancies." loading="lazy"><span class="note-image-action">View original ↗</span></a>

*The severity matrix separates exact agreement from one-level and larger discrepancies.*

## What do the 85% and 62% compare?

The report requires a patch both to resolve the reported issue and to introduce no new one. Among assessed patches, 85% of Claude-written fixes and 62% of maintainer-written fixes met both conditions. This differs from avoiding a rollback for 14 days or having a suggestion merged unchanged. Of merged fixes, 17% used the suggestion as supplied, 49% modified it slightly and the rest substantially rewrote or replaced it. Maintainer-written changes added a median of 45 lines versus 27 for Claude-written ones. Assignment was observational, limiting causal comparisons between authors while still revealing where review effort went.
