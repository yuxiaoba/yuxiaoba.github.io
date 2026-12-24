---
id: agent-sandbox-trust-boundaries
title: 2026-12-24 | Sandbox isolation includes services that act for the agent
date: '2026-12-24'
lang: en
published: true
layout: article
maintenance: daily-research
translation_source: assistant
tags:
- agent-reliability
- systems-reliability
summary: Process-level file and network restrictions do not describe every external
  effect an agent workload can produce. The Berkeley RDI and Verina audit follows
  delegation. An agent can request an operation that a separate component performs
  with different authority.
source_type: tech
long_read: true
source_url: https://blog.verina.io/agent-sandbox-layers/
permalink: /tech/en/agent-sandbox-trust-boundaries/
published_at: '2026-12-24T08:56:42.147583+08:00'
updated_at: '2026-12-24T08:56:42.147583+08:00'
---
Process-level file and network restrictions do not describe every external effect an agent workload can produce. The Berkeley RDI and Verina audit follows delegation. An agent can request an operation that a separate component performs with different authority.

## Five layers, five distinct questions

The policy expresses the operator's intended permissions. Enforcement applies the rules across the available interfaces. Trusted services perform work on the agent's behalf, followed by the isolation runtime and the shared host kernel and hardware. The layers identify who owes each guarantee. A restriction on an agent's direct permissions and a restriction on side effects from a delegated service require separate evidence.

## Choosing the denominator

The authors report 198 findings across nine open-source sandboxes and rate 63 high or critical. In a subset of 101 findings the agent could read or change state on the host or in another sandbox. Of those, 53 involved trusted services. The denominator refers to findings with that particular outcome. It does not estimate deployment incident frequency or justify a product ranking. Disclosure is ongoing, so the public report gives layered aggregates and anonymized examples.

## From component guarantees to a workload guarantee

The proposed verification approach specifies each layer's guarantee and assumptions, then checks whether the layer below supplies what the layer above needs. For a service operated by another provider, the available evidence may be an interface contract. A verified isolation kernel would still leave operator policy, delegation and deployment configuration to justify. The audit provides evidence for examining those dependencies. A composed proof covering the entire workload remains proposed work.

Zhe Ye, Hantao Lou, Zhun Wang, Tianneng Shi, Dawn Song · 2026-12 · <a href="https://blog.verina.io/agent-sandbox-layers/">Breaking Agent Sandboxes, Layer by Layer</a>
