---
id: sglang-bos-guard
title: 2026年12月19日｜短问候为何让一个 MoE 检查点反复输出井号
date: '2026-12-19'
lang: zh
published: true
layout: article
maintenance: daily-research
source_type: tech
tags:
- inference-serving
- observability
summary: 在特定检查点按序列位置限制专家路由，并分别检查短输入坍缩和整体分布。
permalink: /tech/zh/sglang-bos-guard/
translation_source: assistant
editorial_status: source-checked
long_read: true
source_url: https://github.com/sgl-project/sglang/pull/58929
published_at: '2026-12-19T08:51:02.463797+08:00'
updated_at: '2026-12-19T08:51:02.463797+08:00'
---
在特定检查点按序列位置限制专家路由，并分别检查短输入坍缩和整体分布。

## 输出退化从哪个位置开始

在 DeepSeek-V4.1-Flash-1214 上，一句简单问候有时会引出重复的井号或原始标签。低温解码本应让输出更稳定，却也会让异常选择一再获胜。SGLang PR #58929 的提交者没有把问题归结为采样温度，而是沿序列位置追踪路由与激活，发现部分专家在序列起始 token（BOS）上本来就会产生很大的激活。如果后续低信息量 token 也被路由到这些专家，局部异常会向后传播。这个定位给了修正方案一个可检验的条件：保留真正 BOS 的行为，只改变其他位置的专家选择。

## 把限制施加在专家选择之前

补丁只在非 BOS 位置屏蔽选定的 22 个专家，保留正常起始位置的路由。专家编号绑定到具体权重，因此识别门槛同时检查模型类型、40 层、每层 384 个路由专家和检查点标识，排除草稿模型。CUDA 路径将处理合入原有操作，避免为每一步附加一次 kernel launch。训练场景还有一个容易忽略的取舍：即使修正能让聊天更稳定，需要与训练器逐 token 对齐的 rollout 也可能要求保留原始路由。

候选专家的筛选本身也值得看。提交者在 200 段已核对 BOS 的文本上逐层记录路由，再逐个取消屏蔽观察副作用。最初圈出的 92 个候选中，69 个一次也没有在 BOS 触发，却常被普通 token 或分隔符使用。按“大激活”一个特征全屏蔽，会连正常路由一起损伤。最终方案之所以限定到一个很小的检查点专属集合，依据就在这组追踪与消融里。

## 压力集测坍缩，配对集测副作用

提交者在 H20 上分别测试非分离 TP8 和分离部署，使用中英文问候、重复前缀及多个温度构成 1,200 条压力输入，两种部署均为 0/1,200 次坍缩，基线约为一半。另一组 200 段文本、163,878 个 token 的 teacher-forcing 审计发现整体 ΔNLL 为 +0.00011，早期与后期位置的变化方向不同。8,250 个配对确定性样本的汇总准确率从 82.06% 到 82.23%。压力集验证了目标症状，后两项衡量改动是否扰动其他输出；这些数字属于该 PR 分支和指定检查点。

原文 · yudian0504 · 2026-12-17 · [[Fix] dsv41: Fix DeepSeek-V4.1-Flash-1214 short-prompt output collapse by masking 22 BOS-sink MoE experts for non-BOS tokens](https://github.com/sgl-project/sglang/pull/58929)
