---
date: '2026-12-10'
published: true
layout: article
maintenance: daily-research
translation_source: assistant
id: nccl-runtime-diagnostics
lang: zh
title: 2026年12月10日｜NCCL 如何定位拖慢整项作业的网卡
source_type: tech
source_url: https://developer.nvidia.com/blog/solve-nccl-communication-issues-faster-with-runtime-diagnostics/
long_read: true
tags:
- observability
- systems-reliability
summary: 八个 rank 的带宽对照与 512 个 rank 的配置比对，分别定位网卡竞争和配置漂移。
permalink: /tech/zh/nccl-runtime-diagnostics/
published_at: '2026-12-10T08:42:54.415535+08:00'
updated_at: '2026-12-10T08:42:54.415535+08:00'
---
一次集合通信要等所有参与者到齐。一张被别的进程占用的网卡，或者一台重装后选错网卡的机器，都能让所有 GPU 跟着等待，而每条链路看起来仍然在线。NVIDIA 的两组 NCCL 诊断示例把这个相似的表象拆成两个可以分别回答的问题：给路径施加负载时，哪对 rank 实际跑得慢？作业已经运行时，哪些 rank 的配置与其余参与者不同？

## 初始化时测路径，运行中比配置

主动诊断在创建 communicator 时同步运行，通过 `NCCL_RUN_DIAGNOSTICS=1` 开启。此时应用还没有开始在该 communicator 上发集合通信，可以用一段额外的启动时间测量硬件路径。NCCL 2.32 增加了通过 `ib_write_bw` 检查同 NIC 和跨 NIC 路径带宽的能力，在支持的平台上可使用主存或 GPU 内存。端口宣告速率描述的是链路能力；测试得到的是当时那一路通信能实际拿到的带宽。

RAS 诊断可以通过 `ncclras -D` 查询运行中的作业。每个进程已有的 RAS 子系统收集本地状态，再按 communicator 汇总，所以比较配置时无需在训练的数据路径上注入测试流量。2.32 扩大了检查范围，例如比较驱动版本、NVLink 链路数和速率、实际传输路径，以及影响 GPUDirect RDMA 的 PCIe 配置。硬件清单一致时，路径报告仍可能发现某台机器从 NVLink 回退到 PCIe。Xid 和 SXid 事件也能关联到机器，但读取内核日志需要相应权限。框架从 2.31 已有，文中的案例与本次新增检查应分开理解。

## 两个慢 rank 如何指向同一对网卡

第一个演示在两台节点上人为制造竞争。每台节点各四个 rank，端口上线状态与额定速率都正常。作者另起一个传输进程占用指定 NIC，让诊断在邻近节点间选择配对，每个 rank 最多测两个对端。检查比较的是同一组 rank 的带宽分布，偏离中位数超过 30% 才单列。八个 rank 中，中位数为 440.0 Gbit/s，最高为 440.4；rank 1 和 5 都只有 136.1 Gbit/s。两端一起变慢，把调查范围缩到了经过同一忙碌设备的路径。

带宽表本身无法说明是端口降速、拓扑问题还是资源竞争。作者接着查看该设备上的 RDMA 队列对，发现仍在传输的 `ib_write_bw` 进程。撤去这项竞争负载后再测，最慢、中位和最快分别为 439.6、440.7 和 441.2 Gbit/s。这样才把“慢的两个 rank”与“占用网卡的进程”联系起来。诊断在这两次测试中各用约 5.7–5.8 秒，属于启动成本。相对中位数的规则适合找少数异常参与者；若整组同时变慢，中位数也会一起下移。

## 八个未设置的值，如何拖慢 512 个 rank

第二个示例的作业横跨 64 台机器，每台八张 GPU，比上周慢约 30%。尝试看几个 rank 的启动日志很难碰到异常机器。RAS 把同一个环境变量的值分组，504 个 rank 明确设置了 `NCCL_IB_HCA`，另八个连续 rank（504–511）都未设置。把“未设置”也视为一组是定位的关键。如果只比较出现过的字符串，就会得到所有值一致的结论。

这八个 rank 恰好属于一台重装节点。缺少设置后，NCCL 自动挑选的适配器包含一张面向存储的 NIC，整次 all-reduce 被最慢参与者拖住。示例里驱动、ECC 和 NVLink 检查均正常。RAS 汇总只花了 41.8 毫秒，这是该次配置查询耗时，不能与主动带宽测试的时间直接比较。

## 从差异值追到生效的配置文件

确认变量不一致后，还要判断值从何处进入进程。NCCL 按优先级读取启动环境、用户配置和系统配置。示例中 launcher 向所有节点传入相同环境，也没有用户级配置，最后找到重装节点上的旧版系统配置文件。修复后要重新创建 communicator 才能读入正确设置；下一次启动时，512 个 rank 的取值一致，吞吐恢复。

两个例子中的诊断结果都是提示信息。第一个例子的归因证据来自去掉竞争负载后的带宽回升，第二个来自修复配置、重启并观察吞吐恢复。跨 rank 的异常值告诉运维人员该看哪里，前后两次观测才回答了什么真正拖慢作业。

[Solve NCCL Communication Issues Faster with Runtime Diagnostics](https://developer.nvidia.com/blog/solve-nccl-communication-issues-faster-with-runtime-diagnostics/) · Stephen Sachs, Maxim Moraru, David Ozog, Viacheslav Bolnykh, Theofilos Ioannis Manitaras · 2026-12-09
