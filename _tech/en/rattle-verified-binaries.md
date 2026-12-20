---
id: rattle-verified-binaries
title: 2026-12-20 | Where a Rattle proof starts and where it ends
date: '2026-12-20'
lang: en
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- systems-reliability
summary: Rattle connects function contracts to x86-64 executables and makes the assumptions
  at its frontend and machine-model boundaries explicit.
translation_source: assistant-authored Chinese and English
permalink: /tech/en/rattle-verified-binaries/
long_read: true
source_url: https://github.com/anthropics/rattle
published_at: '2026-12-20T08:39:29.798896+08:00'
updated_at: '2026-12-20T08:39:29.798896+08:00'
---
## How a caller discharges a runtime check

Rattle is a Rust-like dependently typed language. Its vector accessor omits a runtime bounds check: callers prove the index is smaller than the vector length, and the function guarantees the result corresponds to that element. Preconditions and postconditions are written in the AnTT proof assistant. Formal semantics on the compiler’s MIR intermediate representation turn these contracts into proof obligations. A low-level pointer operation can thus be traced to a condition at each call site.

## How the executable inherits a contract

Each backend must establish that lowering from MIR preserves program semantics, an obligation that extends to the self-hosted optimizing backend. A small expression compiler makes the endpoint concrete. An interpreter supplies the specification. The theorem states that when the Linux model loads and runs the emitted bytes, their printed value agrees with the interpreter. This gives the reader an observable effect to follow across the whole chain.

The zlib demonstration puts three implementations under a common specification of about 500 lines, covering even inline AVX-512 assembly. The project reports about 1.5 times libdeflate’s speed for a verified implementation in a preliminary whole-file decompression benchmark. The shared contract accommodates several optimization choices. The performance evidence applies specifically to that decompression test.

## The frontend, checker and environment remain in the trusted base

The surface language lacks independently defined semantics, so translation from source to MIR is trusted. At the other end, the theorem terminates at a formal x86 and Linux model. Running real software exercises the model, while correspondence to physical hardware remains an assumption. Bootstrapping also depends on the unverified AnTT implementation and its build toolchain. For C calls, the declared foreign-function contract is taken as an axiom.

The current target is x86-64 Linux without glibc. Verification of distributed systems spanning processes remains an open question. For systems readers, the research preview provides a way to ask which layer establishes each behavior and which assumptions the next layer inherits. The authors describe the project as unaudited and unmaintained. Sub-100-ms incremental compilation is a stated goal rather than a performance guarantee across programs.

Anthropic · initial repository commit 2026-12-17 · [Rattle: Rust-like Dependently-Typed Language for End-to-End Formal Verification to x86-64 Binaries](https://github.com/anthropics/rattle)
