---
name: duoduo-admin
description: "Explain and manage a host-mode duoduo installation after onboarding. Use when the user asks how duoduo works, how stdio/daemon/channel/session fit together, where duoduo stores config and state, how to inspect current setup, how to upgrade duoduo itself, look at or control duoduo from a terminal (`duoduo console`), where something lives on disk (kernel_dir, runtime_dir, .env, descriptor.md), how to archive or recover a specific session (`duoduo session archive`, sessions-archive directory, restoring an archived session), or for broad 'configure duoduo' / 'fix my duoduo' requests that haven't narrowed to a specific channel or runtime setting yet. Also trigger for Chinese: 帮我理解 duoduo, duoduo 是怎么工作的, 看看我现在的 duoduo 配置, 帮我管理 duoduo, 在终端里看多多, 升级 duoduo, 升级要注意什么, duoduo 哪个路径存什么, 归档 session, 删掉 session, 恢复归档 session."
---

# Duoduo Admin

Use this skill as the host-mode entrypoint for users who do not yet have a clear
mental model of duoduo.

## Start With Discovery

1. Confirm the daemon is up with `duoduo daemon status`.
2. Read `duoduo daemon config` before making persistent changes. Treat that
   output as the source of truth for paths and active settings.
3. If the daemon is down, start there. If the machine is not onboarded yet,
   explain that the user must finish `duoduo` onboarding first.
4. If the user says something is broken, first decide whether it is local
   misconfiguration, operator error, channel/plugin setup error, or a likely
   duoduo product bug.

## Explain Duoduo In Host-Mode Terms

Keep the explanation concrete and filesystem-first.

- `stdio` is the default direct operator surface after onboarding.
- `duoduo console` (0.10+) is a second terminal surface: switch between and
  watch sessions, send them notes, read jobs, history and usage. When the user
  wants to look at, talk to or control duoduo from a terminal, read
  [references/console.md](references/console.md).
- `duoduo daemon ...` manages the long-lived runtime process.
- `duoduo channel ...` manages installable external channel plugins.
- `~/.config/duoduo/.env` is the persistent host-mode settings file.
- `kernel/config/<kind>.md` stores per-channel-kind defaults and kind prompts.
- `var/channels/<channel_id>/descriptor.md` stores per-channel-instance
  overrides and instance prompts.
