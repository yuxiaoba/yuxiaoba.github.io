---
id: population-serving
title: 2026-12-23 | Learning from inference when each model sees different tasks
date: '2026-12-23'
lang: en
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- inference-serving
- self-improvement
summary: Conventional evolution strategies can give several perturbed weight sets
  the same problem.
permalink: /tech/en/population-serving/
translation_source: assistant-authored bilingual editorial notes
long_read: true
source_url: https://bair.berkeley.edu/blog/2026/12/21/population-serving/
published_at: '2026-12-23T12:21:41.366414+08:00'
updated_at: '2026-12-23T12:21:41.366414+08:00'
---
Akshat Gupta, Marquita Ellis, Gopala Anumanchipalli, Leshem Choshen · Original 2026-11-11 · BAIR edition 2026-12-21  
[Learning Continually from Inference Compute](https://bair.berkeley.edu/blog/2026/12/21/population-serving/)

## Using served requests to estimate an update

Conventional evolution strategies can give several perturbed weight sets the same problem. In serving, a user normally receives one answer and the request stream changes. Population serving samples Gaussian perturbations of shared model parameters and gives each variant its own traffic. At the end of the window, scores weight the perturbation directions, updating the common model before a fresh population is sampled. Request outcomes supply the learning signal without generating a set of alternate answers for each user. Scoring and managing multiple weight variants still have a cost.

## Separating traffic variation from judge error

To distinguish receiving different tasks from receiving bad scores, the authors start with verifiable tasks including Countdown and Sudoku, then vary the judge separately. Models can learn from distinct samples, but biased scores propagate through shared weights. With errors confined to one input region, scores fell by 0.058 inside it and 0.065 elsewhere. In another run, correcting a judge that randomly flipped 80% of rewards let the score recover from 0.14 to 0.58 over 150 iterations, versus 0.65 with a clean judge throughout. Repairing feedback recovered much of the loss without erasing its history.

<a class="note-image-link" href="/assets/images/tech/population-serving/bair-2026-12-21-population-serving.png" target="_blank" rel="noopener" aria-label="View original ↗"><img src="/assets/images/tech/population-serving/bair-2026-12-21-population-serving.png" alt="Different parameter perturbations serve distinct requests before rewards update the common model." loading="lazy"><span class="note-image-action">View original ↗</span></a>

*Different parameter perturbations serve distinct requests before rewards update the common model.*

## Task progress comes with forgetting

Of 27 model and general-benchmark score combinations, 26 fell below their starting values. The authors keep the initial weights and pull the current parameters 0.5% back toward them after each update. Paired 300-iteration runs on one model per task reduced the Sudoku model's average loss on GSM8K, MMLU and IFEval from 9.1 to 2.1 points. The small change on Sudoku development performance was not significant. These controlled results establish feasibility with scoreable traffic. Missing feedback and differences between user populations remain open deployment conditions.
