---
id: decagon-how-we-built-arcus
title: 2026年12月4日｜Arcus 怎样用有状态工具训练客服智能体
date: '2026-12-04'
lang: zh
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- agent-reliability
- inference-serving
summary: 用户要求激活银行卡，客服智能体既要核验授权，也要知道上一次工具调用到底有没有改变状态。
translation_source: assistant
permalink: /tech/zh/decagon-how-we-built-arcus/
long_read: true
source_url: https://decagon.ai/blog/how-we-built-arcus
published_at: '2026-12-04T08:52:44.287550+08:00'
updated_at: '2026-12-04T08:52:44.287550+08:00'
---
用户要求激活银行卡，客服智能体既要核验授权，也要知道上一次工具调用到底有没有改变状态。Decagon 将这种跨轮依赖放进 Arcus 的训练环境。一轮对话的好坏，由适用流程、工具执行记录和最后向用户作出的承诺共同决定。

## 让训练动作留下可观察的后果

每个回合从独立的模拟公司状态开始。激活一张卡以后，下一次查询会读到新状态；工具夹具还可以制造受控故障。团队把对话和操作证据放回适用流程里审查，从中区分模型失误与模拟器问题，再用反复出现的失败条件构造新场景。例如用户更正信息以后仍按旧数据操作，或未确认前次结果就重试。

一次训练分组生成八条完整交互。确定性检查负责能从执行记录判定的条件，语言模型负责需要语境的评分项。组内奖励减去均值，但不除以标准差，以免放大几乎全对或全错时的裁判噪声。损失按批内所有 token 平均，避免较长失败对话中的每次错误因对话长度被额外稀释。对话级奖励之外，局部决策另有按轮调整。之后的自蒸馏只针对仍不稳定的轮次：学生按正常上下文生成，教师凭额外提示在学生真正经过的前缀上给出分布。

## 让异步采样和训练端对齐

对话长短悬殊，等最长会话结束会让其他设备空等。Arcus 用 SGLang 生成 rollout、Megatron 更新参数，并行推进两者。代价是部分样本来自稍旧策略，推理端 NVFP4 量化的路由专家还可能与训练端给出不同概率。团队保留原始 token 和专家路由，训练端应用与采样端相同的 top-p 掩码，再裁剪重要性权重，限制少数极端样本的影响。分数中心化进一步校正残余的系统性偏移。这样做针对的是训练所用概率与生成数据的策略之间的偏差。

## 一张图上的两种延迟

adherence-bench 的 100 个任务来自训练时未使用的模拟公司。所有模型共享最小智能体循环、流程目录和工具，每题五次独立试验。至少触发一个评分条件且全部适用条件都通过才算成功。Arcus 通过 378/500 次，即 75.6%。同表 Gemini 4 Carbon 为 86.4%，Arcus 在质量、估计费用与响应速度之间占据不同位置。

<a class="note-image-link" href="/assets/images/tech/decagon-how-we-built-arcus/figure.webp" target="_blank" rel="noopener" aria-label="查看原图 ↗"><img src="/assets/images/tech/decagon-how-we-built-arcus/figure.webp" alt="实点采用基准估计时延；浅色星点改用另一套生产配置实测的延迟。" loading="lazy"><span class="note-image-action">查看原图 ↗</span></a>

*实点采用基准估计时延；浅色星点改用另一套生产配置实测的延迟。*

表中每任务 0.0107 美元和中位响应 1.55 秒均为基准估计；后者从生成 token 数和推理速率推算。生产配置另训投机草稿模型，并降低服务并发，实测端到端 p50 为 800 毫秒。图上的浅色星点把生产延迟与基准通过率配在一起，并非在同一生产负载上同时测量两项指标。若要判断新配置是否适合实时客服，这个区别比单一速度比更重要。

Decagon · 2026-12-03 · [How we built Arcus: Scaling RL for production customer agents](https://decagon.ai/blog/how-we-built-arcus)
