---
date: '2026-12-22'
published: true
layout: article
maintenance: daily-research
translation_source: assistant
writing_source: assistant
id: openrouter-securing-inference-supply-chain-2026-12
title: 2026-12-22 | How OpenRouter checks endpoint identity and data retention claims
lang: en
source_type: tech
long_read: true
source_url: https://openrouter.ai/blog/announcements/securing-the-inference-supply-chain/
tags:
- inference-serving
- observability
summary: 'Selecting a model at a router leaves several questions open: which checkpoint
  served the request, whether the provider forwarded it, and who could read the prompt
  after completion. OpenRouter combines observed endpoint behavior, periodic audits
  and hardware attestation, each addressing a different question.'
permalink: /tech/en/openrouter-securing-inference-supply-chain-2026-12/
published_at: '2026-12-22T12:20:11.594768+08:00'
updated_at: '2026-12-22T12:20:11.594768+08:00'
---
Selecting a model at a router leaves several questions open: which checkpoint served the request, whether the provider forwarded it, and who could read the prompt after completion. OpenRouter combines observed endpoint behavior, periodic audits and hardware attestation, each addressing a different question.

Sasha Blumenfeld · OpenRouter · 2026-12-21 · [Securing the inference supply chain: how OpenRouter tests and audits providers](https://openrouter.ai/blog/announcements/securing-the-inference-supply-chain/)

### Attributing an observation to an endpoint

Scheduled synthetic requests are pinned to one endpoint and carry a fresh, single-use identifier. A later access to that identifier can be traced to the endpoint that received the prompt. Timing matters because fetching an attachment during a request may be expected. The announcement covers 1,436 endpoints at 88 providers, including 1,162 on the public zero-retention list. A triggered probe provides evidence to investigate; a quiet probe cannot establish that every log was deleted on time.

<a class="note-image-link" href="/assets/images/tech/openrouter-securing-inference-supply-chain-2026-12/official.webp" target="_blank" rel="noopener" aria-label="View original image ↗"><img src="/assets/images/tech/openrouter-securing-inference-supply-chain-2026-12/official.webp" alt="Shields identify provider data-policy tiers, allowing callers to narrow the eligible set." loading="lazy"><span class="note-image-action">View original image ↗</span></a>

*Shields identify provider data-policy tiers, allowing callers to narrow the eligible set.*

### Checking endpoint identity across signals

Separate synthetic tests inspect model behavior, transport, timing, caching and media handling. A plausible answer may coexist with evidence of a changed checkpoint, mixed backends or undisclosed forwarding. Two nominally independent endpoints sharing an upstream provider would also change an operator's redundancy assumptions. The report identifies signal classes and failure modes without publishing detection accuracy, so endpoint coverage cannot be converted into a miss rate.

### What a narrower route set guarantees

The new ZDR tiers take effect on December 24 according to the announcement. Verified ZDR adds independent review of the request path, logs, caches, telemetry and cloud configuration, with probes continuing between audits. TEE routing checks hardware attestation, published software identity and a key bound to the enclave before encrypting the request. OpenRouter rechecks enclaves every few minutes and stops using keys that have gone an hour without reverification. A TEE request with no eligible endpoint returns 404. A caller can handle this as an availability event without silently relaxing its data-handling requirements on a retry.
