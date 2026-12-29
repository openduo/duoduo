# Codex runtime

Contents:

- [Setup](#setup)
- [Sandbox](#sandbox)
- [Trim the tool list](#trim-the-tool-list)
- [Stale tool lists](#stale-tool-lists)
- [Limits](#limits)

## Setup

Codex must be on the daemon's PATH and signed in on that machine. There is no
enable flag. The daemon checks only `codex --version`; a missing login shows up
as codex's own error on the first turn. `codex login` needs no restart. A newly
installed CLI works from the next message, but appears in setup cards and
ManageJob only after a daemon restart. Each host needs its own login and its
own codex project trust.

Choosing codex for a channel, kind or host, and moving a live session to it:
"Runtime Selection" in [SKILL.md](../SKILL.md#runtime-selection).

## Sandbox

`ALADUO_CODEX_SANDBOX` in `.env` applies to every codex session, job and
partition: `workspace-write` (default), `read-only` or `danger-full-access`.

`workspace-write` blocks the network, localhost included, so
`duoduo channel feishu send` and `ask` fail there too. Use
`danger-full-access` only when the owner needs networked commands from codex.

## Trim the tool list

With a ChatGPT login, a default `~/.codex/config.toml` gives every session about
200 app-connector tools, plus tools that need a person at a terminal. duoduo
sessions use none of them:

```toml
[features]
apps = false          # the app-connector catalog
goals = false         # goal auto-continuation conflicts with duoduo's turns

[tools]
experimental_request_user_input = { enabled = false }
```

User-level MCP servers duoduo does not need can be set to `enabled = false`.

- duoduo shares `~/.codex` with the owner's own codex, so the trim applies to
  both. Ask first.
- Existing threads keep their tools until they fork or resume cold. Run
  `duoduo daemon restart -r "…"` to apply the change at once.

## Stale tool lists

A codex thread keeps the duoduo tool list it started with. After an upgrade that
renames or drops a tool, a running session keeps calling the old name and gets
an error naming the replacement. A daemon restart does not help. `/reset` does,
and it also drops the conversation, so tell the owner before they run it.
Claude and pi sessions are not affected this way.

## Limits

- `allowedTools`, `disallowedTools` and `claude.tools` do not restrict or extend
  codex's built-in tools. Only the `config.toml` gates above do. duoduo's own
  tools are still governed by duoduo.
- `prompt_mode` has no effect on codex, and creating a codex job with it is
  refused.
- Idle auto-compaction does not run on codex. `/compact` works.
