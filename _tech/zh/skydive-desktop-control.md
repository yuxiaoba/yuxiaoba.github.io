---
date: '2026-12-17'
lang: zh
published: true
layout: article
maintenance: daily-research
translation_source: assistant-authored bilingual notes
id: skydive-desktop-control
title: 2026年12月17日｜Skydive 怎样撤销已经过时的桌面动作
source_type: tech
source_url: https://gaocegege.com/Blog/genai/codex-skydive
long_read: true
tags:
- agent-reliability
summary: 本地交付产物展示了客户端如何处理切屏后的过时坐标，以及人机争用输入时的撤销顺序。
permalink: /tech/zh/skydive-desktop-control/
published_at: '2026-12-25T08:47:23.970889+08:00'
updated_at: '2026-12-25T08:47:23.970889+08:00'
---
桌面智能体刚决定点哪里，用户却把鼠标移到另一块显示器。网络能照常送达一条格式完全正确的点击指令，执行它仍然是错的。gaocegege 对 macOS 版 Skydive 的分析把桌面控制的延迟问题具体到了这一刻：客户端需要知道指令基于哪一幅画面，也需要知道谁现在掌握输入权。

## 常驻热键和实时会话有不同的生命周期

作者从本地交付的 Electron 包、Skydive.app 和 SkydiveHelper.app 中识别出三类职责。宿主管理版本、配置和入口；约 255 KB 的 Helper 常驻，注册全局热键，在用户唤起时启动主程序；约 18.2 MB 的原生 Swift/Metal 引擎负责采集屏幕、处理音视频和发出桌面输入。这让热键随时可用，又不要求整个采集与推理会话一直运行。

<a class="note-image-link" href="/assets/images/tech/skydive-desktop-control/figure.png" target="_blank" rel="noopener" aria-label="查看原图"><img src="/assets/images/tech/skydive-desktop-control/figure.png" alt="用户介入后，本地释放按键并通知远端清空队列，下一次动作需要新的画面。" loading="lazy"><span class="note-image-action">查看原图 ↗</span></a>

*用户介入后，本地释放按键并通知远端清空队列，下一次动作需要新的画面。*

这一界线也体现在更新过程。宿主先等待主程序在会话空闲时退出，再注销旧 Helper 并替换版本。若在一次交互中间分别替换热键进程和实时引擎，动作归属和状态同步都更难判断。报告给出的是交付产物中可辨识的进程、签名检查和升级路径，足以讨论职责划分，不能据此推算后台常驻的实际耗电。

## 切换屏幕也要切换坐标的有效期

每轮上传一张静态截图，等待模型完整回答，容易把多个往返串进一次简单操作。Skydive 通过实时连接传输屏幕和音频，并传递控制事件。对多屏桌面，它把指针所在显示器作为高清主视图，其他显示器压成缩略图。这样小字号文本在主屏上仍能读清，模型也得以看到还有哪些屏幕可选。

缩略图同时是导航入口。选中另一块屏幕后，同一个坐标的含义随画面布局改变。客户端在切换时更新画面代际，旧代际生成的动作会被挡下。除了像素，客户端还处理辅助功能树，将标题与控件关联，去掉不可见子树和多余容器，只发送相对前一版的变化。高清局部、缩略全局和结构化控件提供了三种互补信息。静态分析支持这种数据路径的判断，文章没有给出相对逐帧截图的任务成功率或端到端延迟分布。

## 当用户动手，先释放已经按下的键

人机共用同一个桌面时，仅仅暂停发送新动作还不够。如果上一个动作按住了修饰键或鼠标按钮，用户接下来的输入会被错误解释。按作者梳理的流程，客户端区分物理指针和模型光标，监听本地物理输入。检测到用户介入，先释放已按下的键和按钮，进入短暂等待，并通知云端丢弃队列中尚未执行的旧动作。模型必须看到变化后的桌面，才有条件重新规划。

切屏与人工接管解决的是两个不同的竞态。前者使旧坐标失效，后者使尚未完成的一系列动作失去执行依据。报告还描述对受保护输入焦点的检查及部分点击前的倒计时。它们给出了可检查的本地控制点；实际网络抖动或密集人机交替时，这些机制会拦下多少过时动作，仍需要运行时测量。

gaocegege · 2026-12-15 · [Codex 里的 Skydive 是如何实现桌面端 Computer Use 的](https://gaocegege.com/Blog/genai/codex-skydive)
