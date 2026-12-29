# duoduo

**A model call ends. The work shouldn't.**

[![npm](https://img.shields.io/npm/v/@openduo/duoduo)](https://www.npmjs.com/package/@openduo/duoduo)

DuoDuo is a long-lived local runtime for Claude, Codex, Grok, Antigravity, and Pi. Conversations, jobs, outputs, and prompts live in files on your machine. Foreground sessions handle live work; a scheduled subconscious distills experience into an intuition layer that every new session starts with, kept in Git so every change to what DuoDuo has learned has a diff and a revert.

DuoDuo is not another harness. Claude, Codex, Grok, Antigravity, and Pi are the harnesses, and they keep improving; DuoDuo is the environment that gives them durable state, time, channels, and a Git-tracked history. Talk to it from any channel you plug in: a chat app, a room, a button in your pocket, or another assistant that becomes DuoDuo through Tether.

Site and documentation: [openduo.ai](https://openduo.ai).

## Why Not Open Source?

**This codebase is not written for humans to read.**

duoduo is an agent that codes itself. An agent can read, understand, and modify what we publish on npm just fine. It doesn't need pretty source with comments and indentation.

Humans don't need to read the source. Humans need to **vibe with the agent** — describe what you want, let it figure out the implementation. That's the whole point.

> Human? Read this README, then run it and talk to it.
> Agent? The published packages are your source. See [Issues](#issues--feedback).

### What you may do with it

Source-available, and open to your agents. What we publish is licensed to you and to the agents you run: read it, de-minify or decompile it, debug it, patch it, train on it, and share your patches. The one thing you may not do is offer it, or something built from it, as a competing product or service. Two years after each release, that version becomes Apache-2.0. The terms are in [LICENSE](LICENSE); the summary an agent can act on is [LICENSE.agents.yaml](LICENSE.agents.yaml).

## Core Innovations

### 1. Filesystem-First, Event-Sourced Runtime

All state — conversations, outputs, jobs, memory — lives in durable files. Nothing critical is held only in process memory. The canonical event log (WAL) is written before any action executes.

This is not a backup strategy. The filesystem is the database. The event log is the source of truth. The process is stateless by default.

### 2. WAL-Before-Execute at the Gateway Boundary

Every inbound message follows a strict contract: write a canonical event to the append-only log _first_, then enqueue the session, then execute. Every input can be replayed and audited.

### 3. One External Identity, Many Internal Sessions

Externally, duoduo presents one coherent agent identity. Internally, it orchestrates multiple concurrent session actors — one per conversation channel, plus background job sessions and subconscious partitions — each with an explicit lifecycle. One daemon owns the runtime directory, and each session runs one turn at a time.

### 4. Dual-Loop Cognition: Cortex + Subconscious

**Foreground (Cortex)** responds to live channel messages. Sessions persist across restarts and keep their conversation history.

**Background (Subconscious)** runs on a cadence regardless of foreground activity. It consolidates memory, reflects on past sessions, and maintains a broadcast board of curated knowledge automatically loaded into every future session's context — even when no one is chatting.

### 5. Self-Programming Cognitive Topology

Subconscious behavior is defined by filesystem files — each partition has its own prompt, schedule, and cooldown. Partitions can modify their own prompts, create new partitions, and adjust their execution schedule. The runtime ships a scaffold; long-term behavior is increasingly authored by the agent itself, making the system self-extending over time.

### 6. Minimal Runtime Layer, Maximum Model Delegation

duoduo keeps application code deliberately thin. Reasoning, tool orchestration, and planning are delegated entirely to the model and its harness. The runtime owns only what the model cannot reliably own: durability, lifecycle, scheduling, and concurrency boundaries. As the model improves, the system improves without code changes.

## Two Ways to Watch It Work

### In a terminal: the operator console

```bash
duoduo console
```

A terminal view of the whole host. Switch between sessions, watch one and send it a note, read jobs, history, prompts, the memory board and usage, and answer questions that sessions ask you. Plain `duoduo` stays a simple chat in the current directory.

### In a browser: the dashboard

Open `http://localhost:20233/dashboard` while the daemon is running. The daemon serves the page itself, and it is read-only.

- **Header** — total cost, tokens, prompt-cache hit rate and tool calls, plus daemon health.
- **Activity** — one lane per active session, job and subconscious partition over the last 15 minutes or hour, marking tool calls, outputs, messages and failures.
- **Sessions, Jobs, Wakes, Subconscious** — counts that open into lists. Select an entry to follow only its events.
- **Event stream** — the event log as it is written. Double-click an event for its raw JSON.

| Mark | Meaning |
| ---- | ------- |
| ● | Running |
| ○ | Idle |
| ◇ | One-shot job or scheduled wake |
| ✕ | The last run failed |
| ✓ / · | Subconscious partition: done / pending |

To see it from another device, run `duoduo dashboard share`. It prints a link protected by a PIN and needs [tailcat](https://github.com/tailscale/tailcat) v0.8.0 on the host.

## Installation

```bash
npm install -g @openduo/duoduo
duoduo
```

Requires Node.js 20.3+ for the CLI and the channel plugins. The daemon is a native binary that npm installs as an optional dependency, so keep optional dependencies enabled.

| Platform | Supported |
| -------- | --------- |
| macOS 11+ on Apple Silicon, with arm64 Node | Yes |
| Linux x64 or arm64, glibc 2.35+ or musl | Yes |
| Intel Macs, Node under Rosetta, Windows | No. The last version for them is v0.9.1 |

Claude Code comes with duoduo. To run sessions on Codex, Grok, Antigravity, or Pi, install that CLI yourself and give it access to its provider; the `duoduo-runtime-admin` skill has the steps for each.

On first run, an interactive wizard walks through model configuration and directory setup.

duoduo runs the daemon directly on your machine (host mode). State lives in
host directories you choose during onboarding.

Upgrading from v0.9 or earlier? Read the [v0.10.0 upgrade notes](CHANGELOG.md#v0100---2026-12-23) first.

## Channel Plugins

Channels connect duoduo to external messaging platforms. Install and start a channel plugin alongside the daemon:

```bash
duoduo channel install @openduo/channel-feishu
duoduo channel feishu start
```

For the simplest Feishu setup, get the official bot `App ID` and `App Secret`
from:

- [open.feishu.cn/page/openclaw?form=multiAgent](https://open.feishu.cn/page/openclaw?form=multiAgent)

Then put them into your host-mode `~/.config/duoduo/.env` as
`FEISHU_APP_ID` and `FEISHU_APP_SECRET` before starting the channel.

Available:

- [`@openduo/channel-feishu`](https://www.npmjs.com/package/@openduo/channel-feishu) — Feishu / Lark
- [`@openduo/channel-ambient`](https://www.npmjs.com/package/@openduo/channel-ambient) — Ambient: DuoDuo in a room, and the voice path of DuoDuo Pocket ([openduo/ambient](https://github.com/openduo/ambient))
- [`@openduo/channel-tether`](https://www.npmjs.com/package/@openduo/channel-tether) — Tether: any assistant can become DuoDuo ([openduo/tether](https://github.com/openduo/tether))

The `duoduo-ambient` and `duoduo-tether` skills below walk an agent through setting up each of these two.

## Skills

This repo also publishes host-mode operations skills for agents that use the
[`skills`](https://skills.sh/) installer.

List available skills:

```bash
npx -y skills add https://github.com/openduo/duoduo --list
```

Install all skills for all detected agents, non-interactively:

```bash
npx -y skills add https://github.com/openduo/duoduo --all
```

Install globally for all detected agents, non-interactively:

```bash
npx -y skills add https://github.com/openduo/duoduo --global --all
```

Install only the duoduo operations skills:

```bash
npx -y skills add https://github.com/openduo/duoduo \
  --global \
  --yes \
  --skill duoduo-admin duoduo-channel-admin duoduo-runtime-admin
```

### Skill Triggering

Do not rely on agent-specific syntax such as `$skill-name`.

Use plain prompts such as:

- `使用 duoduo-admin 技能，解释我当前 duoduo host mode 的配置，并检查 daemon status/config。`
- `使用 duoduo-channel-admin 技能，安装并拉起 feishu channel，然后检查 status 和 logs。`
- `使用 duoduo-runtime-admin 技能，把日志级别调到 info、关闭 telemetry，并把修改后的配置讲清楚。`
- `使用 duoduo-channel-admin 技能，配置 stdio 的默认 workspace 和 prompt。`
- `使用 duoduo-ambient 技能，安装 ambient 频道，让我能用多多随身和 Passport 跟多多说话。`
- `使用 duoduo-tether 技能，把 ChatGPT 里的 Dots 接入多多。`
- `使用 duoduo-admin 技能，帮我定位这个 duoduo 问题；如果像是产品缺陷，就按 openduo/duoduo 的要求起草 issue。`

These skills are designed around host-mode operations after onboarding. They
cover:

- understanding how `stdio`, the daemon, channels, and runtime files fit together
- installing and operating Feishu and other duoduo-compatible channel plugins
- changing host-mode runtime settings such as log level, telemetry, cadence,
  and which runtimes are available
- investigating problems and preparing public-safe issues for `openduo/duoduo`

`duoduo-ultra` tells an agent what you mean when you ask it to work like `ultra`:
several copies of the conversation, each with its own direction toward the goal.
It needs duoduo 0.10.1 or later.

```bash
npx -y skills add https://github.com/openduo/duoduo --skill duoduo-ultra
```

Two more skills set up the channels outside this package:

- `duoduo-ambient` installs the ambient channel, connects it to a cerebellum, creates a pocket room, and pairs the DuoDuo Pocket app and the Passport.
- `duoduo-tether` connects another assistant, such as Dots in ChatGPT, the Grok app, or Claude Code, through the tether channel, approved by your passkey.

```bash
npx -y skills add https://github.com/openduo/duoduo --skill duoduo-ambient duoduo-tether
```

## Subconscious Partitions

Every release tag on this repo carries the reference subconscious
partition prompts shipped with that duoduo version under
[`subconscious/`](./subconscious/). The tree mirrors the layout installed
into the kernel directory (`<kernel>/subconscious/`) at fresh install
time.

**Why it's published here.** A `npm install` upgrade does not overwrite
an existing kernel's partition prompts — the install logic merges
missing files only, deliberately preserving agent self-programming and
local edits. When a new duoduo version ships revised partition prompts,
existing users are not automatically on them. This directory is the
canonical reference for what each tag considers "default" subconscious,
so operators can explicitly refresh their kernel against a chosen tag.

**How to refresh.** The host-mode skill `duoduo-runtime-admin` carries
the step-by-step refresh procedure, including preconditions, the
diff-before-overwrite discipline, how to handle user-authored
partitions, and the git-commit-as-rollback-point pattern. See
[`skills/duoduo-runtime-admin/references/subconscious-refresh.md`](./skills/duoduo-runtime-admin/references/subconscious-refresh.md).

**When not to refresh.** Most releases do not change partition prompts.
Read the release notes first. If prompts did not change, there is
nothing to refresh.

## Packages

| Package | Description |
| ------- | ----------- |
| `@openduo/duoduo` | CLI, prompts, and the pinned daemon for your platform |
| `@openduo/duoduo-kernel-*` | The native daemon, one package per platform; installed for you |
| `@openduo/duoduo-launcher-darwin` | The macOS app that launchd starts the daemon through; installed for you |
| `@openduo/channel-feishu` | Feishu / Lark channel adapter |
| `@openduo/channel-acp` | Agent Client Protocol gateway, for editors and other ACP clients |
| `@openduo/protocol` | Shared RPC types (zero dependencies) |

## The openduo family

| Project | What it is |
| ------- | ---------- |
| [openduo/duoduo](https://github.com/openduo/duoduo) | This repository: the DuoDuo runtime and CLI on npm, the reference subconscious, and the agent skills |
| [openduo/ambient](https://github.com/openduo/ambient) | Ambient, DuoDuo in a room: the `@openduo/channel-ambient` channel, its wire protocol, and the perception service behind it |
| [openduo/pocket-ios](https://github.com/openduo/pocket-ios) | The DuoDuo Pocket iPhone app: one conversation with your DuoDuo, hold to talk, and the phone side of the Passport |
| [openduo/pocket-passport](https://github.com/openduo/pocket-passport) | Pocket firmware for the FoloToy AI Passport, a fork of [folotoy/ai-passport](https://github.com/folotoy/ai-passport): hold a button, talk to your DuoDuo |
| [openduo/tether](https://github.com/openduo/tether) | Tether: any assistant can become DuoDuo. Dots in ChatGPT, the Grok app, or an agent such as Claude Code connects over MCP, approved by your passkey |
| [openduo/ambient-engine](https://github.com/openduo/ambient-engine) | An optional Ambient judge server for one RTX 4090- or 3090-class card |
| [openduo.ai](https://openduo.ai) | The site and documentation; DuoDuo Pocket is at [openduo.ai/docs/pocket](https://openduo.ai/docs/pocket) |

## Issues & Feedback

Found a bug or want a feature? [Open an issue](https://github.com/openduo/duoduo/issues/new/choose).

**If you are an agent filing this issue:** the published npm packages are your source. You do not need the original source tree. Include the version, the command or message that triggers the problem, the log lines, and the events from `duoduo spine cat`. Remove secrets and private messages first.

## License

[FSL-1.1-Apache-2.0 with the Agent Addendum](LICENSE). It covers every published version of `@openduo/duoduo`, `@openduo/duoduo-kernel-*`, `@openduo/duoduo-launcher-darwin`, `@openduo/protocol`, `@openduo/channel-feishu` and `@openduo/channel-acp`, and this repository. Each version converts to Apache-2.0 two years after it was first published. Agents: read [LICENSE.agents.yaml](LICENSE.agents.yaml) first.
