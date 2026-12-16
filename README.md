# Awesome SkyDive [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

**English** | [简体中文](./README_CN.md)

> A curated list of **OpenAI Skydive** resources, open-source alternatives, real-time voice + video-streaming computer-use agents, architectures, benchmarks, and tutorials.
>
> **中文导览**：精选整理 **OpenAI Skydive** 及 2026 年底爆发的实时语音 + 视频流桌面操控（Streaming Computer Use）开源平替、双脑架构、本地极速引擎与安全实战资源。

## Contents

- [What is Skydive?](#what-is-skydive)
- [Comparison of Top Open-Source Alternatives](#comparison-of-top-open-source-alternatives)
- [Open-Source Alternatives](#open-source-alternatives)
  - [Flagship & Dual-Brain Agents](#flagship--dual-brain-agents)
  - [Cross-Platform Desktop Clients](#cross-platform-desktop-clients)
  - [100% Local & Offline Runtimes](#100-local--offline-runtimes)
  - [Ultra-Fast Native Rust / Swift / Go Implementations](#ultra-fast-native-rust--swift--go-implementations)
  - [MCP-Integrated & Robotics Extensions](#mcp-integrated--robotics-extensions)
- [Core Architectural Patterns](#core-architectural-patterns)
- [Benchmarks & Evaluation](#benchmarks--evaluation)
- [Deep Dives & Guides](#deep-dives--guides)

---

## What is Skydive?

Launched by OpenAI in December 2026 (led by former Apple Shortcuts creator Ari Weinstein's team), **Skydive** replaced the slow discrete `screenshot -> think -> click` Computer Use loop with a **continuous live desktop video stream + direct voice tokens**, reaching up to **300+ clicks/minute** (17×–26× faster than prior screenshot agents). Because official Skydive launched exclusively for macOS behind ChatGPT Pro tiers, the open-source ecosystem rapidly released 20+ model-agnostic, cross-platform, and fully local alternatives.

---

## Comparison of Top Open-Source Alternatives

| Project | Stars (Launch Wave) | Stack / License | Platforms | Model Support | Key Highlights |
| :--- | :---: | :--- | :--- | :--- | :--- |
| **[Freefall](https://github.com/walidboulanouar/freefall)** | ★ 6,800+ | Python + Native macOS App (`MIT`) | macOS 14+ (Win/Linux preview) | OpenAI, Claude, Gemini, OpenRouter, Ollama, Codex CLI | Dual-brain (Planner + 736ms Decision Model), line-by-line streaming execution, Background mode, 1ms local instant commands |
| **[OpenSky](https://github.com/saadkamal/opensky)** | ★ 880+ | JavaScript (`MIT`) | macOS, Windows, Linux | ChatGPT, Gemini (Live audio+video) | Apple-notarized & Windows-signed installers, auto-updater, Hyprland/Wayland docs |
| **[iCode Dive](https://github.com/icodehq/icode-dive)** | ★ 330+ | Go Sidecar (`Apache-2.0`) | Cross-platform | Any vision LLM | Zero telemetry, searchable Console replay, policy engine, target-anchored Confirm Pill |
| **[localdive](https://github.com/EschatiaLabs/localdive)** | ★ 180+ | Python / npm (`Apache-2.0`) | macOS, Windows, Linux (X11) | 100% Local Ollama (first-token logprobs) | Zero cloud cost, voice + vision + action fully on-device, `npx localdive` / `brew` / `scoop`, MCP |
| **[DeskDive](https://github.com/lymvista/DeskDive)** | ★ 75+ | Rust 16.3 MB (`MIT / Apache-2.0`) | Linux X11, Win, macOS | DeepSeek, Gemini 4 Live, Dexter 0.8B, VLX 2B, Ollama | Zero Electron shell, 5.74ms 1080p capture, 10.74ms stop ack, ~40 steps/s local pointer, MCP stdio server |

---

## Open-Source Alternatives

### Flagship & Dual-Brain Agents

- **[walidboulanouar/freefall](https://github.com/walidboulanouar/freefall)** — *"Talk, it clicks."* The leading MIT-licensed open-source alternative to OpenAI Skydive. Streams change-gated ScreenCaptureKit frames and partial voice transcripts; uses a fast Decision Model (736ms for 5 typed judgments) alongside any Planner LLM; supports Dry-run, Background (no cursor hijacking), Drive, and Guide modes, plus double-Esc emergency stop.
- **[wr-web/openskydive](https://github.com/wr-web/openskydive)** — Python (`Apache-2.0`) real-time streaming desktop computer-use agent with live screen + voice and streaming actions.

### Cross-Platform Desktop Clients

- **[saadkamal/opensky](https://github.com/saadkamal/opensky)** — Polished cross-platform (macOS / Windows / Linux) open-source Skydive alternative with Apple-notarized DMG, signed Windows EXE, Linux AppImage, and Gemini/ChatGPT Live voice + screen support.
- **[Valen-Team/open-skydive](https://github.com/Valen-Team/open-skydive)** — Cross-platform (`Apache-2.0`) desktop steering and live canvas annotation agent with local ASR, OCR, click-approval safeguards, and MCP server integration (Claude Code, Codex, Cursor).
- **[Abhishek764/opensky](https://github.com/Abhishek764/opensky)** — Cross-platform PySide6 (`MIT`) voice & text desktop automation agent that sees your screen, clicks, types, and draws on-screen guidance.
- **[ThinkFlowLab/openSkydive](https://github.com/ThinkFlowLab/openSkydive)** — The openSkydive agent streams your screen and makes 147 correct clicks a minute at 396 ms reaction, about 71% of Skydive-level speed and 6× a screenshot-loop agent. Talk or type a task on macOS, Windows or Linux, with any model, cloud or local (`Apache-2.0`). It asks before it sends, deletes or pays, double-Esc stops it, and Claude Code, Codex and Cursor can hand it tasks over MCP. Duplex voice is next. [Website](https://thinkflowlab.ai/openskydive/).

### 100% Local & Offline Runtimes

- **[EschatiaLabs/localdive](https://github.com/EschatiaLabs/localdive)** — Fully local, free, open-source audio + screen computer-use assistant powered by Ollama (`0.12.11+` first-token logprobs decider) with zero API keys required.
- **[Steelman-Labs/open-skydive](https://github.com/Steelman-Labs/open-skydive)** — macOS agentic voice control (`Apache-2.0`) pairing local MLX speech models with multimodal LLMs and interruptible execution.
- **[obangw/OpenSkydive](https://github.com/obangw/OpenSkydive)** — Open-source macOS voice desktop assistant (`MIT`) combining MOSS-Live 1.1 and NorthCUA-Pro for continuous desktop control.

### Ultra-Fast Native Rust / Swift / Go Implementations

- **[lymvista/DeskDive](https://github.com/lymvista/DeskDive)** — 16.3 MB single native Rust binary (`MIT / Apache-2.0`) with `<6 ms` 1080p capture, `10.7 ms` emergency stop ack, `49 ms/step` desktop loops (`<25 ms/step` with Dexter 0.8B), and built-in MCP stdio server.
- **[icodehq/icode-dive](https://github.com/icodehq/icode-dive)** — Local-first Go sidecar runtime (`Apache-2.0`) featuring a floating Dive Bar, full task history & frame replay Console, and target-anchored Confirm Pill.
- **[zicojiao/opendive](https://github.com/zicojiao/opendive)** — Native Swift (`MIT`) open-source Skydive alternative built specifically for macOS.
- **[abuzar0013/spacedive](https://github.com/abuzar0013/spacedive)** — Native Swift (`MIT`) macOS real-time AI voice computer-use agent powered by the Gemini Live API.
- **[UllrAI/OpenSkydive](https://github.com/UllrAI/OpenSkydive)** — Native SwiftUI + AppKit (`Apache-2.0`) macOS desktop guidance and control agent with on-device speech.
- **[colonelpanic8/freefall](https://github.com/colonelpanic8/freefall)** — Unofficial native Rust client (`MIT`) for Linux (Wayland/X11) & Android with WebRTC, click-through ink overlays, and floating bar.

### MCP-Integrated & Robotics Extensions

- **[LambdaHumanoid/Awesome-skydive-robotics](https://github.com/LambdaHumanoid/Awesome-skydive-robotics)** — Curated experiments, demos, and benchmarks exploring Skydive-style streaming computer-use interfaces for embodied AI and robotics.

---

## Core Architectural Patterns

Modern open-source Skydive implementations converge on five engineering pillars:

1. **Change-Gated Screen Streaming** — Capturing via OS-native APIs (`ScreenCaptureKit` on macOS, `DXGI` on Windows, `X11/PipeWire` on Linux) and transmitting only changed, downscaled, timestamped frames rather than full-resolution static polling.
2. **Dual-Brain Planning + Fast Decision Split** — Offloading bounded real-time checks (*"is this speech for me?", "is the step done?", "is this click destructive?"*) to sub-second **System One Decision Models** (or local logprobs), reserving frontier VLMs strictly for planning.
3. **Line-by-Line Streaming Execution** — Emitting one atomic command per line (`click x y`, `type "..."`, `press return`) and executing each line immediately upon newline arrival.
4. **Zero-LLM Instant Grammar** — Routing deterministic navigation (`scroll down`, `next tab`, `zoom in`) directly to OS input APIs in ~1 ms.
5. **Hard Safety Gates & Physical Preemption** — Mandatory confirmation pills before irreversible actions (send/delete/pay), privacy app-exclusion masks (`--exclude-app`), Dry-run overlays, and instant hardware preemption (double-Esc or touching the physical mouse/keyboard).

---

## Benchmarks & Evaluation

- **[OSWorld](https://os-world.github.io/)** — Real-world cross-application desktop computer-use benchmark (OSWorld v2.1 used as a key speed & success benchmark for streaming agents).
- **[ScreenSpot / ScreenSpot-Pro](https://github.com/njucckevin/SeeClick)** — GUI grounding benchmarks measuring element localization precision across high-resolution desktop monitors.

---

## Deep Dives & Guides

- **[Skydive 开源平替盘点：24 小时狂飙 6800 星，全平台能跑](https://www.blueleap.pro/news/skydive-oss)** — Comprehensive technical teardown of Freefall, OpenSky, iCode Dive, localdive, and DeskDive.
- **[OpenAI Skydive 首批体验与原理解析](https://www.blueleap.pro/news/openai-skydive)** — First-hand walkthrough of OpenAI Skydive's live video-streaming computer-use paradigm.
- **[Decision 决策大模型生态位全景综述](https://www.blueleap.pro/news/decision-models-2026)** — Why fast System One decision models power the new generation of real-time desktop agents.


---

## Related Awesome Lists

- [Awesome-Decision-Models](https://github.com/sleep2agi/Awesome-Decision-Models) — System One / Decision Models, single-pass calibrated APIs, open-weight routers & tabular predictors.
- [Awesome-Voice-AI](https://github.com/sleep2agi/Awesome-Voice-AI) — Ultra-low-latency TTS, voice cloning, real-time voice agents, streaming ASR & omni audio models.
- [Awesome-Computer-Use](https://github.com/sleep2agi/Awesome-Computer-Use) — Desktop & mobile CUAs, GUI grounding models, OS harnesses, sandboxes & OSWorld benchmarks.
- [Awesome-Browser-Use](https://github.com/sleep2agi/Awesome-Browser-Use) — Browser-Use agents, MCP/CLI browser drivers, headless/stealth infra & web extraction engines.

---

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, **Sleep2AGI** has waived all copyright and related or neighboring rights to this work.
