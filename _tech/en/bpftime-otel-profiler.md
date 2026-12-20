---
id: bpftime-otel-profiler
title: 2026-12-20 | What userspace CPU sampling and allocation probes can observe
date: '2026-12-20'
lang: en
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- observability
summary: The updated bpftime example validates two OpenTelemetry Profiles export paths
  with different target-process and host-policy requirements.
translation_source: assistant-authored Chinese and English
permalink: /tech/en/bpftime-otel-profiler/
long_read: true
source_url: https://github.com/eunomia-bpf/bpftime/tree/master/example/otel-ebpf-profiler
published_at: '2026-12-20T08:39:29.798896+08:00'
updated_at: '2026-12-20T08:39:29.798896+08:00'
---
## Keep the collector and change its execution environment

Continuous profiling asks which stacks consume CPU time. A collector inside a container may lack permission to load kernel eBPF. The bpftime example pins upstream OpenTelemetry eBPF Profiler v0.0.202632, keeps its source unchanged and handles system-call requests on the dynamically linked Go collector side. The collector continues to organize and export OpenTelemetry Profiles, while sampling support and stack unwinding use a userspace runtime. The repository already had a userspace probe example. This revision distinguishes two collection paths.

## Check exported frames for CPU sampling

CPU mode uses per-thread software performance events on same-user targets, excludes kernel execution and unwinds stacks in userspace. Targets can keep their ordinary loading environment. The example checks native C stacks using DWARF and symbolized Python 3 stacks. Acceptance requires exported Profiles containing native target frames and all four expected Python frames from entry point to hot leaf. A successful collector startup alone cannot establish that the consumer can identify where the target spent CPU time.

<a class="note-image-link" href="/assets/images/tech/bpftime-otel-profiler/method.png" target="_blank" rel="noopener" aria-label="Collector paths to CPU samples and in-process probes · View original image ↗"><img src="/assets/images/tech/bpftime-otel-profiler/method.png" alt="Collector paths to CPU samples and in-process probes" loading="lazy"><span class="note-image-action">View original image ↗</span></a>

*The upper branch samples target threads. The lower branch connects probe handlers to the target-side agent via shared memory.*

## Allocation probes have a different visibility boundary

To observe calls to malloc and free, probe mode loads a bpftime agent into the target process. Its handlers record stacks at the selected allocation and release events. Checks cover attachment and exported profiles. CPU samples describe where a thread was executing when sampled. Probe stacks describe specific function calls. Their distributions measure different things.

The host must already allow the necessary per-thread performance events. Reading a sibling process’s memory for symbolization is also subject to host policy even for the same user. Rootless operation therefore has a specific scope. The example establishes collection, symbolization and export on selected targets. It supplies no comparative overhead measurement or sample-loss rates across workloads.

eunomia-bpf · example updated 2026-12-19 · [OpenTelemetry eBPF Profiler on bpftime (Rootless Userspace)](https://github.com/eunomia-bpf/bpftime/tree/master/example/otel-ebpf-profiler)
