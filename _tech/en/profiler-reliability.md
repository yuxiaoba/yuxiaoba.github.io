---
id: profiler-reliability
title: 2026-12-19 | Why a tested in-process profiler could still crash a PHP service
date: '2026-12-19'
lang: en
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- observability
- systems-reliability
summary: A PHP sampling crash connects cache ownership, test entry points and runtime
  coverage.
permalink: /tech/en/profiler-reliability/
translation_source: assistant
editorial_status: source-checked
long_read: true
source_url: https://www.datadoghq.com/blog/continuous-profiler-reliability-testing/
published_at: '2026-12-19T08:51:02.463797+08:00'
updated_at: '2026-12-19T08:51:02.463797+08:00'
---
A PHP sampling crash connects cache ownership, test entry points and runtime coverage.

## When a cache entry outlives its owner

In a production PHP incident investigated by Datadog, a third-party extension ran a callback on a native background thread in a non-thread-safe build. The main thread was waiting, but both threads shared the function’s runtime cache. To avoid repeated processing, the profiler kept function and file names in thread-local memory and stored pointers in that cache. Exiting the background thread freed the strings. When the main thread later ran the same function, a surviving cache entry still referred to the released memory and sampling crashed the process.

## Matching ownership to the cache lifetime

The team moved string ownership to PHP module globals, process-wide in the non-thread-safe build and scoped per PHP thread in thread-safe builds. I/O profiling was also disabled with this extension to avoid sampling the waiting thread while a callback changes the shared stack. These changes address the profiler’s failure path. The extension can still run PHP in an unsupported context, so fixing ownership in the profiler does not establish safety throughout the host runtime.

## Why the regression test uses CGI

Earlier integration tests used the CLI. Because a CLI program can be one long request, the profiler disables its cache optimization there to prevent unbounded growth. The tests consequently skipped the failing path. A CGI regression test enables caching, observes the same closure executing after the background thread exits and checks the return value and invocation count along with process survival. Other tests check that profiles reach their destination, stacks survive class unloading, and throughput and latency are measured with profiling on and off. Application survival and successful measurement each get a separate check.

Source · Florian Engelhardt · 2026-12-17 · [How we make Continuous Profiler reliable in production](https://www.datadoghq.com/blog/continuous-profiler-reliability-testing/)
