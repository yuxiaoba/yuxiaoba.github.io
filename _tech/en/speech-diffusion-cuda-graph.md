---
id: speech-diffusion-cuda-graph
title: 2026-12-20 | Why CUDA Graph capture failed only inside a speech service
date: '2026-12-20'
lang: en
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- inference-serving
summary: Diffio captured deterministic denoising and checked decoded audio sample
  by sample on 232 clips with frozen transcripts.
translation_source: assistant-authored Chinese and English
permalink: /tech/en/speech-diffusion-cuda-graph/
long_read: true
source_url: https://pytorch.org/blog/capturing-a-diffusion-trajectory-in-a-cuda-graph-inside-a-running-speech-service/
published_at: '2026-12-20T08:39:29.798896+08:00'
updated_at: '2026-12-20T08:39:29.798896+08:00'
---
## Put the boundary around the denoising loop

Diffio’s speech-cleaning model pairs an autoregressive language-model path with diffusion. Repeated launches of the same GPU kernels make host-side scheduling a recurring cost. CUDA Graphs record the sequence for replay at stable addresses. The team drew each request’s initial noise outside capture and included only deterministic denoising inside. One scheduler owned private input buffers. Keeping decoder cache indices on the CPU also removed repeated lookups from GPU to host.

## Another thread changed the capture conditions

The graph captured successfully in isolation. In the integrated service a word-alignment thread performed CUDA work during the same interval, tripping the default global checks for unsafe operations. Restricting checks to the capturing thread resolved the observed failure in combination with the private buffers and single scheduler. Driver inspection scope and buffer ownership answer separate questions. One determines which operations trigger capture checks. The other determines who can overwrite an address between replays.

## Test the waveform and time the local path

On PyTorch 2.9 and CUDA 12.8 with one RTX PRO 6000 Blackwell, median time for one minute of input fell from 16.445 to 12.916 seconds, about 21%. The clock included local transcription, alignment and output generation. Gateway, storage and scoring were outside it. With transcripts frozen, the decoded PCM samples matched the baseline on every one of 232 clips. Comparing WAV bytes would have counted timestamp changes as audio differences.

The team also tried compiling the whole language-model path. First use cost about 117 seconds and a new shape cost about 62 seconds. Even if compilation could finish before capture, the tested configurations did not establish a full-request latency gain. The narrower boundary left per-request randomness outside the graph and made it possible to validate both timing and output with the service’s actual threads running.

Nathan Harmon (Diffio AI) · 2026-12-18 · [Capturing a Diffusion Trajectory in a CUDA Graph Inside a Running Speech Service](https://pytorch.org/blog/capturing-a-diffusion-trajectory-in-a-cuda-graph-inside-a-running-speech-service/)
