---
id: vllm-semantic-router-v0.5-ariadne
title: 2026年12月4日｜在一次编码会话里追踪模型路由的成本与依据
date: '2026-12-04'
lang: zh
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- agent-reliability
- inference-serving
summary: 一次编码任务可能发出上百个模型请求。
translation_source: assistant
permalink: /tech/zh/vllm-semantic-router-v0.5-ariadne/
long_read: true
source_url: https://vllm.ai/blog/2026-12-02-v0.5-vllm-sr-ariadne-release
published_at: '2026-12-04T08:52:44.287550+08:00'
updated_at: '2026-12-04T08:52:44.287550+08:00'
---
一次编码任务可能发出上百个模型请求。主循环要决定下一步做什么，子智能体执行分工，上下文压缩和生成会话标题也在调用模型。如果网关把它们当作同一种流量，便很难解释为什么一次本应便宜的压缩调用被交给大模型。vLLM Semantic Router v0.5 Ariadne 将每次选择与发起它的会话、请求类别和策略规则联系起来。

## 从一个问题得到可路由的信号

配置者写出一个有类型的问题，由决策模型返回概率，再由规则决定去向。问题可以要求二选一、多选、分数或文本区间，图像和视频还有区域及跟踪类型。若配置把问题交给缺少相应能力的模型，Router 在加载配置时就拒绝它。默认的 vela3-fast 能在 CPU 上运行，部署者可以把简单判断留在网关附近。

这种拆分允许同一个模型负责路由、守卫和评判所需的信号，插件按信号采取动作。System One Auto 允许小模型先答、难例再升级。编码会话还带上请求的来源类别，压缩与标题可分配给小模型，子智能体可以保持使用自己的模型，工具接连失败时另行升级。理解账单时，这些类别比全会话平均单价更有解释力。

## 网关如何认出同一条执行链

Router 现在可以直接提供 API，接收连接、验证客户端密钥，按监听端口执行模型白名单，并在停止接收新工作后排空已有请求。原先依赖外部代理的部署也可选择 extproc。内置运行时在不同硬件上执行决策模型；官方区分了已有支持的平台与尚未验证的 Ascend 路径。

客户端接入会写入网关位置、子智能体别名和上下文窗口。会话树把主调用、子任务和压缩关联起来，因此操作者看到一次模型切换时，可以回到发起它的具体步骤。还有一个影响时延的选择：若响应守卫需要检查完整回答，即使上游以流式生成，插件也要等读完后才能放行。

## 一条路由记录能说明多少钱

每条记录包含选中的路线、费用和比较基线。默认基线取该配方候选池里最贵的模型；把便宜请求从这个基线移走，得到的是相对这套假设的节省额。系统会计入网关自己的模型调用，以及服务商对缓存读写的不同计价，缺少价格的模型也不能自动当作免费。

<a class="note-image-link" href="/assets/images/tech/vllm-semantic-router-v0.5-ariadne/figure.webp" target="_blank" rel="noopener" aria-label="查看原图 ↗"><img src="/assets/images/tech/vllm-semantic-router-v0.5-ariadne/figure.webp" alt="线上回答与影子试验分开，记录和离线验证连接到人工批准。" loading="lazy"><span class="note-image-action">查看原图 ↗</span></a>

*线上回答与影子试验分开，记录和离线验证连接到人工批准。*

图中实线所代表的线上回答一旦发出就已确定。影子调度可以在共享的截止时间、token 和费用上限内尝试其他候选，再由 recipe-lab 在 sr-bench 上验证拟议的规则修改。超时只得到未决结果，最后由人决定是否采用。默认记录路由元数据，保留提示原文需另选捕获模式。官方文章给出了这条证据链的接口，示例账单使用说明性价格，实际节省仍取决于请求组合和所选基线。

vLLM Semantic Router · 2026-12-02 · [vLLM Semantic Router v0.5 Ariadne: Routing the World's Intelligence](https://vllm.ai/blog/2026-12-02-v0.5-vllm-sr-ariadne-release)
