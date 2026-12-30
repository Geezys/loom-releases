<div align="center">

<img src="./docs/loom-icon.png" alt="Loom Icon" width="88" height="88" />

# LOOM · 4861XR STUDIO

**本地多 AI 协同、算力与项目归属监控台 · Local Multi-AI Collaboration, Compute & Project Attribution Monitor**

[![Latest Release](https://img.shields.io/github/v/release/Geezys/loom-releases?style=flat-square&color=22D3EE&label=Latest&labelColor=101216)](https://github.com/Geezys/loom-releases/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11-E879F9?style=flat-square&labelColor=101216)](https://github.com/Geezys/loom-releases/releases/latest)
[![Privacy](https://img.shields.io/badge/Privacy-100%25%20Local%20Read--Only-34D399?style=flat-square&labelColor=101216)](#隐私与只读安全说明--privacy--read-only-security)
[![Runtime](https://img.shields.io/badge/Runtime-Portable%20Python%203.12-F59E0B?style=flat-square&labelColor=101216)](#快速安装--quick-install)
[![Standalone](https://img.shields.io/badge/Cospan-Optional%20(Standalone%20Ready)-A3E635?style=flat-square&labelColor=101216)](#需要安装-cospan-吗--do-i-need-cospan)

[中文详细指南](#中文介绍) · [界面分区详解](#界面分区详解) · [需要安装 Cospan 吗？](#需要安装-cospan-吗--do-i-need-cospan) · [FAQ](#常见问题-faq) · [English](#english) · [下载 v2.4.0](https://github.com/Geezys/loom-releases/releases/latest)

<br />

<img src="./docs/loom-hero.jpg" alt="Loom Multi-AI Collaboration Monitor Hero" width="100%" />

</div>

---

## 中文介绍

**Loom** 是 **4861XR STUDIO** 推出的 Windows 本地桌面监控台，专为**多 AI 协同开发与本地算力工作流**设计。

当你同时使用多个 AI 编码助手、本地大模型和 ComfyUI 推进创作或工程任务时，Loom 会以 **100% 纯本地、只读**方式自动感知各工具的运行态、中文处理步骤、Token 费用、显卡算力与文件变更轨迹，以克制的 **Obsidian Bento（黑曜石画册）** 深色界面实时呈现一切。

<div align="center">
  <img src="./docs/loom-showcase.jpg" alt="Loom 4-View Obsidian Bento Showcase" width="100%" />
  <br />
  <sub>四大核心视图：实时大屏（含中文步骤流与算力条） · 项目归属 · 趋势与成本洞察 · 多 AI 协同泳道</sub>
</div>

---

### 需要安装 Cospan 吗？ / Do I Need Cospan?

> **结论：不需要！Loom 100% 独立可用，Cospan 仅为可选增强组件。**
> **TL;DR: No! Loom runs 100% standalone. Cospan is completely optional.**

| 使用场景 | 是否需要 Cospan | 说明 |
| :--- | :---: | :--- |
| 监测 Codex / Claude Code / Antigravity / GitHub Copilot / DSH / Cursor / Windsurf / Gemini CLI | **不需要** | Loom 直接以只读方式扫描各工具本地会话目录，安装即用 |
| 监测本地 Ollama / LM Studio、ComfyUI 出图画廊与 NVIDIA GPU 算力 | **不需要** | Loom 自动探测本地回环端口与 `nvidia-smi`，离线自动隐藏 |
| 统计 Token 预估费用、缓存节省率、每日/每月预算预警、周/月环比与 Obsidian 报告导出 | **不需要** | 全部由 Loom 内置便携引擎在本地完成 |
| 追踪跨 AI 命令行派活台账与多 Agent 上下游接力链路 | **可选安装** | 仅当你本身使用 Cospan 进行跨 AI 调度时，Loom 会自动识别并点亮协同派活台账 |

首次启动 Loom 时，**快速上手引导页**与**设置 → 环境探测**都会自动检测本机已安装的 AI 工具与 Cospan 状态，并给出清晰提示。

---

### 支持监测的 AI 引擎与本地算力生态

#### 7 大核心光谱引擎
| AI 引擎 | 谱系标识色 | 只读采集与展示能力 |
| :--- | :---: | :--- |
| **Codex** | `●` 电光青 `#22D3EE` | 实时中文处理步骤流、模型识别、会话轮次、项目归属、单任务复盘与改动文件 |
| **Antigravity** | `●` 紫洋红 `#E879F9` | 对话活跃态、主副链路角色识别、跨 AI 协同流向统计 |
| **DeepSeek (DSH)** | `●` 翡翠绿 `#34D399` | 本地运行态、会话记录与协同任务统计 |
| **Cospan 协同（可选）** | `●` 琥珀黄 `#F59E0B` | 跨引擎派活台账、上下游交接链路与任务结果追踪（未安装不占位） |
| **Claude Code** | `●` 靛蓝色 `#818CF8` | 项目归属、活跃趋势、文件改动与跨 AI 接力分析 |
| **GitHub Copilot** | `●` 珊瑚玫红 `#FB7185` | 只读采集 `~/.copilot/`（桌面版 + CLI）会话、模型与 Token 用量 |
| **ComfyUI** | `●` 亮酸橙绿 `#A3E635` | 独立算力工作区：实时节点进度条、队列卡片、最近出图画廊与灯箱元数据、快捷中断与目录定位 |

#### 自动兼容的扩展工具与本地硬件（未安装/无硬件自动静默隐藏）
- **扩展编码工具**：自动探测本机 **Cursor**、**Windsurf**、**Gemini CLI** 只读会话，未安装不占位。
- **本地大模型推理**：自动探测 **Ollama（11434）** 与 **LM Studio（1234）**，展示当前常驻模型名与显存占用，离线自动收起。
- **NVIDIA GPU 硬件算力条**：零依赖调用本机 `nvidia-smi` 实时展示显卡型号、温度、GPU 核心负载、显存占用与实时功耗；无 N 卡自动静默隐藏。

---

### 界面分区详解

Loom 采用**左导航栏 + 顶部状态栏 + 四大核心视图 + 统一设置弹窗 + 桌面 Mini HUD** 的极简画册结构：

```mermaid
flowchart TB
  Rail["左侧折叠导航栏<br/>68px 图标态 / 216px 展开态<br/>底部仅留：搜索 · 设置 · 刷新"]
  Rail --> V1["01 实时大屏<br/>中文步骤流 · GPU/本地模型条 · 预算预警 · ComfyUI 独立区"]
  Rail --> V2["02 项目归属<br/>项目占比 · 多引擎归属 · 单任务复盘抽屉"]
  Rail --> V3["03 趋势与成本<br/>周/月环比 · 模型性价比对比 · 14 天波峰 · 26 周热力图"]
  Rail --> V4["04 协同泳道<br/>主线/支线高对比连线 · 模型徽章 · 多 AI 返工闭环"]
  Rail --> Set["统一设置中心<br/>外观与 HUD · 预算阈值 · 环境探测 · 数据导出 · 静默更新"]
  HUD["Windows 桌面 Mini HUD & HoverCard<br/>标准 / 紧凑 / 透明三模式 · 全屏游戏自动隐藏与静音"] -.-> V1
```

#### 1. `01 实时`（首页 Bento 监控大屏）
- **中文实时处理可视化**：将底层的英文工具事件（如 `read_file`、`file_change`、`command_execution`、`web_search`、`mcp:*` 等）自动翻译为直观的中文可视化步骤流（如「正在读取文件」「正在修改代码」「正在执行命令」「正在检索资料」「正在推理规划」），并保留原文悬停提示，一眼看懂所有 AI 当前在做什么。
- **GPU 与本地模型算力条**：实时呈现 RTX 显卡温度、核心负载、显存与功耗，以及 Ollama / LM Studio 当前驻留模型；无对应硬件或离线时自动隐藏。
- **每日 / 每月预算预警条**：开启预算上限后，在首页成本区直接展示进度条；达到 **80%** 高亮琥珀警告，达到 **100%** 标红并触发 Windows 托盘气泡提醒。

#### 2. `ComfyUI 独立工作区`（与编程 AI 严格分区）
- 独立排布于专属算力卡片中，按钮与编程 AI 及左侧导航栏完全隔离，互不干扰。
- **实时生成与队列卡片**：在线展示当前采样节点中文状态、生成进度条与排队任务列表，支持回环安全的快捷中断。
- **最近出图画廊与灯箱**：自动扫描本地 ComfyUI `output` 目录中的图片与视频缩略图；点击即可在暗墨画册灯箱中查看大图与 PNG 工作流元数据，并支持「一键打开输出目录」或「在资源管理器中定位该文件」。

#### 3. `02 项目`（项目归属与单任务复盘）
- 自动按仓库目录聚合各 AI 引擎的投入时长、会话数与估算成本，清晰呈现谁是当前主力引擎。
- 点击任意任务可打开 **实时步骤与复盘抽屉**：每 3 秒自动刷新中文步骤流，同时汇总**阶段/类别耗时分布**、**工具调用频次 Top N** 与**关键变更文件列表**。

#### 4. `03 趋势`（效率洞察与成本对比）
- **周期环比对比卡**：支持切换「本周 vs 上周」与「本月 vs 上月」，量化 Token、预估费用、会话数与活跃时长的涨跌百分比。
- **模型性价比与缓存效率对比卡**：横向对比各模型的 Token 消耗、预估美元费用、缓存命中率、缓存节省金额与单次会话平均成本。
- **14 天遥测曲线 & 26 周协作热力图**：直观回溯高频开发波峰与长期节奏。

#### 5. `04 泳道`（多 AI 协同拓扑与返工闭环）
- 高对比度区分主线/支线连线与引擎模型徽章，展示多 AI 协同流向。
- **审查与返工闭环追踪**：自动识别被多个 AI 接力修改或高频返工的文件，量化一次通过率。

#### 6. `Windows 桌面 Mini HUD` 与系统托盘
- **三种外观模式**：支持在托盘菜单或设置页随时切换 `标准` / `紧凑` / `透明` 模式，并附带平滑进出场过渡动效。
- **轻量算力指示**：GPU 高负载或 ComfyUI 生图时自动在浮窗呈现轻量态指示。
- **游戏 / 全屏自动免打扰（默认开启）**：检测到全屏游戏、无边框全屏或全屏视频时自动隐藏 Mini HUD / 悬浮窗并静音气泡通知，退出后自动恢复。

#### 7. `首次启动引导` 与 `统一设置中心`
- **首次启动轻量引导**：新用户首次打开自动展示本机环境探测结果（含 Cospan 可选说明）与一屏快速上手卡；老用户静默跳过，随时可在设置页重新唤起。
- **统一设置中心**：收敛外观与 HUD 模式、预算阈值、开机自启、环境探测、自定义模型单价、已完成归档、AI 台账分析、Obsidian `7天 / 30天` Markdown 报告导出，以及**带完整中文更新日志预览、进度提示与失败回退的一键静默升级**。

---

### v2.4.0 新增亮点一览

| 模块 | v2.4.0 新能力 |
| :--- | :--- |
| **实时可视化** | 中文实时处理步骤流 + 单任务复盘抽屉（阶段耗时 / 工具频次 / 变更文件） |
| **成本与预算** | 每日/每月美元预算阈值与 80%/100% 预警、模型性价比对比卡、周/月环比涨跌卡 |
| **本地算力** | NVIDIA GPU 温度/负载/显存/功耗条、ComfyUI 节点进度条 + 队列卡片 + 最近出图画廊灯箱 |
| **生态扩展** | 自动兼容 Cursor / Windsurf / Gemini CLI，增强 Ollama / LM Studio 驻留显存显示 |
| **桌面体验** | Mini HUD 三模式（标准/紧凑/透明）+ GPU 轻量指示 + 预算超额气泡提醒（游戏静音） |
| **上手与更新** | 首次启动环境探测引导（明确 Cospan 可选）、更新日志预览 + 进度条 + 异常回退 |

---

### 本地只读架构

```mermaid
flowchart LR
  subgraph Local["本机只读数据源（不修改、不上传）"]
    A["Codex / Claude / Antigravity"]
    B["Copilot / DSH / Cursor / Windsurf / Gemini CLI"]
    C["Cospan 协同（可选）"]
    D["ComfyUI / Ollama / LM Studio / nvidia-smi"]
  end

  A & B & C & D -->|只读元数据解析 + 中文语义映射| L["Loom 本地引擎<br/>Portable Python 3.12 · 零第三方依赖"]
  L --> UI["Obsidian Bento 控制台<br/>实时 · 项目 · 趋势 · 泳道 · 设置"]
  L --> HUD["Windows 桌面 Mini HUD & 托盘通知"]
```

---

### 快速安装

1. 前往 [**Releases 页面**](https://github.com/Geezys/loom-releases/releases/latest) 下载最新的 **`Loom-Setup-v2.4.0.exe`**。
2. 双击运行图形安装向导（内置便携 Python 3.12 运行时，**无需手动安装 Python、Node 或 Cospan**）。
3. 安装完成后，从桌面 `LOOM` 快捷方式启动即可使用；已有旧版用户也可直接在 Loom 内打开 **设置 → 版本与更新** 一键静默覆盖升级（自动保留原有配置）。

---

### 常见问题 FAQ

- **Q：一定要安装 Python、Node.js 或 Cospan 吗？**
  - **不需要**。安装包内置完整便携版 Python 3.12 运行时，解压即用；Cospan 仅在需要多 AI 跨工具派发台账时可选安装。
- **Q：没有 NVIDIA 显卡或没装 ComfyUI 会报错吗？**
  - **不会**。GPU 算力条、ComfyUI 独立区、Ollama / LM Studio 以及未安装的扩展 AI 工具都会自动静默隐藏，不占用界面空间。
- **Q：打游戏或全屏看视频时悬浮窗会挡画面吗？**
  - **不会**。默认开启「全屏/游戏自动隐藏」，支持独占全屏与无边框全屏自动隐藏浮窗并静音气泡通知，退出游戏后自动恢复。
- **Q：Loom 会上传我的代码、对话内容或 API Key 吗？**
  - **绝不会**。Loom 100% 在 `127.0.0.1` 本机运行，仅做只读元数据统计，唯一对外联网动作是你在设置页主动点击「检查更新」时访问 GitHub Releases API。

---

## English

**Loom** is a local Windows desktop monitor by **4861XR STUDIO**, crafted for developers and creators running **multi-AI coding & local compute workflows**.

Loom observes your local AI sessions, compute telemetry, and project attribution in **100% local read-only mode**, presenting everything in an editorial **Obsidian Bento** interface — with live Chinese step visualization, budget alerts, GPU & ComfyUI gallery telemetry, and a gaming-aware Windows Mini HUD.

### Key Highlights (v2.4.0)

- **Standalone First (Cospan Optional)**: Works out of the box with zero external dependencies. Supports **Codex**, **Antigravity**, **DeepSeek (DSH)**, **Claude Code**, **GitHub Copilot**, **ComfyUI**, plus auto-detected **Cursor**, **Windsurf**, **Gemini CLI**, **Ollama**, **LM Studio**, and **NVIDIA GPU (`nvidia-smi`)**. Cospan is only optional for cross-AI dispatch tracking.
- **Live Step Visualization & Task Review**: Human-readable live step stream plus per-task review drawer showing stage breakdown, top tool frequencies, and touched files.
- **Cost, Budget Alerts & Efficiency Analytics**: Custom daily/monthly USD budget thresholds (80% warning / 100% exceeded alerts), model cost-efficiency & cache-savings comparison, and weekly/monthly period-over-period trends.
- **Isolated ComfyUI Workspace & GPU Telemetry**: Live node progress bar, queue cards, local output gallery lightbox with PNG metadata & one-click Explorer reveal, paired with a live NVIDIA GPU bar (auto-hidden when unavailable).
- **Refined Desktop Mini HUD & Onboarding**: Switch between `Standard`, `Compact`, and `Translucent` HUD modes with smooth transitions, gaming/fullscreen auto-hide & mute, first-run environment onboarding, and in-app silent updates with release notes preview & graceful fallback.

### Quick Install

1. Download **`Loom-Setup-v2.4.0.exe`** from the [**Latest Release**](https://github.com/Geezys/loom-releases/releases/latest).
2. Run the Windows installer — bundles a self-contained portable Python 3.12 runtime (no Python or Cospan required).
3. Launch **Loom** from your desktop shortcut, or upgrade in place from **Settings → Updates**.

---

## 隐私与只读安全说明 · Privacy & Read-Only Security

- **100% 本地运行 / 100% Local**: 所有采集、费用估算、预算判断与报表导出均在你的本机 `127.0.0.1` 完成。
- **严格只读采集 / Strict Read-Only Telemetry**: 仅读取本地会话与日志元数据，不修改任何 AI 工具状态，不上传源码、提示词或凭证；本地目录打开与 ComfyUI 中断接口严格校验回环请求与路径边界。
- **反馈与建议 / Feedback**: 欢迎通过本仓库 [**Issues**](https://github.com/Geezys/loom-releases/issues/new/choose) 提交 Bug 反馈或新功能建议。

<div align="center">
  <br />
  <sub>Crafted by <b>4861XR STUDIO</b> · Loom Windows Desktop Monitor</sub>
</div>
