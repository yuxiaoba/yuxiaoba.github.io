---
date: '2026-12-17'
lang: en
published: true
layout: article
maintenance: daily-research
translation_source: assistant-authored bilingual notes
id: skydive-desktop-control
title: 2026-12-17 | How Skydive cancels stale desktop actions
source_type: tech
source_url: https://gaocegege.com/Blog/genai/codex-skydive
long_read: true
tags:
- agent-reliability
summary: Shipped artifacts show how display generations invalidate stale clicks and
  how user input cancels pending actions.
permalink: /tech/en/skydive-desktop-control/
published_at: '2026-12-25T08:47:23.970889+08:00'
updated_at: '2026-12-25T08:47:23.970889+08:00'
---
A desktop agent chooses a target just as the user moves to another display. The network may deliver a perfectly well-formed click that is now wrong. In gaocegege’s analysis of the macOS Skydive artifacts, the client needs two pieces of state: which screen layout an action refers to, and who currently controls input.

## A hotkey and an active session have different lifetimes

The author identifies three roles in the shipped Electron package, Skydive.app and SkydiveHelper.app. The host handles versions, settings and entry points. A roughly 255 KB resident helper registers a global hotkey and launches the main program. A roughly 18.2 MB native Swift/Metal engine handles media, screen capture and desktop input. The split keeps the shortcut available without keeping the whole capture session active.

<a class="note-image-link" href="/assets/images/tech/skydive-desktop-control/figure.png" target="_blank" rel="noopener" aria-label="View original image"><img src="/assets/images/tech/skydive-desktop-control/figure.png" alt="On user intervention the client releases held inputs and asks the remote side to discard pending actions." loading="lazy"><span class="note-image-action">View original image ↗</span></a>

*On user intervention the client releases held inputs and asks the remote side to discard pending actions.*

The update path reflects the same boundary. The host waits for an idle session to exit, retires the old helper and replaces the version. Swapping pieces during an interaction would complicate ownership of outstanding state. These are findings about process boundaries and code paths in distributed artifacts. They do not quantify background power use.

## Changing the display changes the lifetime of coordinates

A synchronous screenshot loop serializes uploads, model responses and actions. Skydive carries media and control events over a real-time connection. On a multi-display desktop, the pointer’s display gets the high-resolution view while the others appear as thumbnails. Text stays legible on the active display without hiding the rest of the workspace.

Selecting a thumbnail changes the layout and thus the meaning of a coordinate. The client increments a display generation and rejects actions computed against the old one. An accessibility-tree path associates labels with controls, prunes invisible subtrees and redundant containers, and sends differences from the previous tree. Local detail, a global overview and structured controls provide complementary information. The artifact analysis describes the paths without measuring a task-success or latency distribution against synchronous screenshots.

## Release held inputs when the user intervenes

Pausing new actions alone can leave a modifier key or mouse button held. The user’s next input then has the wrong meaning. The reported implementation separates the physical pointer from the model cursor and listens for physical input. On intervention it releases held inputs, waits briefly and tells the remote side to discard pending actions. A fresh view of the changed desktop supplies the basis for replanning.

Display switching invalidates coordinates. Human intervention invalidates the justification for a whole sequence of pending actions. The author also describes protected-focus checks and a countdown before selected clicks. These identify local points of control; their effectiveness under network jitter or rapid alternation between user and agent remains a runtime measurement question.

gaocegege · 2026-12-15 · [Codex 里的 Skydive 是如何实现桌面端 Computer Use 的](https://gaocegege.com/Blog/genai/codex-skydive)
