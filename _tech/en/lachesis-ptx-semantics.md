---
date: '2026-12-17'
lang: en
published: true
layout: article
maintenance: daily-research
translation_source: assistant-authored bilingual notes
id: lachesis-ptx-semantics
title: 2026-12-17 | How Lachesis checks whether a GPU memory model promises too much
source_type: tech
source_url: https://p-b-p-b.github.io/blog/2026/lachesis-part-1/
long_read: true
tags:
- systems-reliability
- inference-serving
summary: Lachesis tests whether its PTX ordering rules admit behavior observed on
  three GPU generations.
permalink: /tech/en/lachesis-ptx-semantics/
published_at: '2026-12-25T08:47:23.970889+08:00'
updated_at: '2026-12-25T08:47:23.970889+08:00'
---
A GPU kernel can silently return a wrong value. The Lachesis authors describe an FBGEMM kernel in which one group overwrote a partial sum while another was still reading it. At the shapes it targeted, roughly one call in 70 was wrong. The issue has been fixed. Ordinary tests see a sample of schedules; a proof can cover every allowed schedule only after someone defines what “allowed” means.

## Define the claim at the PTX boundary

CUDA and Triton programs pass through PTX. Lachesis expresses ordering and visibility at this level in Lean. An overly permissive model can block proofs of valid kernels. An overly restrictive model can certify a kernel even though real hardware permits a failing execution. A rule tailored to one kernel can silently affect every later proof that relies on it.

<a class="note-image-link" href="/assets/images/tech/lachesis-ptx-semantics/figure.png" target="_blank" rel="noopener" aria-label="View original image"><img src="/assets/images/tech/lachesis-ptx-semantics/figure.png" alt="The same PTX goes to hardware and model so observed outcomes can be compared with allowed ones." loading="lazy"><span class="note-image-action">View original image ↗</span></a>

*The same PTX goes to hardware and model so observed outcomes can be compared with allowed ones.*

Participants include threads within a block, threads in other blocks and the asynchronous Tensor Memory Accelerator. Waiting for a copy’s completion can establish a fact about that copy. Visibility of other writes still depends on scope and ordering. These handoffs explain why sharing one GPU or receiving a completion notification is insufficient evidence that all earlier data is ready.

## Send the same program to the GPU and the model

The authors turn ambiguous ordering questions into small concurrent programs. They run those programs repeatedly on A100, H200 and B300 GPUs, record observed outcomes, then search model executions for the same PTX and check them in Lean. An observed outcome forbidden by the model challenges its semantics directly. Finite runs that never exhibit an outcome cannot prove it impossible. Paired controls help identify which ordering relation accounts for a result.

The team reports more than a thousand tests. One discrepancy flagged by the model involved the compiler fusing a multiply and an add, illustrating the remaining translation boundary between PTX and executed code. The model itself is about 1,900 lines of Lean excluding comments and proofs. This makes it more practical to trace individual rules to the manual and experiments; its size alone says little about correctness.

## What the first installment establishes

The team reported 26 issues in kernels and libraries and filed 13 reports with NVIDIA. These are separate reporting categories, not an additive count of independently confirmed defects. The authors outline the Blackwell FlashAttention-4 forward-kernel proof, including races, deadlock and floating-point error bounds. The detailed proof walkthrough is reserved for a later installment. This article’s independently examinable contribution is the work of grounding the semantics in three generations of hardware.

For inference operators there are two checks that can fail independently. A proof checker establishes what follows from the rules. Hardware tests expose disagreements between those rules and the machine. The second check matters after a GPU or compilation-path change even if the original proof still passes.

Bo Peng, Wenhao Chai, Zhifei Li · 2026-12-15 · [Lachesis: Proving GPU kernels in Lean (Part 1)](https://p-b-p-b.github.io/blog/2026/lachesis-part-1/)
