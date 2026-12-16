# Awesome SkyDive [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[English](./README.md) | **简体中文**

> 精选整理 **OpenAI Skydive** 及 2026 年底爆发的实时语音 + 视频流桌面操控（Streaming Computer Use）开源平替、双脑架构、本地极速引擎、评测基准与工程实战资源。

## 目录

- [什么是 Skydive？](#什么是-skydive)
- [核心开源平替横向对比](#核心开源平替横向对比)
- [开源平替项目精选](#开源平替项目精选)
  - [旗舰与双脑架构 Agent](#旗舰与双脑架构-agent)
  - [跨平台桌面客户端](#跨平台桌面客户端)
  - [100% 本地离线运行时](#100-本地离线运行时)
  - [Rust / Swift / Go 原生极速实现](#rust--swift--go-原生极速实现)
  - [MCP 集成与具身机器人延伸](#mcp-集成与具身机器人延伸)
- [五大核心工程范式](#五大核心工程范式)
- [评测基准](#评测基准)
- [深度解析与实战文章](#深度解析与实战文章)
- [相关 Awesome 系列仓库](#相关-awesome-系列仓库)

---

## 什么是 Skydive？

2026 年 12 月，OpenAI（由前 Apple Shortcuts 创始人 Ari Weinstein 团队主导）发布 **Skydive**，彻底打破了传统 Computer Use 慢吞吞的「截屏 → 思考 → 点击」离散循环，转向 **实时桌面视频流 + 直接语音 Token 驱动**，点击速度飙升至 **300+ 次/分钟**（较传统截屏 Agent 快 17–26 倍）。由于官方版首发仅限 macOS 且绑定 ChatGPT Pro 高阶订阅，开源社区迅速涌现出 20+ 个模型无关、全平台可运行甚至 100% 本地离线的高星平替方案。

---

## 核心开源平替横向对比

| 项目 | 首发热潮星标 | 技术栈 / 协议 | 支持平台 | 模型支持 | 核心亮点 |
| :--- | :---: | :--- | :--- | :--- | :--- |
| **[Freefall](https://github.com/walidboulanouar/freefall)** | ★ 6,800+ | Python + 原生 macOS App (`MIT`) | macOS 14+（Win/Linux 预览） | OpenAI、Claude、Gemini、OpenRouter、Ollama、Codex CLI | 双脑架构（Planner + 736ms Decision 决策模型）、逐行流式执行、后台不抢鼠标模式、1ms 本地零 LLM 快捷指令 |
| **[OpenSky](https://github.com/saadkamal/opensky)** | ★ 880+ | JavaScript (`MIT`) | macOS、Windows、Linux | ChatGPT、Gemini（Live 实时音视频） | Apple 公证 DMG + Windows 签名安装包、自动更新、Hyprland/Wayland 适配文档 |
| **[iCode Dive](https://github.com/icodehq/icode-dive)** | ★ 330+ | Go Sidecar (`Apache-2.0`) | 跨平台 | 任意视觉大模型 | 零遥测隐私保护、可检索任务回放控制台、策略安全引擎、锚定目标按钮的 Confirm Pill 确认胶囊 |
| **[localdive](https://github.com/EschatiaLabs/localdive)** | ★ 180+ | Python / npm (`Apache-2.0`) | macOS、Windows、Linux (X11) | 100% 本地 Ollama（首 Token logprobs 决策） | 零云端 API 费用、语音+视觉+执行全本地闭环、`npx localdive` / `brew` / `scoop` 一键跑、内置 MCP |
| **[DeskDive](https://github.com/lymvista/DeskDive)** | ★ 75+ | Rust 单二进制 16.3 MB (`MIT / Apache-2.0`) | Linux X11、Win、macOS | DeepSeek、Gemini 4 Live、Dexter 0.8B、VLX 2B、Ollama | 告别 Electron 臃肿外壳、5.74ms 1080p 抓屏、10.74ms 急停响应、~40 步/秒本地指针、MCP stdio 服务 |

---

## 开源平替项目精选

### 旗舰与双脑架构 Agent

- **[walidboulanouar/freefall](https://github.com/walidboulanouar/freefall)** — *“Talk, it clicks.”* 目前星标最高的 MIT 开源 Skydive 平替。基于 ScreenCaptureKit 变化门控推帧与增量语音流，用毫秒级 Decision 模型（736ms 并行完成 5 项结构化判定）搭配任意 Planner 大模型；支持 Dry-run 演练、Background 后台无干扰操控、Drive 接管与 Guide 引导四种模式，并支持双击 Esc 硬急停。
- **[wr-web/openskydive](https://github.com/wr-web/openskydive)** — Python (`Apache-2.0`) 实时流式桌面操控 Agent，支持实时屏幕+语音输入与流式动作下发。

### 跨平台桌面客户端

- **[saadkamal/opensky](https://github.com/saadkamal/opensky)** — 完成度极高的跨平台（macOS / Windows / Linux）Skydive 开源平替，提供 Apple 公证 DMG、签名 Windows EXE 与 Linux AppImage，原生对接 Gemini / ChatGPT Live 实时音视频。
- **[Valen-Team/open-skydive](https://github.com/Valen-Team/open-skydive)** — 跨平台 (`Apache-2.0`) 桌面操控与实时屏幕画布批注 Agent，集成本地 ASR、OCR、点击审批护栏与 MCP Server（可直接接入 Claude Code、Codex、Cursor）。
- **[Abhishek764/opensky](https://github.com/Abhishek764/opensky)** — 跨平台 PySide6 (`MIT`) 语音/文字桌面自动化 Agent，支持看屏点击、输入及屏幕高亮引导。
- **[ThinkFlowLab/openSkydive](https://github.com/ThinkFlowLab/openSkydive)** — openSkydive Agent 实时流式读取屏幕，每分钟 147 次正确点击、反应 396 ms，约为 Skydive 级速度的 71%，是截图循环 Agent 的 6 倍。在 macOS、Windows 或 Linux 上说话或打字即可下达任务，可接任意云端或本地模型 (`Apache-2.0`)。发送、删除、付款前先确认，双击 Esc 急停，Claude Code、Codex、Cursor 可通过 MCP 交给它任务。全双工语音即将推出。[官网](https://thinkflowlab.ai/openskydive/)。

### 100% 本地离线运行时

- **[EschatiaLabs/localdive](https://github.com/EschatiaLabs/localdive)** — 零费用、零 API Key 的纯本地音视频桌面操控助手，基于 Ollama（`0.12.11+` 首 Token logprobs 充当快脑决策器）实现全链路本地闭环。
- **[Steelman-Labs/open-skydive](https://github.com/Steelman-Labs/open-skydive)** — macOS 语音操控 Agent (`Apache-2.0`)，结合 Apple Silicon 本地 MLX 语音模型与多模态大模型，支持随时打断。
- **[obangw/OpenSkydive](https://github.com/obangw/OpenSkydive)** — 开源 macOS 语音桌面助手 (`MIT`)，融合 MOSS-Live 1.1 与 NorthCUA-Pro 实现连续桌面操控。

### Rust / Swift / Go 原生极速实现

- **[lymvista/DeskDive](https://github.com/lymvista/DeskDive)** — 仅 16.3 MB 的原生 Rust 单文件 (`MIT / Apache-2.0`)，1080p 抓屏 `<6 ms`、急停响应 `10.7 ms`、桌面循环 `49 ms/步`（搭配 Dexter 0.8B 低于 `25 ms/步`），内置 MCP stdio 服务器。
- **[icodehq/icode-dive](https://github.com/icodehq/icode-dive)** — 本地优先 Go Sidecar 运行时 (`Apache-2.0`)，配有悬浮 Dive Bar、完整历史帧回放 Console 与锚定控件的 Confirm Pill。
- **[zicojiao/opendive](https://github.com/zicojiao/opendive)** — 专为 macOS 打造的原生 Swift (`MIT`) 开源 Skydive 平替。
- **[abuzar0013/spacedive](https://github.com/abuzar0013/spacedive)** — 原生 Swift (`MIT`) macOS 实时语音桌面操控 Agent，基于 Gemini Live API。
- **[UllrAI/OpenSkydive](https://github.com/UllrAI/OpenSkydive)** — 原生 SwiftUI + AppKit (`Apache-2.0`) macOS 端侧语音桌面引导与操控助手。
- **[colonelpanic8/freefall](https://github.com/colonelpanic8/freefall)** — 非官方原生 Rust 客户端 (`MIT`)，面向 Linux（Wayland/X11）与 Android，支持 WebRTC、穿透式墨迹叠层与悬浮条。

### MCP 集成与具身机器人延伸

- **[LambdaHumanoid/Awesome-skydive-robotics](https://github.com/LambdaHumanoid/Awesome-skydive-robotics)** — 探索将 Skydive 实时流式交互范式延伸至具身智能与机器人遥操的实验与基准汇总。

---

## 五大核心工程范式

主流开源 Skydive 实现已收敛出五条清晰的工程底座：

1. **变化门控实时推帧（Change-Gated Screen Streaming）**：直接调用 OS 原生抓屏接口（macOS `ScreenCaptureKit`、Windows `DXGI`、Linux `X11/PipeWire`），仅在画面发生实质变动时下采样并附带时间戳送流，告别全分辨率盲轮询。
2. **双脑分离（Planner + 毫秒级 Decision 快脑）**：把高频、有界判定（*“这句话是在叫我吗？”“当前步做完了吗？”“这次点击有破坏性吗？”*）下沉给毫秒级 **System 1 Decision 模型**或本地 logprobs，把昂贵的视觉大模型严格留给高层规划。
3. **逐行流式执行（Line-by-Line Streaming Execution）**：模型每吐出一行原子指令（`click x y`、`type "..."`、`press return`），收到换行符即刻执行，无需等待整段 JSON 生成完毕。
4. **零 LLM 即时语法直通（Zero-LLM Instant Grammar）**：确定性高频操作（`scroll down`、`next tab`、`zoom in`）绕过大模型，~1 ms 直通系统输入 API。
5. **硬安全闸门与物理抢占（Hard Safety Gates & Physical Preemption）**：发送/删除/支付等不可逆动作强制弹出确认胶囊，支持隐私窗口排除遮罩（`--exclude-app`）、Dry-run 虚拟演练，以及双击 Esc / 触碰实体键鼠毫秒级物理接管。

---

## 评测基准

- **[OSWorld](https://os-world.github.io/)** — 真实跨应用桌面操作系统基准（OSWorld v2.1 已成为衡量流式桌面 Agent 速度与长程成功率的核心标尺）。
- **[ScreenSpot / ScreenSpot-Pro](https://github.com/njucckevin/SeeClick)** — 聚焦高分屏与专业软件的 GUI 元素精准定位基准。

---

## 深度解析与实战文章

- **[Skydive 开源平替盘点：24 小时狂飙 6800 星，全平台能跑](https://www.blueleap.pro/news/skydive-oss)** — 深度拆解 Freefall、OpenSky、iCode Dive、localdive 与 DeskDive 五大代表架构。
- **[OpenAI Skydive 首批体验与原理解析](https://www.blueleap.pro/news/openai-skydive)** — 拆解 OpenAI Skydive 视频流操控范式的底层提速逻辑。
- **[Decision 决策大模型生态位全景综述](https://www.blueleap.pro/news/decision-models-2026)** — 为什么毫秒级 System 1 决策模型正在成为新一代实时桌面 Agent 的标配快脑。

---

## 相关 Awesome 系列仓库

- [Awesome-Decision-Models](https://github.com/sleep2agi/Awesome-Decision-Models/blob/main/README_CN.md) — Decision 决策大模型（System 1 快脑层）、开源路由引擎与结构化表格预测模型。
- [Awesome-Voice-AI](https://github.com/sleep2agi/Awesome-Voice-AI/blob/main/README_CN.md) — 超低延迟端侧 TTS、声音克隆、实时语音 Agent、流式 ASR 与全模态音频模型。
- [Awesome-Computer-Use](https://github.com/sleep2agi/Awesome-Computer-Use/blob/main/README_CN.md) — 桌面与移动端 Computer-Use Agent、GUI 定位模型、OS 沙盒与 OSWorld 榜单。
- [Awesome-Browser-Use](https://github.com/sleep2agi/Awesome-Browser-Use/blob/main/README_CN.md) — Browser-Use 智能体、浏览器 MCP/CLI 驱动、无头反检测基建与网页抽取引擎。

---

## 许可协议

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

在法律允许的最大范围内，**Sleep2AGI** 放弃对本整理清单的一切著作权及相关权利（CC0-1.0 公共领域贡献）。
