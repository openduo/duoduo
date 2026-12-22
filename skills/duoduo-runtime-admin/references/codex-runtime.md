# Codex Runtime

Contents:

- [Prerequisites](#prerequisites)
- [Host-Mode Availability](#host-mode-availability)
- [Runtime Selection](#runtime-selection)
- [Scope](#scope)
- [Tool-Surface Trim (recommended for duoduo hosts)](#tool-surface-trim-recommended-for-duoduo-hosts)
- [A codex session keeps the tool list it started with](#a-codex-session-keeps-the-tool-list-it-started-with)
- [Caveats](#caveats)

Use this reference before enabling or explaining Codex support.

## Prerequisites

- `codex` CLI installed and on `PATH`
- `codex` authenticated on this machine

Useful checks:

```bash
codex --version        # what the daemon probes: binary present
codex login status     # what turns need: an authenticated CLI
```

If `codex login status` reports no login, run `codex login`; no daemon
restart is needed.

## Host-Mode Availability

Codex is **auto-detected**. There is no `ALADUO_CODEX_ENABLED` env
var. If the `codex` binary is on `PATH` (`codex --version` succeeds), the
daemon exposes Codex as an available runtime alongside Claude. Otherwise
Codex is hidden from runtime choices. Login is not probed: an install
that is not signed in shows codex's own auth error on the first turn.

**Codex has no silent Claude fallback.** A session or job configured for
codex while codex is unavailable (CLI missing) has its
turn refused with the reason named — the same posture as grok, agy and pi. It
never runs on Claude instead.

Optional persistent key:

- `ALADUO_CODEX_SANDBOX=workspace-write` (or `read-only` /
  `danger-full-access`) — sandbox mode for codex-runtime jobs.

A failed probe is not cached: after the user installs codex, sending the
message again is enough — no daemon restart for message routing. The
runtime lists offered by channel setup cards and ManageJob still come from
the daemon's boot probe; to make codex appear there, restart:

```bash
duoduo daemon restart -r "codex installed — re-probing runtimes"
```

`codex login` needs no restart. If a codex turn fails with an
authentication error, run `codex login status` to check the CLI side.

## Runtime Selection

Duoduo picks a runtime by specificity:

1. Actor-level declaration, such as a channel descriptor, job frontmatter, or
   partition frontmatter.
2. Channel-kind default in `kernel/config/<kind>.md`.
3. Global default: `ALADUO_DEFAULT_RUNTIME` (`claude`, `codex`, `grok`, `agy`, or `pi`).
4. Conservative fallback: `claude`.

Use `ALADUO_DEFAULT_RUNTIME=codex` only when the operator wants all actors
without a more-specific declaration to prefer Codex. For one channel kind,
edit that kind descriptor instead; for one channel instance, edit or re-run the
channel setup flow for that instance.

## Scope

Codex is now a peer runtime for channel sessions, jobs, and eligible background
partitions. Claude remains the default when no runtime is declared and the
safer recommendation when the user has not explicitly asked to route work to
Codex.

A session is bound to the runtime that owns its conversation. Changing only
the `runtime` value does not move an existing session to Codex — its next
turn is refused. To switch a live channel session, `/clear` it first, then
change the runtime; see "Switching a session's runtime" in this skill's
SKILL.md.

## Tool-Surface Trim (recommended for duoduo hosts)

A default `~/.codex/config.toml` exposes the full apps connector catalog to
every codex session (~200 tools: Adobe/Canva/Figma/Gmail/quotes/weather …)
whenever auth looks like the ChatGPT backend, plus interactive-only tools.
duoduo sessions never use those. Recommended entries:

```toml
[features]
apps = false          # removes the codex_apps connector catalog
goals = false         # goal auto-continuation fights mailbox-driven turns

[tools]
experimental_request_user_input = { enabled = false }
```

Optionally disable user-level MCP servers duoduo sessions do not need
(`openaiDeveloperDocs`, the ChatGPT.app `node_repl`) with `enabled = false`.
Keep per owner preference: collaboration tools (`spawn_agent` & co.),
`image_gen`, `view_image`, web search, `update_plan`.

Feature gates are session-static: existing threads keep their tool surface
until the next fork/cold resume, so follow config edits with
`duoduo daemon restart -r "..."` for an immediate cutover. duoduo's codex
app-server shares `~/.codex` with manual `codex` use on the same host — the
trim applies to both.

## A codex session keeps the tool list it started with

The same staleness applies to duoduo's own tools, and it bites after an
upgrade: a codex thread caches the tool table it was given at thread start, so
a duoduo release that renames a tool or drops an action is invisible to a
session already running. That session keeps calling the old name and the
daemon answers with an error naming the verb that replaced it — the model has
no way to discover the new surface on its own.

Tell the owner of each live codex session to run `/reset` after such an
upgrade. A daemon restart is not enough — the cached list belongs to the
thread, not to the daemon. Say what it costs before they run it: `/reset`
starts that session on a fresh thread, so its conversation history goes with
the stale tool list. Claude sessions are handed their tool list on every turn
and need nothing; a Pi session picks the change up when its worker is next
rebuilt.

## Caveats

- Codex project trust is local to the machine. Multi-host deployments need
  `codex login` and project trust on each host that will run Codex work.
- `workspace-write` sandbox blocks network access, including localhost. Use
  `ALADUO_CODEX_SANDBOX=danger-full-access` only when the user explicitly needs
  networked commands from Codex.
  `duoduo channel feishu send` and `ask` need this too: the default sandbox
  does not let them reach the Feishu channel.
- Codex has no per-tool allow/deny lists like Claude's `allowedTools`; duoduo's
  per-tool restrictions are ignored on the codex runtime. The built-in surface
  can only be trimmed per family via the `~/.codex/config.toml` gates above,
  which are hard config, not instructions. duoduo-side MCP tools stay governed
  by the duoduo allowlist either way.
