<div align="center">

<img src="./docs/loom-icon.png" alt="Loom Icon" width="88" height="88" />

# LOOM · 4861XR STUDIO

**本地多 AI 协同与项目占比监控台 · Local Multi-AI Collaboration & Project Attribution Monitor**

[![Latest Release](https://img.shields.io/github/v/release/Geezys/loom-releases?style=flat-square&color=22D3EE&label=Latest&labelColor=101216)](https://github.com/Geezys/loom-releases/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11-E879F9?style=flat-square&labelColor=101216)](https://github.com/Geezys/loom-releases/releases/latest)
[![Privacy](https://img.shields.io/badge/Privacy-100%25%20Local%20Read--Only-34D399?style=flat-square&labelColor=101216)](#隐私与安全--privacy--security)
[![Runtime](https://img.shields.io/badge/Runtime-Portable%20Python%203.12-F59E0B?style=flat-square&labelColor=101216)](#快速安装--quick-install)

[中文介绍](#中文介绍) · [English](#english) · [下载最新版 Download v2.3.0](https://github.com/Geezys/loom-releases/releases/latest)

<br />

<img src="./docs/loom-hero.jpg" alt="Loom Multi-AI Collaboration Monitor Hero" width="100%" />

</div>

---

## 中文介绍

**Loom** 是 **4861XR STUDIO** 推出的 Windows 本地桌面监控台，专为**多 AI 协同开发工作流**设计。

当你同时使用多个 AI 编码助手协作推进项目时，Loom 会以**纯本地、只读**方式自动感知各引擎的会话、模型与文件变更轨迹，以克制的 **Obsidian Bento（黑曜石画册）** 深色界面实时呈现：谁在运行、谁是主力、各项目工作占比、跨 AI 接力流向，以及多 AI 反复返工的文件闭环。

<div align="center">
  <img src="./docs/loom-showcase.jpg" alt="Loom 4-View Obsidian Bento Showcase" width="100%" />
  <br />
  <sub>四大核心视图：实时遥测 · 项目占比 · 活跃热力图 · 多 AI 协同泳道</sub>
</div>

### 支持监控的 7 大 AI 引擎（含本地推理）

| AI 引擎 | 谱系标识色 | 采集能力 |
| :--- | :---: | :--- |
| **Codex** | `●` 电光青 `#22D3EE` | 会话轮次、模型识别、实时活跃状态、项目归属与改动文件 |
| **Antigravity** | `●` 紫洋红 `#E879F9` | 对话状态、跨 AI 调度发起方识别、协同流向统计 |
| **DeepSeek (DSH)** | `●` 翡翠绿 `#34D399` | 本地运行状态、会话记录与协同任务统计 |
| **Cospan 协同** | `●` 琥珀黄 `#F59E0B` | 跨引擎派活台账、上下游交接链路与任务结果追踪 |
| **Claude Code** | `●` 靛蓝色 `#818CF8` | 会话归属、活跃趋势与跨 AI 接力分析 |
| **GitHub Copilot** | `●` 珊瑚玫红 `#FB7185` | 只读采集 `~/.copilot/`（桌面版 + CLI）会话、模型与 Token 用量 |
| **ComfyUI** | `●` 亮酸橙绿 `#A3E635` | 实时出图/视频队列、GPU 与 VRAM 显存遥测、离线本地产出回退与快捷中断 |

> 同时支持自动探测本机 **Ollama（11434）** 与 **LM Studio（1234）** 本地推理在线状态及驻留模型。

### 核心特性

- **Obsidian Bento 深色画册体系**：统一全站 4 大视图（实时 / 项目 / 趋势 / 泳道）与 9 个弹窗抽屉，同时兼容浅色主题。
- **可折叠悬浮侧栏 + 统一设置中心**：左侧支持 68px 图标态 / 216px 展开态自由切换并实时展示在线引擎；主题、同步、限额冷却、项目规则、AI 台账分析、已完成归档与版本更新全部收拢于设置中心。
- **ComfyUI 独立算力卡 + GPU/VRAM 遥测**：在线展示显卡型号、显存占比、当前运行模型与队列，操作按钮独立分区，离线自动收起并回退本地历史产出。
- **Token 估算成本与缓存节省统计**：内置主流模型参考单价（支持自定义覆盖），实时量化各 AI、各项目与各模型的估算成本与缓存命中节省率。
- **单任务实时步骤追踪 + 周/月报 Markdown 导出**：点击任意活跃任务可每 3 秒追踪实时步骤；在「设置 → 数据与工具」一键导出 7 天 / 30 天 Obsidian 兼容复盘报告。
- **真实多 AI 文件返工闭环**：在泳道视图中自动标出被多个 AI 接力修改或高频返工的文件，量化一次通过率。
- **系统托盘 + 游戏全屏免打扰 + 桌面提醒 + 一键静默更新**：支持任务完成/报错 Windows 通知、全屏/无边框游戏自动隐藏浮窗并静音提醒、开机自启开关与应用内一键静默覆盖升级。

### 本地只读架构

```mermaid
flowchart LR
  subgraph Local["本机 AI 工具日志（只读扫描）"]
    A["Codex"]
    B["Antigravity"]
    C["DeepSeek / DSH"]
    D["GitHub Copilot"]
    E["Claude Code"]
    F["Cospan 协同"]
    G["ComfyUI / 本地推理"]
  end

  A & B & C & D & E & F & G -->|只读元数据解析| L["Loom 本地引擎<br/>Portable Python 3.12"]
  L --> UI["Obsidian Bento 控制台<br/>实时 · 项目 · 趋势 · 泳道"]
  L --> HUD["Windows 桌面 Mini HUD"]
```

### 快速安装

1. 前往 [**Releases 页面**](https://github.com/Geezys/loom-releases/releases/latest) 下载最新的 **`Loom-Setup-v2.3.0.exe`**。
2. 双击运行图形安装向导（内置便携 Python 3.12 运行时，**无需手动安装 Python 或任何依赖**）。
3. 安装完成后，从桌面 `LOOM` 快捷方式启动即可使用。

---

## English

**Loom** is a local Windows desktop monitor by **4861XR STUDIO**, crafted for developers running **multi-AI coding workflows**.

When multiple AI coding agents work alongside each other across your repositories, Loom automatically observes their local session metadata in **read-only mode** and renders an editorial **Obsidian Bento** dashboard — showing live agent status, project attribution, cross-AI handoff flows, 14-day telemetry trends, and multi-AI file rework loops at a glance.

### Supported AI Engines (7-Color Spectral System + Local LLMs)

| AI Engine | Accent Color | Observed Telemetry |
| :--- | :---: | :--- |
| **Codex** | `●` Cyan `#22D3EE` | Sessions, turns, model detection, live status, project share & touched files |
| **Antigravity** | `●` Magenta `#E879F9` | Session state, orchestration initiator attribution & collaboration flows |
| **DeepSeek (DSH)** | `●` Emerald `#34D399` | Active sessions, runtime status & multi-AI workflow participation |
| **Cospan** | `●` Amber `#F59E0B` | Cross-AI dispatch ledger, handoff edges & job completion tracking |
| **Claude Code** | `●` Indigo `#818CF8` | Project attribution, activity heatmap & handoff continuity |
| **GitHub Copilot** | `●` Coral Rose `#FB7185` | Read-only `~/.copilot/` (Desktop & CLI) sessions, models & token usage |
| **ComfyUI** | `●` Lime `#A3E635` | Live generation queue, GPU/VRAM telemetry, offline output fallback & interrupt |

> Also auto-detects local **Ollama (11434)** and **LM Studio (1234)** online status and loaded models.

### Key Highlights

- **Obsidian Bento Dark UI**: Cohesive `#050608` / `#101216` dark-glass design across all 4 views (*Live*, *Projects*, *Trends*, *Swimlane*) and 9 modals/drawers, with full light-mode support.
- **Collapsible Floating Rail & Unified Settings**: Switch smoothly between a 68px icon rail and a 216px expanded rail with live engine indicators; Theme, Sync, Quota & Cooldown, Project Rules, AI Ledger Analysis, Completed Archive, and Updates live cleanly in one Settings modal.
- **Dedicated ComfyUI Compute Card & GPU/VRAM Telemetry**: Live GPU model, VRAM usage bar, active models/queue with isolated controls; auto-hides when offline and falls back to local output history.
- **Estimated Token Cost & Cache Savings**: Built-in reference model pricing (customizable in Settings) tracking estimated USD spend and cache-hit savings across engines, projects, and models.
- **Live Step Tracing & Weekly/Monthly Markdown Reports**: Click any active task for 3-second live step updates; export 7d/30d Obsidian-ready Markdown reviews from **Settings → Data & Tools**.
- **Multi-AI File Rework Tracking**: Identifies files edited across multiple AIs and calculates first-pass completion rates directly inside the Swimlane view.
- **System Tray, Gaming Auto-Hide, Notifications & Silent Updates**: Windows completion/error notifications (auto-muted in fullscreen/borderless games), Mini HUD auto-hide, user-level autostart (`HKCU`), and one-click `/silent` upgrades.

### Quick Install

1. Download **`Loom-Setup-v2.3.0.exe`** from the [**Latest Release**](https://github.com/Geezys/loom-releases/releases/latest).
2. Run the Windows installer — it bundles a self-contained portable Python 3.12 runtime with zero external setup required.
3. Launch **Loom** from your desktop shortcut.

---

## 隐私与安全 · Privacy & Security

- **100% 本地运行 / 100% Local**: 所有统计、热力图与协同分析均在你的本机完成。
- **只读采集 / Read-Only Telemetry**: 仅以只读方式读取本地会话与日志元数据，不修改任何 AI 工具数据，不上传源码、提示词或凭证。
- **关于本仓库 / About This Repo**: 本仓库（`Geezys/loom-releases`）为 Loom 官方公开安装包分发仓库。

<div align="center">
  <br />
  <sub>Crafted by <b>4861XR STUDIO</b> · Loom Windows Desktop Monitor</sub>
</div>
