---
date: '2026-12-22'
published: true
layout: article
maintenance: daily-research
translation_source: assistant
writing_source: assistant
id: pytorch-alibaba-custom-linux-wheels-2026-12
title: 2026年12月22日｜PyTorch 把 Linux wheel 的依赖选择留给部署方
lang: zh
source_type: tech
long_read: true
source_url: https://pytorch.org/blog/customizing-pytorch-linux-wheels-for-managed-software-stacks/
tags:
- systems-reliability
summary: 云镜像已经维护加速器 SDK 时，把另一套运行库打进 PyTorch wheel 会引入两个潜在来源；什么都不带，又可能让 MPI 等依赖在目标机缺失。PyTorch
  2.16 的 Linux 打包流程开放了一个具体的定制点，把“要带走哪些库”与可复用的构建、修复和重打包步骤拆开。
permalink: /tech/zh/pytorch-alibaba-custom-linux-wheels-2026-12/
published_at: '2026-12-22T12:20:11.594768+08:00'
updated_at: '2026-12-22T12:20:11.594768+08:00'
---
云镜像已经维护加速器 SDK 时，把另一套运行库打进 PyTorch wheel 会引入两个潜在来源；什么都不带，又可能让 MPI 等依赖在目标机缺失。PyTorch 2.16 的 Linux 打包流程开放了一个具体的定制点，把“要带走哪些库”与可复用的构建、修复和重打包步骤拆开。

Joshua Zhu, Zhuo Wang, Sanhong Li · PyTorch · 2026-12-21 · [Customizing PyTorch Linux Wheels for Managed Software Stacks](https://pytorch.org/blog/customizing-pytorch-linux-wheels-for-managed-software-stacks/)

### 定制发生在 wheel 已经解包之后

构建者选择 custom 策略后，repair 工具解包 wheel，把其中的 torch 目录、架构和加速器配置交给下游 hook。hook 替代内置依赖复制器，直接修改解包目录；然后上游工具设置 wheel 内部的运行时查找路径、处理平台标签并重新打包。custom 模式若缺少 hook 会报错。这样按需定制复制策略时，维护者仍然能继承共享修复流程的变化。

<a class="note-image-link" href="/assets/images/tech/pytorch-alibaba-custom-linux-wheels-2026-12/official.webp" target="_blank" rel="noopener" aria-label="查看原图 ↗"><img src="/assets/images/tech/pytorch-alibaba-custom-linux-wheels-2026-12/official.webp" alt="下游选择随包分发的依赖，上游工具继续负责修复流程和重打包。" loading="lazy"><span class="note-image-action">查看原图 ↗</span></a>

*下游选择随包分发的依赖，上游工具继续负责修复流程和重打包。*

### 为什么“复制成功”还不足以运行

文章以打包 MPI、由部署环境提供加速器库为例。MPI 库被放入 torch/lib，动态加载器可以沿 wheel 内部路径找到它；外部 SDK 仍要由目标镜像提供兼容版本。若把插件放到其他目录，hook 还需处理对应的查找路径。运行库文件、加载顺序与 Python 安装元数据属于不同层次。自定义复制不会自动删除安装依赖；如果安装器仍被要求拉取 CUDA 运行包，原本希望复用的环境就可能被另一组依赖覆盖。

### 平台标签能承诺什么

默认情况下 custom 模式保留输入标签，也允许下游覆盖。把标签改成 manylinux_2_31 只会改变安装器看到的声明，工具检查其语法，不能借此证明 ABI 兼容。作者建议在干净的目标环境中核对库实际从哪里解析、安装器带来了什么，以及加速器操作能否运行。这个案例给出的是可审查的打包职责分工和示例；文章没有报告云端故障率或部署时延的前后对照。它对可靠性的直接意义在于，出错时可以分别定位构建产物、运行时发现和兼容性声明。
