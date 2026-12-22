---
date: '2026-12-22'
published: true
layout: article
maintenance: daily-research
translation_source: assistant
writing_source: assistant
id: pytorch-alibaba-custom-linux-wheels-2026-12
title: 2026-12-22 | How PyTorch lets distributors choose which libraries travel in
  a Linux wheel
lang: en
source_type: tech
long_read: true
source_url: https://pytorch.org/blog/customizing-pytorch-linux-wheels-for-managed-software-stacks/
tags:
- systems-reliability
summary: A cloud image may already maintain its accelerator SDK, while a PyTorch wheel
  still needs to carry an MPI library. Bundling another accelerator runtime creates
  competing sources; leaving out every library risks unresolved dependencies. PyTorch
  2.16 introduces a Linux packaging customization point that separates library selection
  from the shared build, repair and repack stages.
permalink: /tech/en/pytorch-alibaba-custom-linux-wheels-2026-12/
published_at: '2026-12-22T12:20:11.594768+08:00'
updated_at: '2026-12-22T12:20:11.594768+08:00'
---
A cloud image may already maintain its accelerator SDK, while a PyTorch wheel still needs to carry an MPI library. Bundling another accelerator runtime creates competing sources; leaving out every library risks unresolved dependencies. PyTorch 2.16 introduces a Linux packaging customization point that separates library selection from the shared build, repair and repack stages.

Joshua Zhu, Zhuo Wang, Sanhong Li · PyTorch · 2026-12-21 · [Customizing PyTorch Linux Wheels for Managed Software Stacks](https://pytorch.org/blog/customizing-pytorch-linux-wheels-for-managed-software-stacks/)

### Customization happens after unpacking

With the custom policy selected, wheel repair unpacks the artifact and passes its torch directory, architecture and accelerator configuration to a downstream hook. The hook replaces the built-in dependency copier and modifies the directory in place. Upstream tooling then sets wheel-local lookup paths, handles platform tags and repacks the artifact. A missing hook in custom mode is an error. Distributors can change copying policy while retaining future changes to the shared repair process.

<a class="note-image-link" href="/assets/images/tech/pytorch-alibaba-custom-linux-wheels-2026-12/official.webp" target="_blank" rel="noopener" aria-label="View original image ↗"><img src="/assets/images/tech/pytorch-alibaba-custom-linux-wheels-2026-12/official.webp" alt="Downstream policy selects bundled dependencies while shared tooling completes repair and repacking." loading="lazy"><span class="note-image-action">View original image ↗</span></a>

*Downstream policy selects bundled dependencies while shared tooling completes repair and repacking.*

### A successful copy is only one part of runtime resolution

In the article's example, the wheel includes MPI while the deployment supplies accelerator libraries. The hook places MPI in torch/lib, where wheel-local search paths can find it. The target image must still supply compatible external SDK libraries. Plugins placed elsewhere may require additional runtime paths. Library files, loader behavior and Python installer metadata are separate concerns. A custom copy policy does not remove Python requirements. An installer still instructed to fetch CUDA runtime packages can introduce another set of dependencies.

### What a platform tag promises

Custom mode preserves the input tag unless the distributor overrides it. Setting manylinux_2_31 changes the declaration seen by installers. The tool checks tag syntax, while ABI compatibility requires separate validation. The authors recommend a clean target environment to inspect actual library resolution, installer dependencies and accelerator operations. The article supplies a concrete packaging contract and example without a before-and-after cloud failure or deployment latency study. Its operational value lies in being able to diagnose the artifact, runtime resolution and compatibility declaration separately.