- macOS uses launchd. Other hosts start a detached process. A package update
  takes effect when the daemon restarts. For a native distribution or a
  separately selected executable, check the [host selection rules](references/host-mode-map.md#optional-native-daemon)
  before upgrading or restarting.
- Re-opening `duoduo` from the same real workspace path re-attaches the same
  stdio session key instead of creating a brand-new conversation surface.

Read [references/host-mode-map.md](references/host-mode-map.md) when the user
needs a fuller explanation of how these surfaces fit together.

## Upgrade And Restart

"Is there an update?" → check both:

```bash
duoduo --version
npm view @openduo/duoduo version
```

If `duoduo --version` exits with a daemon WebSocket error instead of printing
a version, the answer is yes: that failure is a bug in every build up to and
including v0.8.1, and upgrading fixes it. Take the installed version from
`duoduo daemon status` meanwhile — it reports the same number and does not go
through the path that fails.

Standard upgrade path (works for minor bumps within the same major):

```bash
npm install -g @openduo/duoduo@latest
duoduo daemon restart -r "upgraded @openduo/duoduo to <version>"
```

Newer builds collapse both steps into one command that also installs
into the prefix owning the running binary (which a bare
`npm install -g` may not), supplies the restart reason itself, and
health-checks the new daemon:

```bash
duoduo upgrade [version] [--wake <session-or-alias>]
```

Check availability from the CLI itself rather than from a version
number — `duoduo --help` lists `--wake` on the upgrade line exactly
when this behavior is present. Older builds have a `duoduo upgrade`
that takes only a version and does none of the above; on those, use
the two-command form.

The restart matters because the daemon is a detached background
process — installing a newer CLI package does not hot-swap it.

**These skills are not part of the upgrade.** They ship from the GitHub
repo, not the npm package, so both upgrade paths leave them untouched
and you are left operating a new CLI from old instructions. Whenever the
version changes, offer to refresh them:

```bash
npx -y skills add https://github.com/openduo/duoduo --global --all
```

Offer — do not do it silently. See
[references/upgrade-playbook.md](references/upgrade-playbook.md) for the
non-interactive/SSH caveats.

The `-r` reason is delivered to every session woken after the restart.
Without it, a session whose turn the restart cut off has no way to know
why its conversation stopped mid-sentence, and will typically conclude a
person interrupted it. If a session was waiting on an answer, add
`--wake <session-or-alias>` (repeatable) — it will not resume on its own.
This holds even when the caller is a session inside the daemon being
restarted: the wake is carried by the restart itself, so it survives
the caller's own process dying with the old daemon.

### Crossing major boundaries (including v0.5)

When the upgrade crosses a behavioral boundary (v0.5 added Feishu
main-session semantics and a new trust model for DMs), follow the
full playbook instead of the one-liner above:

Read [references/upgrade-playbook.md](references/upgrade-playbook.md).

To collect the facts the playbook branches on, run the preflight:

```bash
bash scripts/v05-upgrade-preflight.sh
```

The script outputs markdown listing the installed version, daemon
status, channel inventory, Feishu env keys, and descriptor shapes,
then recommends one of Branch B / C / D. It is an **accelerator,
not a required path**: if the script fails to run or the environment
is unusual, the playbook's Step 1 fallback enumerates every probe
the script performs as an individual command so the agent can
reproduce it by hand.

## Automation surfaces you should know about

These surfaces matter when agents and automation talk to duoduo;
bare `duoduo` interactive use works without any of them.

- **`duoduo onboard`**: dedicated subcommand that runs the wizard
  and exits (never drops into the chat REPL). This is the correct
  entrypoint for any automation or agent call. In non-TTY contexts
  it reads its answers from env vars (at minimum
  `ALADUO_CLAUDE_AUTH_SOURCE`) instead of prompting. If those are missing, it exits with code 2 and prints
  the full env-var recipe on stderr — forward that recipe to the
  caller rather than guessing.
  On native builds, interactive setup warns if Claude Code is unavailable.
  The wizard can finish. Check `CLAUDE_CODE_EXECUTABLE` or restore the
  optional Claude platform package before using Claude sessions.
- **`DUODUO_NODE_BIN` env**: when set, the `duoduo` bash wrapper
  uses that absolute path instead of resolving `node` via PATH.
  Use this when a caller environment resets PATH (`bash -lc` in
  agent spawn, GUI managers shipping a private Node runtime, etc.).
  See openduo/duoduo#50 for the full rationale.
- **User-visible drain errors**: when the daemon's internal SDK
  turn fails (most commonly: third-party compatible endpoints that
  don't accept Claude Code's current wire schema), the user
  sees a text reply prefixed with `[duoduo:drain-error]` instead
  of silence. The message carries the original error and suggests
  `DISABLE_ADAPTIVE=1 DISABLE_THINKING=1 DISABLE_INTERLEAVED_THINKING=1 MAX_THINKING_TOKENS=0`
  in `~/.config/duoduo/.env` as the common workaround.
- **`duoduo session archive <session_key>`** moves a session directory,
  ingress snapshots and matching outbox records to `var/<kind>-archive/`.
  Nothing is deleted. The chat keeps its settings, and its next message
  starts a new session (before 0.10.0 the settings were archived too).
  If a previous archive exists, check the timestamped entries before
  restoring; if the session has started over since, move its new directory
  aside first.
  It refuses the main session (`main`: use `/clear`, or give the role to
  another session first) and one that is running a turn or has unread input
  (`active`: let queued work finish, or `/cancel` a turn you intend to stop).
  If the native daemon reports that a link target would change, keep
  the original session in place. Check the session directory, its
  `state.json` and the archive location for links that depend on a path
  the archive would move.
  Native housekeeping runs on the regular cadence, first after a full
  interval (37 minutes by default). It keeps the live outbox records and
  replay log while a session link or the sessions directory link is broken.
  To keep the session, restore the target and leave the link in place.
  If the live name is gone and an archive exists, the next sweep can
  delete sent and failed records and the replay log. Older TypeScript
  daemons can do this even while a broken link remains. Both keep
  pending replies.
  Use this command to retire a stale dashboard session or to start one
  session afresh without touching the rest of the runtime. The
  `reset-feishu-session.sh` script in `duoduo-channel-admin` drives
  this CLI; read that script as a worked example if you need to
  batch-archive per channel.
- **Runtime selection**: Claude, Codex, Grok, Agy, and Pi are peer
  runtimes. Claude is the default when no runtime is declared; a
  declared runtime duoduo does not know is refused. For Codex, Grok,
  Agy and Pi, check that the daemon can find the user's chosen CLI.
  A failed check never routes the turn to Claude. See "Adding a runtime
  to this host" in `duoduo-runtime-admin`. Pi is listed only when
  `pi --version` succeeds at startup. Each Pi session needs a model
  selected as `provider/modelId` in runtime settings, `/model`, job
  frontmatter, or partition frontmatter. Use `ALADUO_DEFAULT_RUNTIME=codex`, `=grok`, `=agy`, or `=pi`
  only for an intentional global default change. A session is bound
  to the runtime that owns its conversation: changing only the runtime
  refuses the session's next turn. Switch with `/clear` first, then
  the runtime change — see "Switching a session's runtime" in
  `duoduo-runtime-admin`.
- **Stdio output buffering**: the terminal UI buffers assistant text
  more cleanly so status/tool rendering does not interleave as visibly
  with assistant prose. Treat this as a UX fix, not a protocol change.

## Find Problems And Escalate

When the user is reporting a bug or unexpected behavior:

1. Reproduce or at least restate the exact symptom.
2. Inspect the live state with the smallest useful commands, usually
   `duoduo daemon status`, `duoduo daemon config`, `duoduo daemon logs`, and
   any relevant `duoduo channel ... status/logs`.
3. Separate local setup mistakes from probable product defects.
4. If it looks like a duoduo bug or docs gap, prepare a public-safe issue
   summary for `openduo/duoduo`.

Read [references/issue-reporting.md](references/issue-reporting.md) when the
user wants to file an issue or asks you to prepare one.

## Route The Request

- Channel installation, channel lifecycle, Feishu setup, or channel
  prompt/workspace changes:
  read [../duoduo-channel-admin/SKILL.md](../duoduo-channel-admin/SKILL.md)
  and let that workflow own the implementation.
- Runtime flags such as Codex, debug logs, telemetry, cadence, or daemon
  diagnostics:
  read [../duoduo-runtime-admin/SKILL.md](../duoduo-runtime-admin/SKILL.md)
  and let that workflow own the implementation.
- Confirmed bug report or docs gap that should be escalated publicly:
  use [references/issue-reporting.md](references/issue-reporting.md).
- Mixed or vague requests:
  explain the mechanism first, then move into the smallest concrete change.

## Operating Rules

- Prefer live inspection over defaults. Use the actual daemon config, actual
  files, and actual channel list before claiming how the system is set up.
- After editing `~/.config/duoduo/.env`, tell the user to run
  `duoduo daemon restart -r "changed <setting>"` unless they explicitly asked
  for an edit-only change. Never suggest a bare `restart` — the reason is what
  tells the interrupted sessions what happened to them.
- When the user asks to "understand duoduo", answer in terms of files,
  commands, and lifecycle rather than abstract architecture jargon.
- Do not pretend a raw Git repository can be installed as a channel plugin.
  Duoduo's channel installer accepts npm package specs (no flag) or local
  `.tgz` tarballs (which require the explicit `--from-path` flag).
