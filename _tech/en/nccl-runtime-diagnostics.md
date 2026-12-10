---
date: '2026-12-10'
published: true
layout: article
maintenance: daily-research
translation_source: assistant
id: nccl-runtime-diagnostics
lang: en
title: 2026-12-10 | How NCCL isolates a NIC that slows an entire job
source_type: tech
source_url: https://developer.nvidia.com/blog/solve-nccl-communication-issues-faster-with-runtime-diagnostics/
long_read: true
tags:
- observability
- systems-reliability
summary: An eight-rank bandwidth test and a 512-rank configuration query isolate NIC
  contention and configuration drift.
permalink: /tech/en/nccl-runtime-diagnostics/
published_at: '2026-12-10T08:42:54.415535+08:00'
updated_at: '2026-12-10T08:42:54.415535+08:00'
---
A collective completes at the pace of its slowest participant. A busy NIC and a reimaged node selecting the wrong NIC can both leave every link online while every GPU waits. NVIDIA’s NCCL walkthroughs ask two different questions. Which pair underperforms when the path carries traffic? Which ranks differ from their peers while the job is already running?

## Exercise paths at initialization and compare configuration at runtime

Active diagnostics run synchronously during communicator creation when enabled with `NCCL_RUN_DIAGNOSTICS=1`. Application collectives have yet to use the communicator, so the job can spend a few seconds exercising the path. NCCL 2.32 adds bandwidth validation using `ib_write_bw` on same-NIC and cross-NIC paths, using host or GPU memory where supported. A negotiated port rate describes link capability. The measurement shows how much bandwidth that path can actually obtain at that moment.

A running job can instead be queried with `ncclras -D`. The RAS subsystem already present in each process gathers local state and compares it across the communicator without adding test traffic to the training data path. Version 2.32 extends checks to driver versions, NVLink counts and speeds, transport paths and PCIe configuration relevant to GPUDirect RDMA. Even with identical device inventories, path reporting can expose a fallback from NVLink to PCIe. Xid and SXid events can be attributed to hosts when privileges permit reading the kernel log. The framework dates to 2.31, so the walkthroughs illustrate the overall diagnostic approach as well as the expanded checks.

## How two slow ranks narrow the search to a busy path

The first walkthrough injects contention on a two-node system with four ranks per node. Link state and advertised rate look normal. A separate transfer occupies one NIC while the diagnostic pairs ranks on neighboring nodes, testing up to two peers per rank. A result more than 30% away from the group median is listed individually. Across eight ranks the median was 440.0 Gbit/s and the maximum 440.4. Ranks 1 and 5 each reached just 136.1 Gbit/s. Seeing the two endpoints together narrowed the investigation to a path through the occupied device.

Bandwidth alone cannot identify contention, a topology issue or a downgraded port. Inspecting the device’s RDMA queue pairs identified the active `ib_write_bw` process. Removing that competing load and repeating the measurement produced a minimum, median and maximum of 439.6, 440.7 and 441.2 Gbit/s. That intervention connected the outliers to a specific cause. Each diagnostic took about 5.7–5.8 seconds at startup. A relative threshold can identify a few unusual participants, but a uniformly slow group also has a lower median.

## Eight unset values in a 512-rank job

The second walkthrough follows a job on 64 eight-GPU nodes running about 30% slower than the previous week. Sampling a few startup logs could easily miss the affected host. RAS grouped ranks by the value of `NCCL_IB_HCA`. Exactly 504 had an explicit setting and the remaining eight, ranks 504–511, had none. Treating absence as a value is crucial. Comparing only strings that were present would have made the configuration appear consistent.

Those eight ranks belonged to one reimaged host. Automatic adapter selection there included a storage-facing NIC, leaving every all-reduce waiting for the slowest participant. Checks of drivers, ECC and NVLink were clean in the example. The RAS report took 41.8 milliseconds. That measures a configuration query and has a different purpose from the active bandwidth test.

## Trace the differing value back to the effective configuration

NCCL reads settings from the launch environment, user configuration and system configuration in precedence order. Here the launcher exported the same environment everywhere and there was no user configuration. The remaining source was a stale system file on the reimaged node. The correction took effect on communicator creation. After restart, the report showed agreement across all 512 ranks and throughput recovered.

Both modes report conditions for inspection. In the first case, bandwidth recovery after removing the competing load supported the diagnosis. In the second, agreement after the configuration fix and restored throughput closed the investigation. The outlier identifies where to look. The follow-up observation connects it to the job’s slowdown.

[Solve NCCL Communication Issues Faster with Runtime Diagnostics](https://developer.nvidia.com/blog/solve-nccl-communication-issues-faster-with-runtime-diagnostics/) · Stephen Sachs, Maxim Moraru, David Ozog, Viacheslav Bolnykh, Theofilos Ioannis Manitaras · 2026-12-09
