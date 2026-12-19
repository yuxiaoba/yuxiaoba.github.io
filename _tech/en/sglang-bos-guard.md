---
id: sglang-bos-guard
title: 2026-12-19 | Why a short greeting could derail one MoE checkpoint
date: '2026-12-19'
lang: en
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- inference-serving
- observability
summary: A position-specific routing guard targets short-prompt collapse while distribution
  checks measure its side effects.
permalink: /tech/en/sglang-bos-guard/
translation_source: assistant
editorial_status: source-checked
long_read: true
source_url: https://github.com/sgl-project/sglang/pull/58929
published_at: '2026-12-19T08:51:02.463797+08:00'
updated_at: '2026-12-19T08:51:02.463797+08:00'
---
A position-specific routing guard targets short-prompt collapse while distribution checks measure its side effects.

## Finding where the output diverges

On DeepSeek-V4.1-Flash-1214, a simple greeting could elicit repeated hash marks or raw tags. Low-temperature decoding made a bad choice particularly persistent. The author of SGLang PR #58929 traced routing and activation by sequence position. Some experts normally produce large activations for the beginning-of-sequence token. When low-information tokens at later positions enter the same experts, the abnormal activation propagates. This diagnosis suggests a selective intervention that preserves genuine BOS behavior and changes routing elsewhere.

## Applying the guard before expert selection

The patch masks 22 selected experts on non-BOS positions while preserving routing for actual start tokens. Expert identities belong to a particular set of weights. The automatic guard checks the model type, 40-layer structure, 384 routed experts per layer and checkpoint identifier, and excludes the draft model. The CUDA path avoids an additional kernel launch per step. A rollout that must reproduce trainer-side routing has a different correctness requirement from an interactive chat service and can require the original route.

The selection of experts is itself informative. The contributor traced routing on 200 passages with verified BOS positions and checked candidates individually by ablation. Of an initial 92 candidates, 69 never fired on BOS but were commonly used by ordinary tokens or delimiters. Blocking every expert with a large activation could damage normal routing. This evidence motivated a small checkpoint-specific set.

## Stress-testing collapse and measuring side effects

The author tested both non-disaggregated TP8 and disaggregated serving on H20. Across 1,200 stress inputs covering English and Chinese greetings, repetitive prefixes and several temperatures, collapse fell from roughly half on baseline to 0/1,200 in both deployments. A teacher-forcing audit over 200 passages and 163,878 tokens found an overall NLL change of +0.00011, with different signs at early and late positions. Pooled accuracy on 8,250 paired deterministic items moved from 82.06% to 82.23%. The stress suite probes the symptom, while the distribution audit and paired benchmark probe side effects on this PR branch and checkpoint.

Source · yudian0504 · 2026-12-17 · [[Fix] dsv41: Fix DeepSeek-V4.1-Flash-1214 short-prompt output collapse by masking 22 BOS-sink MoE experts for non-BOS tokens](https://github.com/sgl-project/sglang/pull/58929)
