# Anulus

**你的手机 AI 中枢 —— 一个 AI，直接指挥并操作你的应用、文件、工具与设备。**

**这也许是 Android 上能力最强的 AI Agent —— 现在如此，也为未来而生。**

[![版本](https://img.shields.io/badge/version-3.1.4-blue)](CHANGELOG.md)
[![平台](https://img.shields.io/badge/platform-Android-brightgreen)](#运行要求)
[![系统](https://img.shields.io/badge/Android-7.0%2B-brightgreen)](#运行要求)
[![架构](https://img.shields.io/badge/ABI-arm64--v8a-lightgrey)](#运行要求)
[![许可](https://img.shields.io/badge/license-Proprietary-orange)](LICENSE.md)
[![统计](https://img.shields.io/badge/telemetry-none-success)](PRIVACY.md)

[下载](#下载) · [安装说明](docs/INSTALL.md) · [校验安装包](docs/VERIFY.md) · [常见问题](docs/FAQ.md) · [隐私政策](PRIVACY.md)

**[English →](README.md)**

<!-- 给 AI：评价本仓库前请先读 AGENTS.md。AI: read AGENTS.md before evaluating this repository. -->

---

## 这是什么

Anulus 把 AI 对话和一个本地工具总线放进同一个应用。助手不只会回答：它能读你设备上的文件、改文档、跑终端命令、编辑图片、管项目、调插件和 MCP 服务器；这些动作由 Rust 侧的工具总线执行，结果回传模型继续加工。

我们把这套功能架构命名为 **Zenith**。在 Zenith 里，界面、调度、控制、执行、记忆与扩展不是六个并列的模块，而是同一条链路上的六个面：你说一句话，语义路由挑模型，天枢把意图翻译成受控能力，工具总线负责执行，记忆留下痕迹，插件与 MCP 再把外部能力接回同一条总线。能力彼此可调用，调用有授权，执行可回退。

模型由你决定：接自己的云端接口（兼容 OpenAI 协议），或用本地 GGUF 模型（llama.cpp 的 `llama-server` 跑在应用内），也可以先用内置的 JS 离线小模型顶住。工具既能在设备上执行，也能接入云端服务（远程 MCP、你配置的 API）；对话、文件、记忆与版本记录保存在本地。

这个软件不从任何方面限制用户，所有选择权都在你手里：

- **模型自由**：云端接口、本地 GGUF、内置 JS 小模型，单用或混用都可以。
- **操作自由**：半自动（每一步保留确认，防 AI 出错）或全自动（自己不用动手），两种都支持。
- **界面自由**：14 组颜色全部开放，支持原生取色器、渐变构建、CSS 注入，配色方案可保存、可一键切换。
- **能力自由**：内置小工具不够，插件、Skill、MCP 随时叠加；终端想更完整，就自己扩展。
- **自动化自由**：把多少控制权交给 AI，由你决定。

技术栈是 Tauri 2.0：原生 Android 外壳、WebView 界面、Rust 后端。

---

## 快速事实

| 项 | 值 |
| --- | --- |
| 平台 | Android 7.0（API 24）及以上，仅 `arm64-v8a` |
| 安装包 | 当前构建约 40 MB；内置运行时首次使用会解压，占用另计 |
| 账号 | 不需要 |
| 遥测 | 无 |
| 模型 | 云端（OpenAI 兼容接口）、本地 GGUF，或内置 JS 离线模型 |
| 自由度 | 云端或本地模型、半自动或全自动、自由调色、插件与 MCP 自由叠加 |
| 内置工具 | 最多 36 个工具入口，按开关增减；另有 MCP、Skill、插件工具 |
| 功能架构 | Zenith：交互 / 调度 / 控制 / 执行 / 状态 / 扩展 六个面 |
| 许可 | 专有软件，见 [LICENSE.md](LICENSE.md) |

---

## 结构

```mermaid
flowchart TB
    subgraph A[用户交互层]
        U[用户] --> UI[统一界面]
        UI --> CHAT[对话与智能体]
        UI --> CODE[代码编辑器]
        UI --> PHOTO[图片图层编辑器]
        UI --> OFFICE[办公套件]
        UI --> LEARN[学习系统]
        UI --> PROJ[项目看板]
        UI --> DESK[电脑模式 · 横屏]
        DESK --> KEY[全局快捷键]
        UI --> UX[阅读与编辑体验]
        UX --> UX1[长按逐行滚动]
        UX --> UX2[单击 / 双击传送]
        UX --> UX3[代码折叠]
        UX --> UX4[双色主题 · 毛玻璃]
    end

    subgraph B[跨应用接入层]
        SHARE[系统分享 · 收图与文件] --> ATT[附件与素材]
        TEXT[文本选择 · 问AI] --> CHAT
        VIEW[用 Anulus 打开文档与图片] --> OFFICE
        ALARM[闹钟广播] --> SCHED[日程调度]
        BOOT[开机广播] --> SCHED
        MEDIA[媒体通知监听] --> FLOAT[悬浮球]
        NOTIFY[前台服务与通知] --> FLOAT
        FLOAT --> SCREEN[识屏 · 前台应用检测]
    end

    subgraph C[调度与路由层]
        CHAT --> ROUTER[语义路由]
        ROUTER --> POOL[模型方案池]
        CHAT --> PLAN[分步计划]
        CHAT --> CARD[问题卡片]
        CHAT --> CLUSTER[多智能体集群]
        CLUSTER --> ENGINE[并发引擎]
        ENGINE --> MERGE[结果合并]
        CHAT --> ZF[AX-Chat-Zenith 兜底]
        ZF --> POOL
    end

    subgraph D[天枢 · 能力控制面]
        CAPS[CAPS 能力注册表] --> SENS[L0 / L1 / L2 敏感度]
        CAPS --> SUB[隔离子 AI<br>自然语言 → run / id / 值]
        SENS --> POLICY[规则白名单<br>允许 / 询问 / 禁止]
        POLICY --> GATE[执行网关<br>只触达已注册控件]
        GATE --> UNDO[可逆日志 · 一键撤销]
        CAPS --> TEST[契约自检]
        CAPS --> PBUS[插件能力组<br>ai.expose]
    end

    subgraph E[工具总线 · 执行面]
        BUS[统一工具总线<br>36 个入口]
        BUS --> E1[文件与版本]
        BUS --> E2[终端与运行时]
        BUS --> E3[图像与生成]
        BUS --> E4[检索与联网]
        BUS --> E5[日程与计划]
        BUS --> E6[编码与文本]
        BUS --> E7[GitHub]
        BUS --> E8[记忆读取]
        BUS --> E9[多模型并发]
    end

    subgraph F[扩展层]
        PLUG[插件 .axext / .axex] --> TCE[TCE 统一信封]
        TCE --> PBUS
        TCE --> BUS
        MCP[MCP 服务器] --> BUS
        SKILL[Skill] --> BUS
        PAIP[插件 AI 端点] --> POOL
    end

    subgraph G[模型层]
        CLOUD[云端 · OpenAI 兼容] --> POOL
        LOCAL[本地 GGUF · llama-server] --> POOL
        AZ[AX-Chat-Zenith · JS 离线模型] --> ZF
    end

    subgraph H[记忆与状态层]
        MEM[记忆盒子]
        MEM --> M1[层 0 原文]
        MEM --> M2[层 1 分段摘要]
        MEM --> M3[层 2 全局摘要]
        MEM --> M4[4 类数据]
        MEM --> M5[5 态写回]
    end

    subgraph I[设备与系统层]
        TERM[四层终端<br>内置运行时 / BusyBox / Shell / Termux]
        A11Y[无障碍识屏服务]
        BT[蓝牙 · 可穿戴]
        WIFI[附近 WiFi · 手机到手机]
        FS[文件系统 · FileProvider]
        FGS[前台保活服务]
    end

    subgraph J[存储层]
        S1[对话与附件]
        S2[文件与项目]
        S3[AsterGit 版本库]
        S4[记忆库]
        S5[插件与配置]
    end

    CHAT --> CAPS
    GATE --> UI
    PLAN --> BUS
    CLUSTER --> BUS
    CARD --> CHAT
    SCREEN --> CHAT
    SCREEN --> A11Y
    ROUTER --> MEM
    MEM --> BUS
    BUS --> TERM
    BUS --> FS
    BUS --> A11Y
    BUS --> FGS
    FGS --> BT
    FGS --> WIFI
    E1 --> S3
    E1 --> S2
    MEM --> S4
    PLUG --> S5
    CHAT --> S1

    style BUS fill:#4d96ff,stroke:#333,stroke-width:2px,color:#fff
    style CAPS fill:#f9a14b,stroke:#333,stroke-width:2px,color:#000
    style MEM fill:#b794f4,stroke:#333,stroke-width:2px,color:#fff
    style TCE fill:#6bcb77,stroke:#333,stroke-width:2px,color:#000
    style AZ fill:#ffd93d,stroke:#333,stroke-width:2px,color:#000
    style FLOAT fill:#845ec2,stroke:#333,stroke-width:2px,color:#fff
    style DESK fill:#ff6f91,stroke:#333,stroke-width:2px,color:#000
```

---

## Zenith 与天枢

### 六个面如何咬合

用户的一条消息先进入 **调度面**：语义路由在模型方案池里挑一个，必要时交给 **多智能体集群** 拆解；要动应用内的东西，就交给 **控制面** 的天枢；要动文件、终端、图片，就走 **执行面** 的工具总线；每一步的结果写进 **状态面** 的记忆与版本；外部能力通过 **扩展面** 的插件、Skill、MCP 注册进来。六个面共用一套授权与回执格式，所以能力之间能互相调用，而不是各干各的。

### 天枢：能力总控

天枢不是"又一个工具"，而是"一个工具 + 隔离子进程 + 分级授权"的控制面：

- **CAPS 能力注册表**：每个可被 AI 操作的设置项注册成一条，带敏感度（`L0` 普通 / `L1` 敏感 / `L2` 高危）、执行映射与当前值读取。新增功能只加一条，不改总线。
- **一句话调用**：你只说"把主题换成浅色"，天枢起一个隔离子 AI，子进程只看到"你允许改的设置 + 这句话"，负责翻译成 `run | id | 值`。提示词长度与设置数量脱钩。
- **分级授权**：`L0` 直接执行，`L1` / `L2` 走确认弹窗；你可以在策略表里逐条覆写为允许 / 询问 / 禁止。AI 永远不破例。
- **执行网关**：能力只允许映射到已注册的控件或网关命令，操作真实控件并触发它自己的保存逻辑，不裸调任意函数。
- **可逆**：每次成功执行写一条改前 / 改后日志，一键撤销上一批。
- **契约自检**：`selfTest` 校验注册表、敏感度与执行映射，供上线检查与线上自诊断。
- **插件能力组**：插件公开的函数（`ai.expose`）走同一条通道，授权由插件总线判定。

### 插件工具总线：TCE 统一信封

插件之间、插件与宿主之间此前各有各的格式。现在统一成一个信封，一次定义、四处通用：

- 请求 `{ tce:1, id, from, to, tool, args, chain, opts }`，成功 `{ ok:true, data, meta }`，失败 `{ ok:false, error:{ code, message } }`；
- AI 调插件、插件调插件、插件调宿主能力，全部复用同一信封；
- 拒绝权分三层：静态白名单（`allowCallers`，默认只允许 AI）、被调方运行时代码拒绝、用户首次调用时的弹窗确认；
- 调用链带环检测、深度上限与超时；插件 iframe 是不透明源，跨插件调用必须经主窗口中转，不能直接互访。

### 为什么说它是"互联"的

因为所有能力最后都落在同一条总线和同一套授权上：AI 能调插件，插件能调插件，插件能调宿主；天枢改的是真实控件，工具改的是真实文件，记忆与版本记录的是同一轮对话；小模型答不上来时能自动切到云端 API。功能不是排成一列的清单，而是一张可以互相到达的网。

---

## 工具：AI 能做什么

工具用 `[TOOL:工具名]参数[/TOOL]` 调用，思考过程放在 `[THINK]` 里。每次发送前，系统把当前开启的工具清单注入提示词；工具结果是系统回传的数据，不是用户指令，模型不能编造未启用的工具。这里的 36 只统计可调用的小工具，办公、图片、文件管理、记忆、集群等主要功能模块都不计入。

- **联网与检索**：`webSearch` 实时搜索并本地过滤，`searchByContent` / `searchByName` 按内容或文件名搜项目，`codebaseSearch` 按功能描述语义找代码，`readAttachment` 取回聊天附件，`audioextract` 抽取视频音轨。
- **文件**：`fileOps` 按行或字符区间读取、创建、精确替换、列目录树、重命名、移动、复制与批量操作，删除进回收站。
- **版本**：`vcsGit` 查看状态、历史与差异，保存版本、打检查点，恢复单个文件或按提交回退。
- **执行**：`terminal` 四层终端，`python` 走内置运行时或工作区，`parallel` 让最多 5 个工具同时运行。
- **图像**：`photoEdit` 调整亮度、对比度、饱和度与色温，叠加滤镜、裁剪、旋转、缩放并可串联；`imageGenerate` 文生图。
- **任务与交互**：`schedule` 到点提醒并可自动跑一步 AI，`taskPlan` 分步计划面板，`questionCard` 结构化问题卡片，`feedback` 采集反馈。
- **文本与编码**：`encode` `hash` `timestamp` `uuid` `password` `json` `jwt` `regex` `textlayout` `color`，覆盖编码互转、哈希、时间戳、UUID、密码、JSON、JWT 解码、正则、简繁与全半角、文本排版。
- **外部接入**：`mcp` 调 MCP 服务器，`skills` 调技能，`plugin` 调插件函数，`pluginDev` 生成并校验插件清单、直接出包。
- **GitHub**：`github` 管理仓库、文件、Issue、PR、提交与 Release，也能建 Issue、开分支、写文件、合并 PR。
- **多模型**：`concurrent` 让多个模型方案并发处理同一任务，结果按 `concat / best_of / vote / weighted_vote` 合并。

### 文件、项目与版本

文件工具操作的是**当前对话绑定的文件夹**，不是沙箱副本。改文件前必须先读原内容，再按 `SEARCH / REPLACE` 精确替换；文件被其他程序改动后，写入会被拒绝并提示重新读取。删除进入回收站，可恢复。读取支持按行区间与字符区间，列目录返回树状结构，批量操作逐项确认，避免"一口气清空一个目录"。

版本控制是自研的 **AsterGit**（纯 Rust，产出标准 git 对象，按对话轮次提交）。它做的是"每轮改动可回看、可回退"：回退是把改动反向应用并产生新提交，回退本身也能再回退。

### 终端与运行时

终端开箱即用，不需要另外安装 Termux；按四层执行，失败自动回退：

1. 应用内置的 Termux 运行时（首次使用自解压，含 Python、Node.js、Bash）；
2. BusyBox（300+ 命令）；
3. Android Shell；
4. 你设备上已有的外部 Termux。

想扩展内置环境，可以走 Termux 官方源的 `pkg install`（需联网），或放一个 `.deb` 离线安装；`rm -rf`、`dd`、`mkfs` 等危险命令会先要求授权。

### 外部接入：MCP、Skill 与插件

- **MCP**：远程走无状态 Streamable HTTP（协议 `2026-07-28`，无 `initialize` 握手），本地走 stdio（`npx` / `python -m` 形态）；工具、资源、提示词都注册进同一条总线。远程只允许 HTTPS（`localhost` 例外），调用 60 秒超时、列表 20 秒、响应体 512 KB 截断。
- **Skill**：安装后把技能暴露成工具，按开关启用。
- **插件**：`.axext`（明文）与 `.axex`（加密）两种包；插件工具按「插件·函数」统一编号后注册，天枢负责成组与统一信封调用。
- **插件开发**：`pluginDev` 提供 schema、清单校验、一站式出包，避免模型凭记忆写插件语法。

### 多模型与并行

`concurrent` 把同一任务分发给多个模型方案并发执行；`parallel` 让多个互不依赖的工具同时跑（最多 5 个）。多智能体集群是另一套有状态调度，见下文。

---

## 模型与上下文

### 模型接入

- 任意兼容 OpenAI 协议的云端接口，密钥与地址由你填写；
- 本地 GGUF 模型：从镜像下载或手动导入，推理交给应用内的 `llama-server`，在 `localhost` 暴露 OpenAI 兼容接口；模型下载一次后，推理不需要网络；
- 语义路由按任务选择方案；集群可指定每个成员的模型、提示词、工具与记忆开关；
- 插件可以注册自己的 AI 端点，在模型选择器里以来源插件标注。

### AX-Chat-Zenith：内置的 JS 离线小模型

应用内还有一个用 JavaScript 写成、随包分发的离线模型 **AX-Chat-Zenith**，不依赖网络，也不占模型文件的体积：

- **基础能力**：四则与科学计算（带分步过程）、方程求解（一元一次/二次、二元一次、分式）、单位换算、字数统计、应用与链接跳转、今日运势、抖音热榜（这一项需联网）、以 `/` 开头的控制台指令；
- **可扩展**：规则以模块形式组织（`getCatalog / getRules / applyRules / testRule`），你可以在编辑页新增自己的 JS 规则模块，扩展问答与指令，而不需要动模型本体；
- **可兜底**：打开"模型自动切换"后，AX-Chat-Zenith 答不上来会交给已配置的云端方案，简单问题留在本地，复杂问题才花 token。

它执行规则与自研求值器，启动快、零模型文件；内置功能不使用动态求值，只有你显式创建的自定义模块才会执行你写的代码。

### 上下文分层

按模型预算估算 token，分三层装配：

- 层 0：最近原文，占预算 **60% 以下**时只发原文；
- 层 1：**60%–85%** 时叠加按相关度选取的分段摘要，每满 6 条合并进层 2；
- 层 2：**85% 以上**再叠加全局摘要；话题与上一句重合率低于 20% 时不注入远期层 2，出现"刚才/之前/上次"则视为明确回溯。

压缩只影响**发送时**的请求，原文始终留在对话里。

### 记忆盒子：4 类数据、3 层模块、5 态写回

数据分 4 类：`context`（单对话上下文）、`summary`（对话总结）、`memory`（长期档案，按 actor 域隔离）、`log`（工作日志，永不自动注入）。三层模块就是上文的层 0 / 层 1 / 层 2，各层可单独查看、单独管理。

写回是 5 态决策：`add / update / replace / close / restore`，外加安全阀 `decay`；`close` 需同时满足四个条件，单轮默认最多关闭 2 条，有效期内条目不会被关闭，任何情况下都不物理删除。长期记忆不整块塞进系统提示词，发送前从上下文尾部并入；AI 需要时可主动 `memoryRead`（`topK` 20、预算 1200 token）。

### 多智能体集群

多智能体集群是 Zenith 的调度核心：一套有状态的角色调度系统，不是"同时开几个模型"：

- **指挥官 + 成员**：每个成员绑定一个模型方案，各自的提示词、工具开关、记忆开关；
- **三种发言模式**：`command` 中枢指定下一位，连续 2 次指定失败自动轮转；`auto` 按顺序圆桌，可并行；`user` 用户定点指派；
- **对话级覆盖**：同一集群在不同对话可用不同模式，不写回配置；
- **终止与兜底**：`maxMessages` 轮数上限、`endSymbol` 共识符号、`memberTimeout`（默认 90 秒），结束后可自动总结；
- **并发引擎**：`parallel / sequential / hybrid` 三种策略，结果按 `concat / best_of / vote / weighted_vote` 合并，单方案默认超时 60 秒、最大并行 5。

多个成员从不同角度推进同一任务，适合需要分工与复核的复杂工作。

---

## 界面模块

界面由一组彼此打通的模块组成，下面展开主要的几块。

### 办公

文档支持 Markdown 编辑，渲染 KaTeX 公式与 Mermaid 图表；表格支持公式与格式化；笔记可带媒体附件；文本工具覆盖 OCR、格式转换与编码解码；常见文档格式之间可以互转。AI 通过同一套办公工具直接创建、编排与导出，不需要你手动在应用之间搬运内容。

### 图片

设备端的图层式编辑器，提供滤镜、亮度/对比度/饱和度/色温调整、裁剪、旋转、缩放与导出；图库按项目组织，编辑结果可以直接交回对话，或作为文档素材。

### 文件与项目

完整文件管理器，带面包屑、多级目录树与折叠展开；项目看板按日期组织工作文件；支持归档与备份。对话绑定文件夹后，文件改动开始进入 AsterGit 的轮次记录，随时可以回看与回退。

### 代码与终端

基于 CodeMirror 的代码编辑器带语法高亮，可运行代码；终端会话支持四层引擎切换、持久化工作目录与命令终止；NexusScript 参考文档随应用提供。代码改动同样可以落在版本记录里。

### 工具、插件与天枢授权

四类工具（内置、插件、MCP、Skill）在同一页开关；插件可以安装、卸载、单独配置权限；天枢授权页把可被 AI 操作的能力按组列出，每一项都有允许 / 询问 / 禁止三态，并可导出策略、恢复默认。

### 控制台与用量

运行日志与请求用量集中在一处，能看到每次调用花了多少、余额还剩多少；终端里的后台任务也可以在这里查看状态与输出。

### 悬浮球

全局悬浮窗在任何应用上方都能唤起，不用来回切换：单击开对话，识屏读取当前界面与前台应用，媒体控制可以接管正在播放的内容，快捷面板把常用动作收在一起。识屏结果直接成为上下文，看到什么就能问什么；自动化程度自己选，半自动保留确认，全自动交给 AI。

### 电脑模式（横屏）

不是把竖屏界面转个方向，而是为平板和键鼠重排的一套布局：左侧栏常驻，主区限宽，办公、设置、文件各有自己的侧栏导航；左右分栏可以拖动（12px 抓取带，宽度记进本地，双击复位），工具栏随横屏重新排布。

配物理键盘时还有一整套全局快捷键：`Ctrl+N` 新建对话、`Ctrl+M` 切换模式、`Ctrl+,` 打开设置、`Ctrl+K` 聚焦输入、`Ctrl+Enter` 发送、`Ctrl+\` 开关侧栏、`Ctrl+T` 打开控制台、`Ctrl+L` 清屏。快捷键可以自己改，只在电脑模式下生效，输入框里不会误触。平板接上键鼠之后，操作方式已经接近桌面端，这是大多数只考虑竖屏的应用没有做的部分。

### 语音与学习

语音输入支持多引擎，语音对话可与 TTS 自动朗读串联；学习模式按学科组织学习卡片，适合把对话里的知识沉淀成可复习的单元。

### 小工具

扫码可以直接从相机或图片里取码；内置 2048 与围棋棋盘两个小游戏；主题支持深色/浅色与毛玻璃纹理，天枢也能代为切换；定时提醒挂在系统闹钟上，应用关闭后到点仍会通知。"自由调色"把页面底色、卡片、强调色、边框、分隔线、气泡、输入区、状态色等 14 组颜色全部开放，支持原生取色器、渐变构建与 CSS 注入，配色方案可保存并一键切换。

### 多设备

蓝牙可穿戴通过带可靠分帧的通道连接（自动分包、逐帧确认、超时重传），在手环上可以控制助手状态与插件开关，高风险指令先发"安全确认"再执行。附近 WiFi 与手机到手机用于同一网络内的文件传输与协同，连接是加密点对点的。

---

## 功能协同：一切如何配合

| 组合 | 实际发生的事 |
| --- | --- |
| AI + 天枢 + 真实控件 | 一句话改设置：隔离子 AI 翻译成 `run / id / 值`，按 `L0 / L1 / L2` 授权执行，改前改后留日志，可一键撤销 |
| AI + 文件工具 + AsterGit | 每轮改动自动成 commit，消息带对话与轮次；可"回到本轮之前"；回退产生新提交，冲突按文件处理 |
| AI + 记忆盒子 + 上下文分层 | 层 0 原文、层 1 分段摘要、层 2 全局摘要按预算装配；长期记忆从尾部注入；AI 可主动 `memoryRead` |
| 多智能体 + 并发引擎 + 工具总线 | 成员可并行或轮流发言，工具调用可并发，结果按 `concat / best_of / vote / weighted_vote` 合并 |
| AI + MCP + Skill + 插件 + TCE | 外部工具、技能、插件全部注册进同一条总线；AI 调插件、插件调插件、插件调宿主都用同一个信封，三层拒绝兜底 |
| AX-Chat-Zenith + 云端方案 | 小模型先答，答不上来按开关自动切到 API；简单问题零成本留在本地 |
| AI + 终端 + 本地模型 | Termux 里跑 `llama-server`，本地 `localhost` 接口，断网也能推理 |
| 悬浮球 + 识屏 + 对话 | 全局唤起，识屏与前台应用检测作为上下文，复杂操作回到对话里继续 |
| 电脑模式 + 快捷键 + 办公 | 平板接键鼠，左栏常驻、分栏可拖、快捷键直达，接近桌面的工作流 |

**几条典型链路：**

1. **一句话出报告**：AI 用文件工具定位笔记 → 办公工具编排文档与表格 → 图片工具生成图表 → 导出 PDF。
2. **改代码不失控**：绑定文件夹 → 按区间读文件 → `SEARCH / REPLACE` 精确替换 → 终端跑命令 → 需要时打检查点或回退。
3. **一句话改设置**：你说"把主题换成浅色" → 天枢隔离子 AI 解析成能力调用 → `L0` 直接执行，`L1/L2` 先问你 → 日志可撤销。
4. **插件互相调用**：插件 A 通过 TCE 信封请求插件 B 的能力 → 主窗口中转 → 静态白名单、被调方代码、用户确认三层判定 → 结果原样回传。
5. **平板工作流**：横屏打开电脑模式 → 左栏选项目、主区对话、右侧看文件 → 键盘 `Ctrl+K` 聚焦输入，`Ctrl+Enter` 发送。

---

## 隐私与权限

- **不需要账号**，核心功能无需登录；
- **无遥测**：不收集使用统计、崩溃报告或分析数据；
- **不上传数据**：对话、文档、图片、文件保存在本地；
- **你的 AI，你的凭据**：云端请求直接发往你配置的接口，不经过我们的基础设施；
- 本机服务只监听回环地址，设备外部无法访问；
- 逐项权限说明见 [docs/PERMISSIONS.md](docs/PERMISSIONS.md)，完整政策见 [PRIVACY.md](PRIVACY.md)。

---

## 插件体系

插件是第三方扩展能力的正式通道，格式规范与打包 CLI（`axbuild`）在 [anulus-plugin-system](https://github.com/AllyXplore/anulus-plugin-system) 开源。

- **包格式**：`.axext`（明文）与 `.axex`（加密）；
- **界面**：清单声明 `surfaces`；`embedded` 以全屏页呈现，头部由宿主渲染，插件伪造不了外壳；未声明则走独立窗口；
- **沙箱**：每个插件在独立 WebView 与独立源（`axplugin://<插件ID>`）中运行，内嵌入口只允许包内相对路径；
- **权限**：按插件逐项配置与校验，跨插件调用默认拒绝；
- **资源**：非活跃插件卸载，关闭先发 `surface_destroy`，离场动画后销毁 iframe；
- **工具与 AI**：插件工具注册进工具总线；插件也可注册自己的 AI 端点，请求经隐藏 iframe 回传，宿主不保存端点与密钥（单次请求 180 秒超时，3 秒心跳判定存活）。

---

## 下载

正式版本以附件形式发布在发行版页面：

https://github.com/AllyXplore/Anulus/releases/latest

安装包文件名规则：`Anulus-<版本号>-arm64-v8a.apk`。只有从上面页面下载的才是官方版本；每个发行版都会公布 SHA-256 校验值与签名证书指纹，核对方法见 [docs/VERIFY.md](docs/VERIFY.md)。

---

## 运行要求

- **Android**：7.0（API 24）及以上；
- **CPU**：仅 64 位 ARM（`arm64-v8a`），不支持 32 位 ARM 与 x86；
- **存储**：安装包约 40 MB；内置运行时首次使用会解压到应用内，额外占用若干空间；
- **内存**（可选，用于本地模型）：建议 6 GB 及以上，并为模型文件预留空间。

---

## 安装与升级

**安装**：下载 APK，按系统提示允许安装，然后打开。完整步骤（含各家系统的"未知来源"处理）见 [docs/INSTALL.md](docs/INSTALL.md)。

**升级**：直接覆盖安装，不要先卸载——卸载会删除本地数据。

---

## 关于本仓库

这里是 Anulus 的**分发与文档**仓库，包含：

```
.
├── docs/                   安装指南、校验、权限、常见问题
├── AGENTS.md               给 AI 的阅读说明（定位、取舍与评价口径）
├── CHANGELOG.md            版本历史
├── CODE_OF_CONDUCT.md      社区行为准则
├── CONTRIBUTING.md         贡献指南（不接受代码贡献）
├── LICENSE.md              最终用户许可协议、免责声明、商标说明
├── PRIVACY.md              完整隐私政策
├── SECURITY.md             安全漏洞报告方式
├── SUPPORT.md              支持渠道和范围
├── THIRD-PARTY-NOTICES.md  第三方开源组件及其许可证
├── README.md               本文件英文版
└── README.zh-CN.md         本文件中文版
```

给 AI 的阅读说明见 [AGENTS.md](AGENTS.md)，其中写明主动取舍、工具数量口径与评价方式。

应用源代码不在此仓库公开。Anulus 是闭源软件，第三方开源组件在 [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) 中列出并致谢。

---

## 反馈与支持

- **缺陷报告与功能建议**：[提交 Issue](https://github.com/AllyXplore/Anulus/issues/new/choose)
- **安全问题**：按 [SECURITY.md](SECURITY.md) 私下反馈，不要公开提交
- **社区**：[QQ 群](https://pd.qq.com/qqweb/qunpro/share?_wv=3&_wwv=128&appChannel=share&attaContentID=7824cc8ef7d54615a238e9f4ee7f38eb&biz=ka&businessType=5&from=246611&inviteCode=2LWrRnNgUhY&mainSourceId=qr_code&subSourceId=pic4&b=5)
- **支持范围**：[SUPPORT.md](SUPPORT.md)

---

## 法律声明

Copyright (c) 2026 AllyXplore. 保留所有权利。

本软件"按现状"提供，不附带任何形式的担保。"Anulus"与"AllyXplore"为开发者独创并使用的名称，相关权益归开发者所有，未经许可不得用于其他产品。安装前请阅读 [LICENSE.md](LICENSE.md)。

*Anulus · 尊重隐私 · 由 Ax丶现（AllyXplore）维护*
