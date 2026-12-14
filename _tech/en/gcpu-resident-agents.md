---
id: gcpu-resident-agents
title: 2026-12-14 | GCPU keeps a coding agent’s tool turns on the GPU
date: '2026-12-14'
lang: en
published: true
layout: article
maintenance: daily-research
source_type: tech
long_read: true
source_url: https://github.com/Generated-Computers/GCPU
tags:
- coding-agents
- inference-serving
summary: GCPU puts scheduling, inference and lightweight tools in a resident CUDA
  graph. One A100 delivers earlier first tokens, with a cost in tail token gaps and
  limits on tools that need a host.
translation_source: assistant
permalink: /tech/en/gcpu-resident-agents/
published_at: '2026-12-14T08:35:24.747463+08:00'
updated_at: '2026-12-14T08:35:24.747463+08:00'
---
An agent that reads a file or edits a line often needs only a short tool result before inference can resume. Conventional deployments divide that turn among an inference server, a host orchestrator and a container. Generated Computers’ GCPU puts the model, scheduler and lightweight tool workspaces on one GPU. With Llama-3.1-8B and 16 concurrent users on one A100, median first-token latency fell from 193 ms on vLLM to 80 ms. Both served 1,127 tokens/s. A user can see the first token sooner even when the node produces exactly the same number of tokens per second.

## A CUDA graph launched once

The host loads the weights, builds a CUDA graph and starts it. A scheduler kernel in the persistent graph picks the next agents to run, and the model uses vLLM’s compute kernels. When an agent calls a tool, the in-graph runtime, agentd, reads the call, checks its policy and executes supported shell, Git, Python or SQLite operations in the agent’s GPU workspace. The result returns to a session whose KV cache is still resident. Only the new input needs processing, avoiding another trip through host processes with the conversation history.

Local clients submit requests through shared memory. Remote clients can use one-sided RDMA to write to GPU-accessible memory. The boot process can be suspended once the graph takes over. This defines the scope of the CPU measurement. At 64 concurrent RDMA users, GCPU produced 2,471 tokens/s using 0.00 server CPU cores. vLLM produced 2,417 tokens/s using 1.49 cores. Calls requiring a host process or network access can go to a restricted host worker. GPU-only mode declines them.

<a class="note-image-link" href="/assets/images/tech/gcpu-resident-agents/gcpu.png" target="_blank" rel="noopener" aria-label="Clients above the resident GPU scheduling and tool loop, with host boot and optional host execution below"><img src="/assets/images/tech/gcpu-resident-agents/gcpu.png" alt="Clients above the resident GPU scheduling and tool loop, with host boot and optional host execution below" loading="lazy"><span class="note-image-action">View original image ↗</span></a>

*Follow the green arrows through scheduling, inference, tool execution and resumption. Conversation KV and workspace files persist on the right.*

## Earlier prefills change the wait between tokens

As concurrency rose from four to 64 on one A100-SXM4-80GB, median first-token latency went from 74 to 257 ms on GCPU and from 92 to 491 ms on vLLM. The multi-turn resume measurement is closer to an agent returning from a tool. GCPU took 37.5 ms, against 58.0 ms for vLLM, with total throughput of 295.2 and 294.4 tokens/s respectively. Keeping session state resident and starting prefills earlier changes where the user spends time waiting.

An earlier prefill also competes with active decodes. At 16 users the median gap between output tokens was the same, but the 95th-percentile gap was 38 ms on GCPU and 13 ms on vLLM. A first-token dashboard would miss those occasional pauses after output begins. Across four models the project reports ordinary decode throughput within about 1% of vLLM. The first-token gain has a different denominator from steady-state throughput.

## What a cheaper workspace fork buys

A new workspace branch shares the original files and records differences on write. Agents can try several patches against one starting state, verify each one and discard losing branches. GCPU quotes about 15 microseconds for a workspace fork. The complete operation is more informative. Across 128 branches of a 500-file, 3.9 MiB repository, forking, patching, verifying and producing diffs took 0.33 seconds. The host baseline copied file trees and used bwrap for isolation. Its 24.36 seconds included 5.54 seconds of copying. The test measures the cost of processing candidates once available. It gives no estimate of the model’s probability of proposing a correct patch.

Tool granularity changes the result. A thousand isolated search, transform and check turns took 0.72 seconds on the GPU against 93.96 seconds with bwrap. A different test ran 100 complete encrypted Python and SQLite jobs, each with environment creation, key exchange, input transfer, execution, result retrieval and cleanup. One GPU execution slot finished them sequentially in 12.77 seconds. The unencrypted host baseline took 12.03 seconds. Removing a sandbox startup matters much less once the unit of work includes a full job lifecycle.

## Which turns fit on the card?

Short turns that repeatedly touch the same state fit this design well. Large multithreaded native builds, network-dependent tools and Python jobs requiring unported native extensions still depend on host capabilities. For tasks dominated by such steps, the relevant measurement includes host round trips and execution along the actual tool sequence. The encrypted mode decrypts data on the GPU. Validation inside hardware confidential VMs remains on the project roadmap. Tool coverage and the distinction between software isolation and validated hardware guarantees both matter to deployment.

Generated Computers. Arip Asadulaev publicly introduced the project on December 12, 2026. [GCPU project and measurements](https://github.com/Generated-Computers/GCPU)
