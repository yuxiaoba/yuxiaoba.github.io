---
id: posthog-attack-dec-2026-postmortem
title: 2026-12-21 | How inference keys ended up in PostHog telemetry
date: '2026-12-21'
lang: en
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- observability
- systems-reliability
summary: PostHog confirmed that 329 third-party inference keys were taken from plaintext
  data. Credentials in settings, copies in traces and the logs used to investigate
  each required different responses.
long_read: true
source_url: https://posthog.com/blog/posthog-attack-dec-2026
translation_source: assistant
permalink: /tech/en/posthog-attack-dec-2026-postmortem/
published_at: '2026-12-21T08:37:50.701105+08:00'
updated_at: '2026-12-21T08:37:50.701105+08:00'
---
An inference key can reach an observability platform through two paths. When an operator enters it in a dedicated setting, the platform knows it holds a credential. When an application includes the same value in a model input, conversation or query, the platform receives ordinary text. In its December 11 account, the PostHog Security Team confirmed that an intruder took 329 third-party AI provider keys from plaintext data between December 6 and 8. That distinction shaped both the investigation and the notifications.

## Each copy has its own access boundary

LLM traces preserve request contents so engineers can understand why a model took an action. If that content includes a key, persisting the trace creates another usable credential. Even when the settings copy is encrypted, the trace copy inherits ordinary event-data read permissions. PostHog identified LLM traces, AI chats and SQL queries as plaintext sources. Credential protection consequently extends to ingestion, query logging and the internal tools authorized to read those records.

PostHog separately confirmed that names and email addresses belonging to 321 customers had been viewed. This counts people. The 329 figure counts keys, while the company’s estimate of less than 0.5% affected uses organizations as its denominator. Adding the numbers would obscure whom the company needed to contact.

## Confirmed exposure and precautionary rotation

For confirmed exposures, the team coordinated revocation with providers and emailed 760 people whose projects had sent an affected key. Provider names and the last four characters helped recipients identify the credentials. For encrypted keys saved in AI Observability settings, the company treated access as possible and notified 2,365 owners and administrators to replace them. Which party could revoke a particular key determined what its notification asked the recipient to do.

The investigation also depended on logging coverage. PostHog found no evidence that customer analytics events or session recordings had been downloaded. Some internal traffic and services lacked logs. The team treated potentially accessed data as exposed where it could not resolve that uncertainty. Searching retained records cannot reconstruct actions that were never logged.

## Redaction at ingestion and evidence for investigation

PostHog reported redacting LLM traces, scrubbing query logs and masking secrets in internal settings. It described a further step to remove keys and passwords as AI events arrive, before storage. Moving that decision earlier reduces the number of plaintext copies downstream. The team also curtailed internal tools’ warehouse access and assigned dedicated database credentials restricted to the tables each service needs.

An internal AI-assisted log investigation tool alerted the team to the incident. PostHog moved toward continuous operation and committed to adding coverage for previously unlogged services and traffic. More complete records can help investigators establish scope, while the contents of those records and who can read them still require controls. The account documents one detection. It gives no measured false-positive rate, detection rate or mean detection time for continuous operation.

PostHog Security Team · December 11, 2026  
[PostHog got attacked. Here's what we're doing about it](https://posthog.com/blog/posthog-attack-dec-2026)
