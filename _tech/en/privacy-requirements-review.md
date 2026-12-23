---
id: privacy-requirements-review
title: 2026-12-23 | How Meta turns privacy requirements into reviewable engineering
  claims
date: '2026-12-23'
lang: en
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- agent-reliability
- systems-reliability
summary: Code describes how a product handles data today, while intended handling
  may live in policy or product documents.
permalink: /tech/en/privacy-requirements-review/
translation_source: assistant-authored bilingual editorial notes
long_read: true
source_url: https://engineering.fb.com/2026/12/14/security/exploring-ai-assisted-privacy-vulnerability-discovery/
published_at: '2026-12-23T12:21:41.366414+08:00'
updated_at: '2026-12-23T12:21:41.366414+08:00'
---
Collin Greene, Zach Miller · 2026-12-14  
[Exploring AI-Assisted Privacy Vulnerability Discovery](https://engineering.fb.com/2026/12/14/security/exploring-ai-assisted-privacy-vulnerability-discovery/)

## Establishing the intended behavior

Code describes how a product handles data today, while intended handling may live in policy or product documents. Even a deletion requirement needs a defined data category, service scope and applicable exceptions before engineers can judge compliance. Meta first reconciles overlapping requirements, keeps the link to the original policy and routes ambiguity to people who know the product. The authors identify this translation into checkable constraints as the hardest part of the front half of the process. It gives reviewers a shared claim to adjudicate.

## Why a candidate needs independent review

An independent reviewer looks for evidence against a candidate conclusion in the same product context. A local implementation may appear inconsistent with a requirement even though a different layer enforces the control, or the requirement may have been interpreted outside its intended scope. Surviving candidates still require severity assessment and human confirmation with product context. Separating validity from priority prevents an alarming description from moving straight into remediation without adequate evidence.

<a class="note-image-link" href="/assets/images/tech/privacy-requirements-review/meta-2026-12-14-ai-assisted-privacy-vulnerability-discovery.png" target="_blank" rel="noopener" aria-label="View original ↗"><img src="/assets/images/tech/privacy-requirements-review/meta-2026-12-14-ai-assisted-privacy-vulnerability-discovery.png" alt="Product requirements are refined and reviewed before candidates reach human adjudication." loading="lazy"><span class="note-image-action">View original ↗</span></a>

*Product requirements are refined and reviewed before candidates reach human adjudication.*

## What the reported 76% establishes

After months of iteration the team reports a 76% true-positive rate. The article supplies neither a full confusion matrix nor product-level sample counts or an independent missed-issue baseline. The number cannot establish what fraction of all real issues the system finds, or predict performance under a different privacy policy. Some investigations instead exposed ambiguous requirements. That is actionable in a maintained system: revising the product definition can change both a past conclusion and the basis for future reviews.
