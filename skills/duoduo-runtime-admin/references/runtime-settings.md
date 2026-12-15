# Runtime Settings

Contents:

- [Primary Inspection Commands](#primary-inspection-commands)
- [Persistent File](#persistent-file)
- [Common Keys](#common-keys)
- [Experimental Flags (default OFF — opt in per host)](#experimental-flags-default-off--opt-in-per-host)
- [Practical Rules](#practical-rules)

Use this reference when editing persistent host-mode settings.

## Primary Inspection Commands

```bash
duoduo daemon status
duoduo daemon config
duoduo daemon logs          # tails the last N lines by default
duoduo daemon logs --lines 500   # show more
```

`duoduo daemon logs` shows the **tail** by default (like `tail` / `docker
logs`), so it stays readable when run via Bash; pass `--lines N` for more.
There is no `--all` (removed in 0.9.1). Under launchd it reads the daemon's
launchd stderr log, which is never rotated; read a larger window with
`--lines` rather than opening the whole file.

To check whether the installed CLI is behind npm:

```bash
duoduo --version
npm view @openduo/duoduo version
```

## Persistent File

```bash
~/.config/duoduo/.env
```

This file is the persistent host-mode env surface. Changes here usually require:

```bash
duoduo daemon restart -r "changed <setting> in .env"
```

The restart is not optional when the change targets daemon env-backed behavior:
the host daemon is already running in the background and does not hot-reload its
binary or env from your shell.

## Common Keys

- `ALADUO_LOG_LEVEL`
- `ALADUO_LOG_RUNNER_THOUGHT_CHUNKS`
- `ALADUO_LOG_SESSION_LIFECYCLE`
- `ALADUO_TELEMETRY_ENABLED`
- `ALADUO_LOG_RUNNER_TOOL_EVENTS`: off by default. When off, the daemon log does
  not carry a line per `tool_use` / `tool_result`. **This is not a loss of the
  record** — the Spine already stores both as `agent.tool_use` /
  `agent.tool_result` with more detail than the log line had (the tool input and
  the result summary). Read them with `duoduo spine cat` / `duoduo spine show`,
  which also folds each call and its result into one entry. Turn the flag on only
  to see `ephemeral` tool calls, which are the one shape the Spine skips.
- Per-drain timings are persisted in the usage ledger and read with the
  `usage.get` RPC (`perf` block). The `ALADUO_LOG_LATENCY_STAGES` stage log
  lines were removed in 0.9.1; a leftover value has no effect.
- `ALADUO_CADENCE_INTERVAL_MS`
- `ALADUO_NOTIFY_UNCONSUMED_HOURS` (0.8.2+): default `1`, `0` disables. A
  `Notify` / `duoduo session notify` into a channel session nobody has taken
  output from for this long, while replies sit unread, is refused with
  `no_consumer` instead of waking the session (`--force` overrides on the CLI;
  restart/upgrade `--wake` always force). Shown in `duoduo daemon config`
  under `transfer`.
- `ALADUO_SPINE_INDEX_RETENTION_DAYS`: positive integer, default `7`. At daemon
  boot, the derived by-id index drops rows older than `today UTC - N`; the Spine
  WAL partitions are untouched. A larger value keeps more bare-id lookups in
  memory. A smaller value makes older runtime lookups scan from their known date
  and makes more old bare-id `duoduo spine show` calls fall back to a full scan.
  `--date` narrows that scan. Verify the
  effective cutoff in the boot log's `spine by-id index retention` line.
- `ALADUO_DEFAULT_RUNTIME` (`claude`, `codex`, `grok`, `agy`, or `pi`): global fallback
  for actors without a more-specific runtime declaration. Absent or empty
  means `claude`. Any other value, `void` included, stops the daemon at boot
  with a sentence naming it (before v0.8.4 it fell back to `claude` silently). Use a channel kind
  descriptor when only one surface should change. `codex`, `grok` or `agy`
  here is a hard failure (the turn is refused) if the CLI is missing or does
  not answer `--version` — none falls back to Claude; a CLI that is not signed
  in fails its first turn with its own authentication error. Changing this key does not move
  existing sessions: a session bound to another runtime refuses its next turn
  until it is `/clear`ed or the key is reverted (see SKILL.md, "Switching a
  session's runtime").
  `pi` never lacks an install (it ships inside duoduo), but a pi session with
  no model pointer is the same hard-failure posture: an actionable error,
  never a silent Claude run. See [pi-runtime.md](pi-runtime.md).
- `ALADUO_CODEX_SANDBOX` (codex is auto-detected from v0.5; there is
  no enable flag. See [codex-runtime.md](codex-runtime.md).)
- `CLAUDE_CODE_EXECUTABLE` selects the Claude Code executable. Prefer an
  absolute path. Restart the daemon after editing this value. A broken
  override stops selection, even when another copy is installed.

### Claude Code on native daemon builds

The local sign-in check and new Claude processes use the Claude Code
binary supplied by the native kernel's optional platform dependency.
A global installation or a copy in `~/.local/bin` does not change this
selection. A compatible patch update can change the packaged binary.

To use another installation, set `CLAUDE_CODE_EXECUTABLE`. A bare
command name uses the service's PATH. If the override is invalid,
correct it or remove it to restore the packaged default.

The daemon can have a different PATH from an interactive shell. Choosing
a program does not verify its login or CLI compatibility. An authentication
error does not trigger a second attempt with another executable. Let the
owner sign in through Claude Code or use their configured API provider.
Never ask for a token in chat.

Interactive setup warns when it cannot find the program, even with an API
endpoint already configured. You can finish setup. A Claude session still
needs the executable. Changing credentials cannot repair a missing program.

If no program resolves, repair the selection or restore the optional
dependency and resend the refused message. The daemon keeps the conversation
and does not execute the refused message later. Project MCP servers in
`.mcp.json` follow Claude Code's own settings and trust rules.

### Transport keys (v0.7.0 and later)

From v0.7.0 the daemon serves its full interface on an owner-only unix
socket and keeps `127.0.0.1:20233` as a read-only surface for the
dashboard. Local clients need no configuration — the socket is the
default.

- `ALADUO_PORT`: the **read-only** TCP port (default `20233`). Always
  loopback; it cannot be moved off it.
- `ALADUO_DAEMON_SOCKET`: absolute path override for the socket. Rarely
  needed. Note the OS caps a socket path at ~100 characters, and the
  daemon refuses to start rather than truncate.
- `ALADUO_DAEMON_HOST` + `ALADUO_REMOTE_PORT` + `ALADUO_DAEMON_TOKEN`:
  the **opt-in remote listener**, which carries the full interface and
  requires the token on every request. All three must be present or it
  does not start; the remote port must differ from the read-only port.
  Generate the token with `duoduo daemon token new` — it prints once to
  stdout and is stored with owner-only permissions. To rotate it, run
  `duoduo daemon token new --force`, then `duoduo daemon restart -r
  "<why>"`; from v0.8.10 the restart always takes the `.env` value, and
  the old token stops working. **Before v0.7.0
  `ALADUO_DAEMON_HOST` chose where the main port bound, and a
  non-loopback value published an unauthenticated interface. That
  configuration now fails closed.**
- Remote *clients* set `ALADUO_DAEMON_URL` to the remote listener's
  address plus their own `ALADUO_DAEMON_TOKEN`.

All of these need a daemon restart to take effect.

## Experimental Flags (default OFF — opt in per host)

These gate not-yet-default capabilities. All default OFF; set them in
`~/.config/duoduo/.env` only when you intend to run the experiment. They are
**not** standard tuning knobs.

- The Feishu card footer and the Feishu process card are not flags. The
  footer is always on; the process card is chosen per channel by
  `feishu.process_card` in the channel config (see the channel-admin skill's
  `references/feishu.md`).
- `ALADUO_EXP_MEMORY_CHECK`: run the mechanical memory lint (board/entity/node
  measure + orphan/island notify) as a pre-step on every cadence tick. It only
  ever writes slug-named `.pending` notes into partition inboxes — reversible,
  no data loss.
- `ALADUO_EXP_MEMORY_FORGET`: **destructive.** Lets the lint remove memory
  node files that are board-unreachable, ≥48h old, and have zero inbound
  links — only those git already tracks; an untracked one stays on disk until
  committed. The lint makes no commit: the `memory-committer` partition
  commits the removal. A removed node is recoverable from the kernel git
  history at its last committed version (memory is a subdir of the kernel
  git repo). Depends on `ALADUO_EXP_MEMORY_CHECK` also being on.

The `duoduo memory` CLI subcommand gives operators and subconscious
partitions direct access to the same lint primitives: `check` posts
signals to partition inboxes on demand, individual `board-lint` /
`entity-lint` / `node-lint` subcommands inspect one area at a time,
and `reclaim` handles the destructive orphan-deletion lifecycle
(requires `--tag`; supports `--dry-run`). See
[memory-cli.md](memory-cli.md) for the full command reference.

> **Version coupling — refresh the subconscious before enabling the MEMORY
> flags.** The lint emits `.pending` notes whose format is parsed by the
> subconscious partition prompts (gradient-distiller / intuition-weaver /
> pattern-tracker). They are
> version-coupled: an older partition set will mis-parse or ignore a newer
> lint's signals. Before turning on `ALADUO_EXP_MEMORY_CHECK` /
> `ALADUO_EXP_MEMORY_FORGET`, refresh this host's subconscious partitions to
> the matching duoduo tag (see the subconscious-refresh reference under this
> skill).

Confirm any of these landed with `duoduo daemon status`, which now reports the
`memory_check` flag state (and cadence / subconscious progress) — the reliable
check, since the host daemon's env is not visible via `ps`.

## Practical Rules

- Use `duoduo daemon config` to confirm the current effective values.
- Use daemon restart after changing env-backed runtime settings.
- Use daemon restart after updating `@openduo/duoduo` itself with npm.
- Use channel restarts separately when only plugin process env changed.
