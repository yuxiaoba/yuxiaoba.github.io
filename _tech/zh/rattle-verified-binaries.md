---
id: rattle-verified-binaries
title: 2026年12月20日｜Rattle 的证明从哪里开始，又在哪一层结束
date: '2026-12-20'
lang: zh
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- systems-reliability
summary: 从函数契约到 x86-64 可执行文件，Rattle 用同一条语义链解释优化后程序的行为，也把前端与机器模型的假设暴露出来。
translation_source: assistant-authored Chinese and English
permalink: /tech/zh/rattle-verified-binaries/
long_read: true
source_url: https://github.com/anthropics/rattle
published_at: '2026-12-20T08:39:29.798896+08:00'
updated_at: '2026-12-20T08:39:29.798896+08:00'
---
## 调用者怎样替代一次运行时检查

Rattle 是一种类 Rust 的依赖类型语言。项目给出的向量取值函数没有运行时边界检查：调用者要证明索引小于向量长度，函数则承诺返回该位置的元素。前置条件和后置条件用证明助手 AnTT 表达。定义在编译器中间表示 MIR 上的语义，把这些契约转换成可检查的证明义务。对系统程序而言，这让一个低层指针操作的正确性可以追溯到调用点必须满足的条件。

## 编译后的字节怎样继承契约

每个后端需要证明从 MIR 降低到机器程序时保留原程序语义，这项义务也覆盖自托管的优化后端。项目用一个小型表达式编译器展示了证明落点：先写解释器作为规约，再证明 Linux 模型加载并运行生成的字节后，打印值与解释器返回值相符。这样，读者可以针对一个可观察效果检查整条链，而不仅看某个优化变换是否局部正确。

另一个例子是 zlib 解压缩。三个实现使用同一份约 500 行的规约，其中一个实现涉及内联 AVX-512 汇编。项目报告，在初步整文件解压测试中，已验证实现约为 libdeflate 的 1.5 倍速度。这个例子展示了一份功能规约如何容纳不同的优化实现。该数字的适用范围是项目给出的初步解压测试，尚不能据此推断其他程序的性能。

## 可信边界包括前端、检查器和环境

Rattle 的表层语言尚无独立形式语义，因此源码到 MIR 的翻译属于可信部分。另一端的定理止于形式化的 x86 和 Linux 模型；项目用实际软件检验模型行为，但模型与物理机器的一致性仍是一项假设。自举还依赖未验证的 AnTT 实现及其构建工具链。对链接 C 的程序，外部函数的契约被当作公理。

目前目标限于无 glibc 的 x86-64 Linux，文档把跨进程分布式系统验证列为开放问题。面向系统可靠性，这份研究预览值得读的地方是能逐层追问“哪项行为已证明，哪一层仍须信任”。作者明确说明项目未经安全审计、已停止维护；百毫秒以内的增量构建是项目目标，并非覆盖各种程序的性能保证。

Anthropic · 仓库初始提交于 2026-12-17 · [Rattle: Rust-like Dependently-Typed Language for End-to-End Formal Verification to x86-64 Binaries](https://github.com/anthropics/rattle)
