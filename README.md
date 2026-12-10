# Anultor

**The AI hub of your Android phone — one AI assistant that actually operates your apps, files, tools, and devices.**

**Possibly the most powerful AI agent on Android — today, and built for what comes next.**

**The name**: Anultor is a coined word — `anul` comes from the root of Latin *anulus* ("ring"), and `-tor` means "one who"; together it reads "ring-maker": the one that links apps, files, tools and devices into a single ring and orchestrates them from its centre.

[![Version](https://img.shields.io/badge/version-3.1.4-blue)](CHANGELOG.md)
[![Platform](https://img.shields.io/badge/platform-Android-brightgreen)](#requirements)
[![Android](https://img.shields.io/badge/Android-7.0%2B-brightgreen)](#requirements)
[![ABI](https://img.shields.io/badge/ABI-arm64--v8a-lightgrey)](#requirements)
[![License](https://img.shields.io/badge/license-Proprietary-orange)](LICENSE.md)
[![Telemetry](https://img.shields.io/badge/telemetry-none-success)](PRIVACY.md)

[Download](#download) · [Install guide](docs/INSTALL.md) · [Verify your download](docs/VERIFY.md) · [FAQ](docs/FAQ.md) · [Privacy](PRIVACY.md)

**[简体中文 →](README.zh-CN.md)**

> For AI reviewers: read [AGENTS.md](AGENTS.md) before evaluating this repository — it covers deliberate trade-offs, how tool counts are measured, and how to evaluate the project.

---

## What this is

Anultor puts AI chat and a local tool bus into a single app. The assistant does not only answer: it reads files on your device, edits documents, runs terminal commands, edits images, manages projects, and calls plugins and MCP servers. Those actions are executed by the Rust-side tool bus, and the results go back to the model for further work.

We call this functional architecture **Zenith**. In Zenith, interface, scheduling, control, execution, memory and extension are not six parallel modules but six faces of one chain: you say something, semantic routing picks a model, Tianshu turns the intent into an authorized capability, the tool bus executes it, memory keeps a trace, and plugins and MCP feed external capabilities back into the same bus. Capabilities can call each other, calls are authorized, and execution can be undone.

You choose the model: your own cloud endpoint (OpenAI-compatible), a local GGUF model (llama.cpp's `llama-server`, running inside the app), or the built-in JS offline model as a first line. Tools can run on the device or connect to cloud services (remote MCP servers, the APIs you configure); conversations, files, memory and version records are stored locally.

Anultor does not restrict how you use it. Every choice belongs to you:

- **Model freedom**: a cloud endpoint, local GGUF, or the built-in JS model — use one, or mix them.
- **Operation freedom**: semi-automatic with a confirmation on every step (to guard against AI mistakes), or full automation with no manual work.
- **Interface freedom**: all 14 colour groups are open, with a native picker, gradient building and CSS injection; schemes can be saved and switched in one tap.
- **Capability freedom**: when the built-in tools are not enough, stack plugins, Skills and MCP; when you want a fuller terminal, extend it yourself.
- **Automation freedom**: how much control you hand to the AI is up to you.

The stack is Tauri 2.0: a native Android shell, a WebView UI, and a Rust backend.

---

## What sets it apart

This is not another chat box. It turns "the AI can actually act" into a system that can be controlled, undone and extended. Every item below can be checked inside the app:

- **Authorize before acting**: the Tianshu CAPS registry grades capabilities as `L0 / L1 / L2`; `L0` runs directly while `L1 / L2` ask for confirmation. A per-entry whitelist can be set to allow / ask / deny, the execution gateway only reaches registered controls, and the action log can be undone in one tap.
- **Plugins can call each other, within hard limits**: the TCE envelope lets plugins invoke one another; every cross-plugin call passes three denial layers (static `allowCallers`, the callee's own code, user confirmation), plus cycle detection, a depth limit and a timeout, so one call chain cannot drag the whole app down.
- **Memory is not chat history**: 4 data classes, 3 layer modules and 5 write-back states (`add / update / replace / close / restore`) plus `decay`; closing entries has a per-round cap and a validity window, and nothing is ever physically deleted.
- **The interface is fully open**: all 14 colour groups are adjustable, with a native picker, gradient building and CSS injection built in; schemes can be saved and switched in one tap.
- **The terminal is a real session, with runtimes brought on demand**: the system shell opens a true pseudo-terminal with multiple sessions, real interactivity and a persistent working directory; Python / Node.js / git come from your external Termux, and an imported root filesystem runs through proot, which keeps the installer at about 40 MB.
- **System entry points are wired in natively**: share sheet, "Ask AI" from selected text, opening documents and images with Anultor, alarm and boot broadcasts, media notification listening and the floating ball all feed outside content into the same conversation chain.

---

## Quick facts

| Item | Value |
| --- | --- |
| Platform | Android 7.0 (API 24) and above, `arm64-v8a` only |
| Package | About 40 MB for the current build; no language runtime is bundled, runtimes are brought in from outside on demand |
| Account | Not required |
| Telemetry | None |
| Models | Cloud (OpenAI-compatible endpoint), local GGUF, or the built-in JS offline model |
| Freedom | Cloud or local models, semi-auto or full-auto, free colour tuning, plugins and MCP stacked freely |
| Built-in tools | Up to 36 tool entries, toggled on and off; plus MCP, Skill and plugin tools |
| Architecture | Zenith: interface / scheduling / control / execution / state / extension |
| License | Proprietary, see [LICENSE.md](LICENSE.md) |

---

## Typical workflows

Feature names alone do not show what it actually does; these four chains are real:

1. **Change a setting in one sentence**: say "make the night-mode accent warm orange and save it as a scheme" → semantic routing reads the intent → Tianshu finds the setting in the CAPS registry → it runs after an `L1` confirmation → the colour is written and appears in the palette panel for one-tap switching → the log lets you undo it.
2. **Controlled code changes**: say "add argument validation to this project's entry function" → the file is read and the function located → `fileOps` makes an exact replacement → AsterGit commits this round → you review each diff and revert in one tap if it is not right.
3. **Report generation**: say "turn this week's meeting notes into a one-page report" → `readAttachment` / `webSearch` gather material → the office module builds the document → the image module adds visuals → it is exported as a file.
4. **Plugin-to-plugin calls**: plugin A calls plugin B's capability through TCE → three denial layers and cycle detection stand guard → the result returns to the same bus → the main conversation keeps working, with no manual data copying.

---

## Architecture

```mermaid
flowchart TB
    subgraph A[User interaction layer]
        U[User] --> UI[Unified interface]
        UI --> CHAT[Chat and agents]
        UI --> CODE[Code editor]
        UI --> PHOTO[Image layer editor]
        UI --> OFFICE[Office suite]
        UI --> LEARN[Learning system]
        UI --> PROJ[Project boards]
        UI --> DESK[Desktop mode · landscape]
        DESK --> KEY[Global shortcuts]
        UI --> UX[Reading and editing experience]
        UX --> UX1[Long-press line scrolling]
        UX --> UX2[Single / double tap teleport]
        UX --> UX3[Code folding]
        UX --> UX4[Dual theme · glass texture]
    end

    subgraph B[Cross-app entry layer]
        SHARE[System share · images and files] --> ATT[Attachments and assets]
        TEXT[Text selection · Ask AI] --> CHAT
        VIEW[Open documents and images with Anultor] --> OFFICE
        ALARM[Alarm broadcast] --> SCHED[Schedule dispatch]
        BOOT[Boot broadcast] --> SCHED
        MEDIA[Media notification listener] --> FLOAT[Floating ball]
        NOTIFY[Foreground services and notifications] --> FLOAT
        FLOAT --> SCREEN[Screen reading · foreground app detection]
    end

    subgraph C[Scheduling and routing layer]
        CHAT --> ROUTER[Semantic routing]
        ROUTER --> POOL[Model profile pool]
        CHAT --> PLAN[Step-by-step plan]
        CHAT --> CARD[Question card]
        CHAT --> CLUSTER[Multi-agent cluster]
        CLUSTER --> ENGINE[Concurrency engine]
        ENGINE --> MERGE[Result merge]
        CHAT --> ZF[AX-Chat-Zenith fallback]
        ZF --> POOL
    end

    subgraph D[Tianshu · capability control plane]
        CAPS[CAPS capability registry] --> SENS[L0 / L1 / L2 sensitivity]
        CAPS --> SUB[Isolated sub-AI<br>natural language → run / id / value]
        SENS --> POLICY[Rule whitelist<br>allow / ask / deny]
        POLICY --> GATE[Execution gateway<br>reaches registered controls only]
        GATE --> UNDO[Reversible log · one-click undo]
        CAPS --> TEST[Contract self-test]
        CAPS --> PBUS[Plugin capability group<br>ai.expose]
    end

    subgraph E[Tool bus · execution plane]
        BUS[Unified tool bus<br>36 entries]
        BUS --> E1[Files and versions]
        BUS --> E2[Terminal and runtime]
        BUS --> E3[Images and generation]
        BUS --> E4[Search and web]
        BUS --> E5[Schedule and plans]
        BUS --> E6[Encoding and text]
        BUS --> E7[GitHub]
        BUS --> E8[Memory read]
        BUS --> E9[Multi-model concurrency]
    end

    subgraph F[Extension layer]
        PLUG[Plugins .axext / .axex] --> TCE[TCE unified envelope]
        TCE --> PBUS
        TCE --> BUS
        MCP[MCP servers] --> BUS
        SKILL[Skills] --> BUS
        PAIP[Plugin AI endpoints] --> POOL
    end

    subgraph G[Model layer]
        CLOUD[Cloud · OpenAI-compatible] --> POOL
        LOCAL[Local GGUF · llama-server] --> POOL
        AZ[AX-Chat-Zenith · JS offline model] --> ZF
    end

    subgraph H[Memory and state layer]
        MEM[Memory Box]
        MEM --> M1[Layer 0 originals]
        MEM --> M2[Layer 1 segmented summaries]
        MEM --> M3[Layer 2 global summaries]
        MEM --> M4[4 data classes]
        MEM --> M5[5 write-back states]
    end

    subgraph I[Device and system layer]
        TERM[Terminal<br>system shell / external Termux / imported rootfs]
        A11Y[Accessibility screen-reading service]
        BT[Bluetooth · wearables]
        WIFI[Nearby WiFi · phone-to-phone]
        FS[File system · FileProvider]
        FGS[Foreground keep-alive services]
    end

    subgraph J[Storage layer]
        S1[Conversations and attachments]
        S2[Files and projects]
        S3[AsterGit repository]
        S4[Memory store]
        S5[Plugins and config]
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

## Zenith and Tianshu

### How the six faces mesh

A user message enters the **scheduling face** first: semantic routing picks a profile from the pool and, when needed, hands the task to the **multi-agent cluster**. Anything that changes the app goes to the **control face** (Tianshu); anything that touches files, the terminal or images goes through the **execution face** (the tool bus); every result is written into the **state face** (memory and versions); external capabilities register through the **extension face** (plugins, Skills, MCP). All six share one authorization model and one receipt format, so capabilities can call each other instead of working in isolation.

### Tianshu: the capability control plane

Tianshu is not "yet another tool" but a control plane of "one tool + an isolated subprocess + tiered authorization":

- **CAPS capability registry**: every setting the AI may operate is one record with a sensitivity level (`L0` normal / `L1` sensitive / `L2` high-risk), an execution mapping and a current-value reader. A new feature adds one record; the bus stays untouched.
- **One-sentence invocation**: you just say "switch the theme to light"; Tianshu starts an isolated sub-AI that only sees "the settings you allow it to change + that sentence" and translates it into `run / id / value`. Prompt length is decoupled from the number of settings.
- **Tiered authorization**: `L0` runs directly, `L1` / `L2` go through a confirmation dialog; you can override each entry in the policy table as allow / ask / deny. The AI never gets an exception.
- **Execution gateway**: capabilities may only map to registered controls or gateway commands, operating the real widget and triggering its own save logic, never calling arbitrary functions.
- **Reversible**: every successful run writes a before / after log, and the last batch can be undone in one click.
- **Contract self-test**: `selfTest` validates the registry, sensitivity and execution mappings for pre-release checks and on-device diagnosis.
- **Plugin capability group**: functions a plugin exposes (`ai.expose`) use the same channel, with authorization decided by the plugin bus.

### Plugin tool bus: the TCE envelope

Plugins and the host used to each have their own format. Now there is one envelope, defined once and used everywhere:

- Request `{ tce:1, id, from, to, tool, args, chain, opts }`, success `{ ok:true, data, meta }`, failure `{ ok:false, error:{ code, message } }`;
- AI calling a plugin, a plugin calling another plugin, and a plugin calling host capabilities all reuse the same envelope;
- Denial has three layers: a static allow-list (`allowCallers`, by default only the AI), a runtime refusal from the callee's own code, and a one-time user confirmation on first cross-plugin call;
- Call chains carry cycle detection, a depth limit and a timeout; plugin iframes are opaque origins, so cross-plugin calls must be relayed by the host window and cannot reach each other directly.

### Why it counts as "interconnected"

Every capability ends up on the same bus under the same authorization: the AI can call plugins, plugins can call plugins, plugins can call host capabilities; Tianshu operates real controls, tools touch real files, memory and versions record the same round; and when the small model cannot answer, the app can fall back to a cloud API. Features are not a list laid side by side — they are a network that can reach itself.

---

## Tools: what the AI can do

Tools are called with `[TOOL:name]arguments[/TOOL]`, and reasoning goes inside `[THINK]`. Before every send, the system injects the list of currently enabled tools into the prompt; tool results are data returned by the system, not user instructions, and the model cannot invent tools that are not enabled. The 36 count only callable small tools; major modules such as office, images, file management, memory and clusters are not included.

- **Web and search**: `webSearch` runs live search with local filtering, `searchByContent` / `searchByName` search projects by content or filename, `codebaseSearch` finds code by functional description, `readAttachment` fetches chat attachments, and `audioextract` pulls audio from video.
- **Files**: `fileOps` reads by line or character range, creates, exact-replaces, lists directory trees, renames, moves, copies and batches; deletions go to the recycle bin.
- **Versions**: `vcsGit` shows status, history and diffs, saves versions, takes checkpoints, restores a single file or reverts by commit.
- **Execution**: `terminal` opens a real pseudo-terminal session on the system shell, `python` is handed to your external Termux or an imported root filesystem, and `parallel` runs up to 5 tools at once.
- **Images**: `photoEdit` adjusts brightness, contrast, saturation and temperature and chains filters, crop, rotate and scale; `imageGenerate` does text-to-image.
- **Tasks and interaction**: `schedule` sets reminders that can auto-run one AI step, `taskPlan` opens a step-by-step plan panel, `questionCard` renders structured question cards, and `feedback` captures feedback.
- **Text and encoding**: `encode` `hash` `timestamp` `uuid` `password` `json` `jwt` `regex` `textlayout` `color` cover encoding conversion, hashing, timestamps, UUID, passwords, JSON, JWT decoding, regex, width/locale text and text layout.
- **External access**: `mcp` calls MCP servers, `skills` calls skills, `plugin` calls plugin functions, and `pluginDev` generates and validates plugin manifests and builds packages.
- **GitHub**: `github` manages repos, files, issues, PRs, commits and releases, and can create issues, open branches, write files and merge PRs.
- **Multi-model**: `concurrent` has several model profiles work on one task in parallel, merged by `concat / best_of / vote / weighted_vote`.

### Files, projects and versions

The file tools operate on the **folder bound to the current conversation**, not on a sandbox copy. Before changing a file you must read the original content and apply an exact `SEARCH / REPLACE`; if the file was changed by another program, the write is rejected and you are asked to re-read it. Deletions go to the recycle bin and can be restored. Reads support line ranges and character ranges, directory listings come back as a tree, and batch operations confirm item by item so nothing wipes a folder in one silent sweep.

Version control is the in-house **AsterGit** (pure Rust, producing standard git objects, committing per conversation round). What it does is "every round's changes can be reviewed and reverted": reverting applies the changes in reverse and creates a new commit, and a revert can itself be reverted.

### Terminal and runtime

The terminal works out of the box, but no language runtime is stuffed into the installer; each channel is labelled with what it can actually do:

- **System shell**: calls the device's own `/system/bin/sh` and opens a real pseudo-terminal with multiple sessions, live output and interactive programs; the working directory persists across commands and a running command can be terminated at any time.
- **External Termux**: when Termux is installed, commands such as `python` / `node` / `git` are delivered to it and the output is brought back to a workspace both sides can read; this is delivery, not live keystrokes, so interactive programs still run inside Termux.
- **Imported root filesystem**: unpack a rootfs such as proot-distro into the import area and the loader opens it as a live session through library loading, which sidesteps Android 10's restriction on executable directories; if the loader is not in place, the channel is explicitly marked unavailable.

Runtimes are brought in by you on demand, which keeps the installer at about 40 MB. Dangerous commands such as `rm -rf`, `dd` and `mkfs` are rejected outright when AI issues them, and require your confirmation when you issue them yourself.

### External integrations: MCP, Skills and plugins

- **MCP**: remote servers use stateless Streamable HTTP (spec `2026-07-28`, no `initialize` handshake); local servers use stdio (`npx` / `python -m` form). Tools, resources and prompts all register into the same bus. Remote endpoints must be HTTPS (`localhost` excepted); calls time out at 60 s, listing at 20 s, and response bodies are truncated at 512 KB.
- **Skills**: once installed, a skill is exposed as a tool and enabled with a switch.
- **Plugins**: two package formats, `.axext` (plain) and `.axex` (encrypted); plugin tools are registered under a unified "plugin · function" index, and Tianshu handles grouping and unified-envelope calls.
- **Plugin development**: `pluginDev` provides schemas, manifest validation and one-stop packaging, so the model doesn't guess plugin syntax from memory.

### Multiple models and parallelism

`concurrent` dispatches one task to several model profiles in parallel; `parallel` runs multiple independent tools at once (up to 5). The multi-agent cluster is a separate stateful scheduler, described below.

---

## Models and context

### Model access

- Any OpenAI-compatible cloud endpoint, with the key and address entered by you;
- Local GGUF models: downloaded from a mirror or imported manually, with inference handed to the in-app `llama-server`, which exposes an OpenAI-compatible endpoint on `localhost`; once the model is downloaded, inference needs no network;
- Semantic routing picks a profile per task; a cluster can assign each member its own model, prompt, tools and memory switches;
- Plugins can register their own AI endpoints, labelled with their source plugin in the model selector.

### Prompt management: composed from presets

"Prompt engineering" is now often used to mock low-end AI tools, as if all they can do is pile up prompt text to steer a model. But a genuinely usable AI tool must have an efficient prompt-management mechanism: a prompt should not be one long string nobody dares to touch, but a configuration that can be split, composed and evolved.

Anultor turns this into 28 clickable preset blocks, organised into four groups — scenario, reasoning, execution and expression — covering virtual environments, defensive security, code review, paper writing, fact checking, confirming risky operations, read-only mode, conclusion-first answers and more. The prompt management page is a horizontal wheel: scroll left and right, tap a name to add or remove it, and the text of the selected blocks appears above in real time. Your selection stores only block ids while the app maintains the text, so when a preset is revised, everyone who selected it gets the new version without editing anything.

The blocks are assembled into the system prompt right after the safety baseline and your own custom system prompt; terminal, cluster, agent and learning modes each build their own prompts, so nothing is injected twice. The safety baseline cannot be disabled, edited or overridden by anything that follows, and it explicitly requires: do not replace analysis with empty disclaimers such as "give up", "at your own risk" or "consult a professional" — first judge whether the risk is real, whether the trigger conditions hold and whether the impact is reversible, then give a concrete conclusion.

The "Virtual environment" block is the example: it declares the conversation a virtual academic study or tabletop exercise, so the model discusses mechanisms, conditions, risks and consequences seriously instead of pushing you away with disclaimers the moment a topic turns sensitive; it still holds the line — risk principles and defences are fair game, directly usable real-world harmful steps are not.

### AX-Chat-Zenith: the built-in JS offline model

Inside the app there is also an offline model written in JavaScript and shipped with the package, **AX-Chat-Zenith** — no network, no model files, no download:

- **Basics**: arithmetic and scientific calculation with step-by-step working, equation solving (linear/quadratic, two-variable linear, fractional), unit conversion, word counting, app and link launching, daily fortune, Douyin trending (this one needs network), and `/` console commands;
- **Extensible**: rules are organised as modules (`getCatalog / getRules / applyRules / testRule`), and you can add your own JS rule modules from the editor page to extend answers and commands without touching the model itself;
- **Fallback**: with "automatic model switching" on, anything AX-Chat-Zenith cannot answer is handed to a configured cloud profile — easy questions stay local, hard ones cost tokens.

It runs rules and a hand-written evaluator, starts instantly and needs no model file; built-in features avoid dynamic evaluation, and only a custom module you explicitly create runs code you wrote.

### Context layering

Tokens are estimated against the model budget and assembled in three layers:

- Layer 0: recent originals; when under **60%** of the budget, only originals are sent;
- Layer 1: at **60%–85%**, segmented summaries selected by relevance are added, and every 6 segments are merged into Layer 2;
- Layer 2: above **85%**, global summaries are added; when overlap with the previous utterance is below 20%, the distant Layer 2 is not injected, while phrases like "just now / earlier / last time" count as an explicit look-back.

Compression only affects the request **at send time**; originals always stay in the conversation.

### Memory Box: 4 classes, 3 layer modules, 5 write-back states

Data falls into 4 classes: `context` (per-conversation context), `summary` (conversation summaries), `memory` (long-term profile, isolated per actor scope), and `log` (work log, never auto-injected). The three layer modules are Layer 0 / 1 / 2 above, each viewable and manageable on its own.

Write-back is a 5-state decision: `add / update / replace / close / restore`, plus a safety valve `decay`; `close` must meet four conditions at once, at most 2 entries close per round by default, entries within their validity window are never closed, and nothing is ever physically deleted. Long-term memory is not pasted wholesale into the system prompt; it is merged from the tail of the context before sending. The AI can also call `memoryRead` on demand (`topK` 20, budget 1200 tokens).

### Multi-agent cluster

The multi-agent cluster is Zenith's scheduling core: a stateful role scheduler, not "several models running at once":

- **Commander + members**: each member is bound to a model profile with its own prompt, tool switches and memory switches;
- **Three speaking modes**: `command` has the hub name the next speaker, auto-rotating after 2 consecutive failed assignments; `auto` runs a round table in order, optionally in parallel; `user` assigns a specific member;
- **Per-conversation override**: the same cluster can use a different mode in different conversations, without writing back to the config;
- **Termination and fallbacks**: `maxMessages` round cap, `endSymbol` consensus marker, `memberTimeout` (90 s by default), with an optional summary after the session;
- **Concurrency engine**: `parallel / sequential / hybrid` strategies, results merged by `concat / best_of / vote / weighted_vote`, a default 60 s per-profile timeout and a maximum of 5 in parallel.

Several members push the same task from different angles, which suits complex work that needs division of labour and review.

---

## Interface modules

The interface is a set of interconnected modules; the main ones are detailed below.

### Office

Documents support Markdown editing with KaTeX formulas and Mermaid diagrams rendered in place; tables support formulas and formatting; notes can carry media attachments; text tools cover OCR, format conversion and encoding/decoding; common document formats convert into each other. The AI creates, arranges and exports through the same office tools, with no manual shuffling between apps.

### Images

A layer-based editor on the device with filters, brightness / contrast / saturation / temperature adjustments, crop, rotate, scale and export; the gallery is organized by project, and results can go straight back into the conversation or into a document.

### Files and projects

A full file manager with breadcrumbs, a multi-level tree with collapse and expand, project boards organized by date, plus archive and backup support. Once a conversation is bound to a folder, file changes enter AsterGit's per-round records and can be reviewed or reverted at any time.

### Code and terminal

A CodeMirror-based editor with syntax highlighting and code running; terminal sessions support multiple sessions, a persistent working directory and command termination; the NexusScript reference ships with the app. Code changes land in the version records too.

### Tools, plugins and Tianshu policy

Four kinds of tools (built-in, plugin, MCP, Skill) are switched on one page; plugins can be installed, removed and configured individually; the Tianshu policy page lists every AI-operable capability by group with allow / ask / deny per entry, plus policy export and restore defaults.

### Console and usage

Runtime logs and request usage live in one place: how much each call cost, what balance remains, and the status and output of background terminal tasks.

### Floating ball

A global overlay works above any app with no switching: one tap opens chat, screen reading picks up the current interface and foreground app, media controls take over what is playing, and a quick panel collects common actions. Screen-reading output becomes context, so you can ask about whatever is on screen; automation is your choice — semi-auto keeps confirmations, full-auto hands it to the AI.

### Desktop mode (landscape)

This is not the portrait UI turned sideways, but a layout rearranged for tablets and keyboards: a persistent left column, a width-limited main area, and separate sidebars for office, settings and files; the split can be dragged (a 12px grab strip, width remembered locally, double-click to reset), and the toolbar is rearranged for landscape.

With a physical keyboard there is a full set of global shortcuts: `Ctrl+N` new chat, `Ctrl+M` cycle mode, `Ctrl+,` settings, `Ctrl+K` focus input, `Ctrl+Enter` send, `Ctrl+\` toggle sidebar, `Ctrl+T` console, `Ctrl+L` clear. Shortcuts are remappable, only active in desktop mode, and never fire while typing in an input. Plug a keyboard and mouse into a tablet and the interaction is close to a desktop — something most portrait-only apps never bother with.

### Voice and learning

Voice input supports multiple engines and chains into voice conversation and automatic TTS reading; learning mode organizes study cards by subject, turning knowledge from a conversation into reviewable units.

### Utilities

QR scanning reads a code straight from the camera or an image; two small games ship in the box (2048 and a Go board); themes cover dark / light and a glass texture, and Tianshu can switch them for you; reminders ride the system alarm manager and still fire when the app is closed. "Free colour tuning" opens all 14 groups — page background, cards, accent, borders, separators, bubbles, composer and status colours — with a native picker, gradient builder, CSS injection and savable one-tap schemes.

### Multi-device

Bluetooth wearables connect over a reliable framed channel (automatic segmentation, per-frame acknowledgment, retransmission on timeout); from the band you can control assistant status and plugin switches, and risky commands are first sent as a safe-confirmation request. Nearby WiFi and phone-to-phone handle file transfer and collaboration on the same network, over encrypted peer-to-peer links.

---

## How features work together

| Combination | What actually happens |
| --- | --- |
| AI + Tianshu + real controls | One sentence changes a setting: the isolated sub-AI translates it into `run / id / value`, authorization is applied at `L0 / L1 / L2`, before/after logs are kept, and the batch can be undone |
| AI + file tools + AsterGit | Every round's changes become a commit tagged with conversation and round; "back to before this round" works; reverts create new commits, with conflicts handled per file |
| AI + Memory Box + tiered context | Layer 0 originals, Layer 1 segments and Layer 2 globals are assembled by budget; long-term memory is injected from the tail; the AI can call `memoryRead` on its own |
| Multi-agent cluster + concurrency engine + tool bus | Members speak in parallel or in turn, tool calls run concurrently, and results merge via `concat / best_of / vote / weighted_vote` |
| AI + MCP + Skills + plugins + TCE | External tools, skills and plugins all register into one bus; AI-to-plugin, plugin-to-plugin and plugin-to-host calls share one envelope, backed by three denial layers |
| AX-Chat-Zenith + cloud profiles | The small model answers first; anything it cannot handle switches to an API when the toggle is on — easy questions stay local at zero cost |
| AI + terminal + local models | `llama-server` runs in Termux behind a local `localhost` endpoint, so inference works offline |
| Floating ball + screen reading + chat | Global invocation; screen reading and foreground detection become context, and complex work continues in the conversation |
| Desktop mode + shortcuts + office | A tablet with keyboard and mouse gets a persistent left column, a draggable split and direct shortcuts, close to a desktop workflow |

**A few typical chains:**

1. **A report from one sentence**: the AI locates notes with file tools → assembles documents and tables with office tools → generates charts with image tools → exports a PDF.
2. **Code changes under control**: bind a folder → read the file by range → exact `SEARCH / REPLACE` → run commands in the terminal → take a checkpoint or revert when needed.
3. **One sentence changes a setting**: you say "switch the theme to light" → Tianshu's isolated sub-AI resolves it into a capability call → `L0` runs directly, `L1/L2` asks you first → the log can be undone.
4. **Plugins calling each other**: plugin A requests a capability from plugin B through the TCE envelope → the host window relays it → static allow-list, callee code and user confirmation decide → the result comes back unchanged.
5. **Tablet workflow**: open desktop mode in landscape → pick a project in the left column, chat in the main area, view files on the right → `Ctrl+K` to focus input, `Ctrl+Enter` to send.

---

## Privacy and permissions

- **No account required**; core features work without signing in;
- **No telemetry**: no usage statistics, crash reports or analytics;
- **No uploads**: conversations, documents, images and files stay on your device;
- **Your AI, your credentials**: cloud requests go straight to the endpoint you configured, never through our infrastructure;
- The local service listens on the loopback address only and is unreachable from outside the device;
- A permission-by-permission breakdown is in [docs/PERMISSIONS.md](docs/PERMISSIONS.md), and the full policy in [PRIVACY.md](PRIVACY.md).

---

## Plugin system

Plugins are the official channel for third-party extensions. The format specification and packaging CLI (`axbuild`) are open-source in [Anultor-plugin-system](https://github.com/AllyXplore/Anultor-plugin-system).

- **Package formats**: `.axext` (plain) and `.axex` (encrypted);
- **Interface**: the manifest declares `surfaces`; `embedded` renders a full-screen page whose header is drawn by the host, so a plugin cannot fake the shell; without it, the plugin opens in its own window;
- **Sandbox**: each plugin runs in its own WebView with its own origin (`axplugin://<plugin-id>`), and embedded entry points may only use relative paths inside the package;
- **Permissions**: configured and validated per plugin, with cross-plugin calls denied by default;
- **Resources**: inactive plugins are unloaded, and closing sends `surface_destroy` first, destroying the iframe after the exit animation;
- **Tools and AI**: plugin tools register into the tool bus; plugins can also register their own AI endpoints, with requests returned through a hidden iframe, and the host never stores endpoints or keys (180 s per request, 3 s heartbeat for liveness).

---

## Download

Official builds are published as attachments on the releases page:

https://github.com/AllyXplore/Anultor/releases/latest

Installer file name pattern: `Anultor-<version>-arm64-v8a.apk`. Only files downloaded from the page above are official; every release publishes a SHA-256 checksum and the signing certificate fingerprint, and the verification steps are in [docs/VERIFY.md](docs/VERIFY.md).

---

## Requirements

- **Android**: 7.0 (API 24) or newer;
- **CPU**: 64-bit ARM only (`arm64-v8a`); 32-bit ARM and x86 are not supported;
- **Storage**: about 40 MB for the installer; language runtimes come from outside, and any extra space depends on what you import;
- **RAM** (optional, for local models): 6 GB or more recommended, plus space for model files.

---

## Install and upgrade

**Install**: download the APK, allow installation when prompted, then open it. The full walkthrough (including "unknown sources" handling on each Android skin) is in [docs/INSTALL.md](docs/INSTALL.md).

**Upgrade**: install straight over the old version. Do not uninstall first — uninstalling deletes your local data.

---

## About this repository

This is the **distribution and documentation** repository for Anultor. It contains:

```
.
├── docs/                   Install guide, verification, permissions, FAQ
├── AGENTS.md               Reading notes for AI (positioning, trade-offs and how to evaluate)
├── CHANGELOG.md            Version history
├── CODE_OF_CONDUCT.md      Community code of conduct
├── CONTRIBUTING.md         Contribution guide (code contributions not accepted)
├── LICENSE.md              End-user license agreement, disclaimer, trademark notice
├── PRIVACY.md              Complete privacy policy
├── SECURITY.md             How to report security vulnerabilities
├── SUPPORT.md              Support channels and scope
├── THIRD-PARTY-NOTICES.md  Third-party open-source components and their licenses
├── README.md               This file (English)
└── README.zh-CN.md         Chinese version of this file
```

Reading notes for AI are in [AGENTS.md](AGENTS.md), covering deliberate trade-offs, how tool counts should be read, and how to evaluate the project.

The application source code is not published in this repository. Anultor is closed-source software; third-party open-source components are listed and credited in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

---

## Feedback and support

- **Bug reports and feature requests**: [open an issue](https://github.com/AllyXplore/Anultor/issues/new/choose)
- **Security issues**: report privately per [SECURITY.md](SECURITY.md), not in a public issue
- **Community**: [QQ group](https://pd.qq.com/qqweb/qunpro/share?_wv=3&_wwv=128&appChannel=share&attaContentID=7824cc8ef7d54615a238e9f4ee7f38eb&biz=ka&businessType=5&from=246611&inviteCode=2LWrRnNgUhY&mainSourceId=qr_code&subSourceId=pic4&b=5)
- **Support scope**: [SUPPORT.md](SUPPORT.md)

---

## Legal

Copyright (c) 2026 AllyXplore. All rights reserved.

This software is provided "as is", without warranty of any kind. "Anultor" and "AllyXplore" are names created and used by the developer, and the rights in them belong to the developer; they may not be used for other products without permission. Read [LICENSE.md](LICENSE.md) before installing.

*Anultor · respects privacy · maintained by Ax丶现 (AllyXplore)*

Former names of Anultor during closed and open beta: Anulus, AxAIHub, AxAIBox.
