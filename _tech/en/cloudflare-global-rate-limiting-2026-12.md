---
date: '2026-12-22'
published: true
layout: article
maintenance: daily-research
translation_source: assistant
writing_source: assistant
id: cloudflare-global-rate-limiting-2026-12
title: 2026-12-22 | How Cloudflare finds the rate-limit counters that need global
  replication
lang: en
source_type: tech
long_read: true
source_url: https://blog.cloudflare.com/global-rate-limiting/
tags:
- systems-reliability
summary: 'A rate-limit key can stay below its threshold in every datacenter while
  its aggregate load overwhelms an origin. Reading a remote counter for every decision
  would add delay to ordinary requests. Cloudflare separates two tasks: discovering
  keys used in multiple locations and asynchronously replicating their increments.'
permalink: /tech/en/cloudflare-global-rate-limiting-2026-12/
published_at: '2026-12-22T12:20:11.594768+08:00'
updated_at: '2026-12-22T12:20:11.594768+08:00'
---
A rate-limit key can stay below its threshold in every datacenter while its aggregate load overwhelms an origin. Reading a remote counter for every decision would add delay to ordinary requests. Cloudflare separates two tasks: discovering keys used in multiple locations and asynchronously replicating their increments.

Andrew Jeffery, Andrei Berlin, Daniele Molteni · Cloudflare · 2026-12-21 · [Introducing global rate limiting](https://blog.cloudflare.com/global-rate-limiting/)

### Use geography to narrow the replication set

Rules keyed on a session or API key create a much larger keyspace than the subset active across regions. The team analyzed sampled request data and used optimistic and pessimistic estimates where exact counts were unavailable. In the observed ten-minute and twelve-hour windows, about 99% of counters were incremented in only one datacenter. Keys seen in two sites were more than a hundred times less common than keys seen in one. This distribution makes it economical to exchange small fingerprints widely while replicating relatively few counter values.

<a class="note-image-link" href="/assets/images/tech/cloudflare-global-rate-limiting-2026-12/official.webp" target="_blank" rel="noopener" aria-label="View original image ↗"><img src="/assets/images/tech/cloudflare-global-rate-limiting-2026-12/official.webp" alt="Datacenters enforce locally while a coordination layer aggregates counters and returns totals to the edge." loading="lazy"><span class="note-image-action">View original image ↗</span></a>

*Datacenters enforce locally while a coordination layer aggregates counters and returns totals to the edge.*

### Promote a key when a second site sees it

Locations report compact key fingerprints to a discovery service. Its top tier associates each fingerprint with the reporting datacenter. A matching report from a new location triggers promotion, after which the relevant sites replicate the counter up the hierarchy. A fingerprint collision can promote an unnecessary key and consume extra replication capacity. Enforcement still uses the actual counter. Separating the replication decision from enforcement makes a compact representation practical during discovery.

### Keep request handling local during propagation and failure

The lowest tier runs inside the FL2 request proxy. It increments local counters immediately, periodically sends deltas for datacenter aggregation, and forwards aggregates to regional peers. Lower tiers subscribe to aggregate values and apply backpressure if they fall behind. The in-memory system combines a cache policy with counter expiry to decide what to keep. A request can use a locally available total without a cross-region round trip.

During a spike, the true total can run ahead of the value visible at a particular site, admitting excess requests. Each site therefore also checks its own threshold and can enforce immediately. Datacenter-level protection remains available when global coordination is delayed or unavailable. The article reports the key distribution and a network spanning more than 340 datacenters, but gives no uniform propagation bound or measured P99. The early-access feature targets characteristics that span sites; IP-based rules ordinarily retain local counting.
