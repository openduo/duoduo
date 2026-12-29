# Session CLI (`duoduo session …`)

Contents:

- [`list`](#list)
- [`alias`](#alias)
- [`notify`](#notify)
- [`wake`](#wake)
- [`compact`, `model`, `effort`](#compact-model-effort)
- [`archive`](#archive)

Every verb takes `--json`. Exit codes: `0` done, `2` refused or wrong usage,
`1` error. Commands that change something use the local socket, so they run
only on the daemon's host. `duoduo session config` is covered in
[model-defaults.md](model-defaults.md),
[model-context-profiles.md](model-context-profiles.md) and
[idle-compaction.md](idle-compaction.md).

Where a target is accepted, it is a session key **or** an alias. Prefer the
alias: a job's key changes when its schedule or workspace is edited, and the
session under the old key can stay behind and still accept a delivery the job
never sees. An archived session refuses delivery.

## `list`

```text
duoduo session list [--kind <channel|job|meta|subconscious|system>] [--named] [--all] [--json]
```

- An unnamed session shows `—`.
- Orphan job sessions are hidden: their job was archived, or its schedule or
  workspace changed. `--all` shows them as `job (orphan)`.
- The `MAIN` column appears when a session holds the main role:
  [main-session.md](main-session.md).

## `alias`

```text
duoduo session alias <session_key> "<name>"    set
duoduo session alias <session_key> --clear     unset
duoduo session alias <session_key>             show
```

A session cannot be named before it has run once. The name `main` is reserved:
[main-session.md](main-session.md).

## `notify`

```text
duoduo session notify <target> -m "<message>" [--source <label>] [--force]
```

Delivers now and gives the session a turn. The text arrives as a notification
with a source label, not as a user message, and the session decides what to do
with it. Run inside a session, the command sends as that session and `--source`
is unused.

`main` always means the main session, never a job with that name.

| refused (exit 2) | meaning |
| --- | --- |
| `forbidden_kind` | only `channel` and `job` sessions can be notified |
| `no_consumer` | nobody has taken this channel session's output for `ALADUO_NOTIFY_UNCONSUMED_HOURS` (default 1, `0` disables) while replies sit unread. Nothing was delivered. The reply names sessions that do have a reader. `--force` delivers anyway. Jobs are never refused for this |
| `ambiguous` | several sessions have this alias; candidates are listed |
| `not_found` | no such session, or no main session (two holders give `ambiguous`) |

- `daemon restart --wake` and `upgrade --wake` always force. The in-session
  `Notify` tool gets the same refusals and has no force. When it re-targets, the
  new message should say which session it was meant for.
- A `no_consumer` refusal is logged as a `route.deliver` event
  (`duoduo spine cat --type route.deliver`).
- A notification labelled `<room> · <device>` came from an ambient device with
  the `notify` scope. Revoke it there: `duoduo-ambient`,
  `references/devices.md`.
- The `Notify` tool of a channel session can also mail an assistant connected
  through tether: target `tether:<name>`, with `in_reply_to` to answer its mail.
  This wakes nothing; the assistant reads it with `ReadMail`. `ViewSessions`
  lists the connected ones. Jobs cannot mail them. See the `duoduo-tether`
  skill.

## `wake`

```bash
echo "<context>" | duoduo session wake <target> --in <duration>
echo "<context>" | duoduo session wake <target> --at <iso-timestamp-with-zone>
```

Schedules one future turn. Same targets and `forbidden_kind` rule as `notify`.

- The context comes from stdin and must not be empty. It is the only input that
  turn gets, so it must say what to look at and where.
- The command prints a wake id. `duoduo job list` shows pending wakes;
  `duoduo job archive <wake-id>` cancels one.
- A wake survives a daemon restart. If its time passed while the daemon was
  down, it fires on the first scan. It waits for a turn in progress.
- A session schedules its own wake with the `RemindDuoduo` tool.

## `compact`, `model`, `effort`

```text
duoduo session compact <target>
duoduo session model   <target> [<model-id>|reset]
duoduo session effort  <target> [<level>|reset]
```

The terminal form of the chat commands, with the same rules
([slash-commands.md](slash-commands.md)). Useful for a session stuck on a bad
model. Channel sessions only: a job's model comes from its file, a partition's
from its frontmatter.

- `compact` only queues `/compact` for the session's next turn. The result
  appears in that session, not in this command's output.
- `model` and `effort` without a value show the current setting. After a change
  the output says how it applies: `live`; `stored` (next turn);
  `stored_pending_rebuild` (the Claude process restarts first); and on codex
  `pending_model_fork: true` (the next turn forks the thread, history kept).

## `archive`

```text
duoduo session archive <session_key>
```

Moves the session's files to `var/<kind>-archive/`; nothing is deleted. The
chat keeps its workspace, runtime and mention rule, so its next message starts
a new session. The conversation, alias, `/model` and `/effort` go with the old
one. Its reminders are lost if they fall due before the chat has started again.
Jobs it owns keep running.

| refused (exit 2) | do |
| --- | --- |
| `main` | to start over, send `/clear` there. To retire it, move the role first (`duoduo session alias <session_key> main --move`) or clear the alias |
| `active` | a turn is running or input is unread. `/cancel` it first |

To recover, `mv` the archived directory back. If the chat has started a new
session since, move that directory aside first.
