# Grok Runtime

Contents:

- [Prerequisites: grok installed, signed in](#prerequisites-grok-installed-signed-in)
- [Host-Mode Availability](#host-mode-availability)
- [Runtime Selection](#runtime-selection)
- [duoduo tools and what duoduo refuses](#duoduo-tools-and-what-duoduo-refuses)
- [Turns have no time limit](#turns-have-no-time-limit)
- [ManageJob](#managejob)
- [Known gaps to tell the owner](#known-gaps-to-tell-the-owner)
- [Caveats](#caveats)

Use this reference before enabling or explaining Grok support.

## Prerequisites: grok installed, signed in

- `grok` CLI installed and on the daemon's `PATH`.
- `grok login` completed on this machine, by the owner in their own terminal.

Check the install:

```bash
grok --version     # must answer; any version number works
```

xAI ships two release channels with different numbering (one prints 2.x,
the public one prints 1.0.x). Both work. Do not read the version number as
a support signal, and do not ask the owner to switch channels.

The daemon treats grok as available when `grok --version` answers within
5 s. It does **not** probe the login, and neither should you: `grok models`
prints its auth header from the state it holds before refreshing, so on a
logged-in host whose access token has just expired it reports "You are not
authenticated." and still exits 0. duoduo learns the login state from the
first real session, the same way it does for Claude.

## Host-Mode Availability

Grok is auto-detected. There is no `ALADUO_GROK_ENABLED` env var. If
`grok` is on the daemon's `PATH`, the daemon exposes Grok as an available
runtime. Otherwise Grok is hidden from runtime choices. A host that has the
CLI but no login still advertises grok; the auth error arrives when a grok
session actually starts.

Do **not** set `GROK_HOME`. Do **not** inject `XAI_API_KEY`. duoduo
reuses the host user's `~/.grok`.

The daemon probes at boot. After installing grok while the daemon is
running, restart it:

```bash
duoduo daemon restart -r "grok installed — re-probing runtimes"
```

**`grok update` and `grok login` need no restart** — only a grok installed
after the daemon started does.

## Runtime Selection

duoduo picks a runtime by specificity:

1. Actor-level declaration, such as a channel descriptor, job frontmatter, or
   partition frontmatter.
2. Channel-kind default in `kernel/config/<kind>.md`.
3. Global default: `ALADUO_DEFAULT_RUNTIME` (`claude`, `codex`, `grok`,
   `agy`, or `pi`).
4. Conservative fallback: `claude`.

Use `ALADUO_DEFAULT_RUNTIME=grok` only when the operator wants all actors
without a more-specific declaration to prefer Grok.

**Grok has no silent Claude fallback.** An explicit `runtime: grok` (or a
grok global default) that cannot be served is a hard failure at drain
time. No runtime silently substitutes Claude.

## duoduo tools and what duoduo refuses

duoduo hands each grok session its tools itself, over the daemon's local
socket, as one MCP server named `aladuo` that carries every duoduo tool,
`ManageJob` included. Nothing to configure: do not add duoduo to grok's MCP
settings. The model sees them as `aladuo__<Tool>`.

duoduo owns scheduling and goals, so grok's own versions are refused before
they run. The model reads the refusal and is pointed at the duoduo way:

| grok tool | channel and job sessions | subconscious partitions | duoduo way |
| --- | --- | --- | --- |
| goals (`CreateGoal`, `UpdateGoal`) | refused | refused | a job, through `ManageJob` |
| subagents | allowed | refused | do the work in the turn |
| the tether relay's tools | refused | refused | duoduo's own tools; the relay is for assistants outside duoduo |
| `Skip` called by a subagent | refused | — | the subagent returns its result to the session |

A subagent's text does not join the session's reply, and its tool calls do
not reach `duoduo spine` or the usage counts.

## Turns have no time limit

duoduo sets no timeout on a grok request or turn: a turn over an hour is
ordinary for long work. End a stuck channel turn with `/cancel`, a stuck job
run with `duoduo job interrupt <id> -r "<reason>"`.

## ManageJob

- `runtime: grok` is a valid create parameter when Grok is available.
- System sessions always run on claude, whatever the default runtime says.
- `prompt_mode` applies to **claude, grok and pi** (`append` default, or
  `override`). Combining `prompt_mode` with `runtime: codex` is rejected;
  `override` with `runtime: agy` is rejected.

## Known gaps to tell the owner

- **The refusal check fails open.** grok asks duoduo before each tool call;
  if the answer is late or unreadable, grok runs the call.
- **Background work inside a turn remains.** Subagents can run in the
  background, and the shell can background a command. Both may outlive the
  turn; recurring work belongs in a job.
- **The tether relay is recognised by its server name.** A relay the owner
  registered with grok under another name is not refused.
- **Host scope is inherited**, as on Claude: MCP servers configured for grok
  or synced from the owner's grok account, and the owner's global grok hooks
  in `~/.grok`, apply inside duoduo's grok sessions.
- **Effort is not confirmed by grok.** A stored level grok does not take does
  not stop the session: the turn runs at grok's level, and the session is told
  once.

## Caveats

- **Telemetry and updates.** duoduo starts every grok process with grok's
  telemetry, trace upload and feedback switched off. It does not turn off
  grok's auto-update and never writes the owner's global grok config. Data settings on the owner's grok
  account have no per-process switch; they are the owner's to set with the
  vendor.
- Append-mode rules are folded in only when a grok session is created.
  Editing a kind prompt does not hot-update a live append session.
- Do not symlink `AGENTS.md` onto a grok session the way Codex does —
  Grok already reads cwd `CLAUDE.md`.
- Host `~/.grok` is shared with the grok TUI. A TUI `/resume` may list
  duoduo's grok sessions.
- Idle auto-compact uses the same two knobs as Claude
  (`auto_compact_idle_minutes` + `auto_compact_min_context_tokens`)
  and stays OFF until both are set. Codex remains excluded.
  Grok `/compact` does not return token counts, so the fuse never
  self-calibrates on a grok-only session: it skips only when a floor
  already exists. A threshold below the real floor costs one no-gain
  compact per activity cycle, not a 60s loop. Do not treat the first
  grok idle-compact as a calibration measurement.
