# Session CLI (`duoduo session …`)

Contents:

- [Why sessions need names](#why-sessions-need-names)
- [`duoduo session list`](#duoduo-session-list)
- [`duoduo session alias`](#duoduo-session-alias)
- [`duoduo session notify`](#duoduo-session-notify)
- [`duoduo session wake` (new since v0.8.1)](#duoduo-session-wake-new-since-v081)
- [`duoduo session compact`](#duoduo-session-compact)
- [`duoduo session model` / `duoduo session effort`](#duoduo-session-model--duoduo-session-effort)
- [`duoduo session archive`](#duoduo-session-archive)
- [Output discipline (for agents)](#output-discipline-for-agents)

Reference for the session-management subcommands. Load this when the user (or
you, the agent, on the user's behalf) wants to **name a session**, **list /
inspect sessions**, **wake another session by name**, **schedule a future turn
of a session**, **compact a session's context**, or **archive a session**.

All are thin clients over the daemon's `/rpc`. They print **Markdown by
default** (human- and agent-readable) and accept **`--json`** for machine
parsing. Exit codes: `0` success, `2` refused / usage error, `1` hard error.

## Why sessions need names

A session_key is opaque (`lark:oc_…:…`, `job:…`, `stdio:…`). Without a name,
`list` and cross-session orchestration force you to copy keys around. Naming a
session writes a human label so the session is legible in `list`, on the
dashboard, and as a `notify` target. Unnamed sessions are NOT auto-labelled with
their key — they show `—` in `list` so "named vs not-yet-named" is obvious.

## `duoduo session list`

```
duoduo session list [--kind <channel|job|meta|subconscious|system>] [--named] [--all] [--json|--plain]
```

Lists every session the daemon knows. Columns: `ALIAS` (`—` if unnamed),
`SESSION_KEY`, `KIND`, `PLANE`, `LAST_EVENT`.

- `--kind <k>` — only sessions of that kind. `channel` = foreground (Feishu /
  stdio / ACP); `job` = scheduled jobs; `meta`/`subconscious`/`system` = kernel
  plane (you usually don't touch these).
- `--named` — only sessions that have an alias set.
- `--all` (alias `--include-orphans`) — also show **orphan** job sessions.
- `--json` — array of structured rows (use this when parsing in a script).

By default the list **hides orphan job sessions** so it agrees with
`ManageJob(list)`. An orphan is a `job:` session whose owning job is no longer
in the active set — typically a job that was recreated with a changed schedule
or workspace (its session key gets a new hash and the old one lingers), or a job
whose definition was deleted. These linger in the index but aren't live work, so
they're noise in the default view. Pass `--all` to see them; with `--all` an
orphan row is marked `job (orphan)` (and `orphan: true` in `--json`).

When any session holds the main role, the table gains a `MAIN` column:
`main since <ISO time>` on the main session, `main? (ambiguous)` on each
candidate when more than one channel session is aliased `main` (a hint below
the table names the fix). `--json` rows carry `main: "held" | "candidate"` and
`main_since`. See [main-session.md](main-session.md).

This IS the live route table — prefer it over any hand-maintained id↔name map.

## `duoduo session alias`

```
duoduo session alias <session_key> "<name>"     # set a name
duoduo session alias <session_key> --clear       # unset, back to —
duoduo session alias <session_key>               # show current name
```

Sets a human label on a session (stored in the session's `meta.md`). The name is
free text; quote it if it has spaces. A name with YAML-special characters
(`:`, quotes) is stored safely.

Typical use: the user says "name this session X" / "把这个会话叫 X" → resolve
the current session_key (the user's session, or one from `list`) → run
`alias <key> "X"`.

**`main` is reserved** for the main session: setting, moving or clearing it, and who may, is in [main-session.md](main-session.md).

Returns `not_found` (exit 2) if the session_key doesn't exist. Note: a session
that exists but has no `meta.md` yet can't be named until it has run at least
once — `set_alias` failing does NOT remove it from `list`.

## `duoduo session notify`

```
duoduo session notify <target> -m "<message>" [--source <label>] [--force]
```

Wakes a session and delivers a message to it. `<target>` is a **session_key OR a
display-name alias** (so `notify "Journal" -m "…"` works once Journal is named).
`main` always means the main session, resolved at delivery; it is never
matched against a job named `main`, and with no main (or two candidates) the
call is refused.

The message arrives as a **source-tagged notification**, not a user message —
the woken session decides for itself whether to act on it (it will not blindly
execute the text). `--source <label>` tags where the notify came from (defaults
to `session.notify`); use it so the receiver knows the origin (e.g.
`--source ci`).

**Isolation boundary — only `channel` and `job` sessions can be notified.** A
target that resolves to a `meta` / `subconscious` / `system` session is refused
with `forbidden_kind` (exit 2). The subconscious and kernel plane run on their
own cadence and must never receive an externally-injected, unscheduled turn.

**No-consumer refusal (0.8.2+).** A notification into a *channel* session exists
to make a person know. If nobody has taken that session's output for
`ALADUO_NOTIFY_UNCONSUMED_HOURS` (default 1 hour, `0` disables) while replies
sit unread, the delivery is refused with `no_consumer` (exit 2): nothing is
written to the inbox, the session is not woken, and one `route.deliver
REFUSED` line lands in the Spine (`duoduo spine tail`). The refusal text
names the sessions a consumer has taken output from within that window so the
caller can re-target, or says explicitly that none has. `--force` delivers
anyway; `daemon restart --wake` / `upgrade --wake` always force, since a restart
notice cannot pick another target. The in-session `Notify` tool gets the same
refusal and has no force — an agent that can re-target re-targets, and should
open the re-sent message by saying what it is and which session it was meant
for. Job targets are never refused on this ground.

Other refusals (all exit 2, no delivery): `ambiguous` (the alias matches more
than one session — the candidates are listed; re-run with a specific
session_key), `not_found` (no session by that key or name).

**Mail to a connected assistant.** The in-session `Notify` tool of a channel
session also mails a connected assistant (another assistant of the owner,
connected through the tether channel): target `tether:<name>`, plus
`in_reply_to` with a mail id to answer that assistant's mail. It wakes nothing;
the assistant reads it with its `ReadMail` tool. `ViewSessions` lists the
connected assistants. Jobs never mail them. `duoduo session notify` run inside a
session sends as that session, so the assistant can answer it; from a terminal
or script it carries only its `--source` label, which the assistant cannot
answer. Details are in the `duoduo-tether` skill.

Use this to orchestrate across sessions — e.g. a monitoring job that finds
something notifies a longer-lived research session to dig in, or an external
script / webhook (`ssh host 'duoduo session notify "主控台" -m "…"'`) pokes a
live session. It is the programmatic, by-name version of the in-session `Notify`
tool — which takes an alias too, so an agent handing off inside a session and a
script poking one from outside address the target the same way.

**Prefer the alias over the session_key** in both. A session_key is not stable:
a job's key contains a hash of its schedule and workspace, so editing the job
file changes it. The danger is not a key that no longer exists — that is
reported plainly — but a key that still resolves to an **archived** session,
which accepts the delivery and reports success into an inbox nobody drains.
Aliases are checked against live sessions, so a stale one fails loudly instead.

## `duoduo session wake` (new since v0.8.1)

```
echo "<context>" | duoduo session wake <session-key> --in <duration>
echo "<context>" | duoduo session wake <session-key> --at <iso-timestamp>
```

Schedules **one future turn** of that session. `notify` delivers now; `wake`
delivers later. `--in` takes a duration (`90m`, `1d6h`); `--at` takes an ISO
8601 timestamp with an explicit zone.

**The context is read from stdin and must not be empty.** It is the only input
the woken turn receives — write it for a reader who remembers nothing about
why it was scheduled: what to look at, where the evidence lives, what to do if
it is not there.

The target is resolved the same way `notify` resolves one: a **session_key OR a
display-name alias**, and it must already exist — a key nobody owns is refused
as `not_found` rather than accepted and delivered to nobody, and an alias
matching several sessions is refused as ambiguous. **The same isolation
boundary applies:** only `channel` and `job` sessions can be woken, and a
target that resolves to a `meta` / `subconscious` / `system` session is refused
with `forbidden_kind` — the kernel plane runs on its own cadence and takes no
injected turn, scheduled or immediate. The command prints the wake id and the
time it fires; `duoduo job list` shows pending wakes typed `wake`, and
`duoduo job archive <wake-id>` cancels one before it fires.

It fires once, it survives a daemon restart (a wake whose time passed while the
daemon was down fires on the first scan after it comes back), and it does not
interrupt a turn already in progress — it queues behind it. A woken session
decides for itself what to do with the context, including saying nothing.

Agents have the same capability in-session as the `RemindDuoduo` tool, which targets
the caller and needs no key. Use the CLI form to schedule a turn of a session
you are not in — from a script or a watcher on the daemon's own machine.
Scheduling a wake is a mutation, so it goes over the local socket like
`notify` and every `duoduo job` write: there is no remote form of this command,
and the daemon's TCP port serves reads only.

## `duoduo session compact`

```
duoduo session compact <target> [--source <label>] [--json|--plain]
```

Queues a `/compact` for a channel session — shrinks its resident conversation
context the same way the in-chat `/compact` command does. `<target>` is a
**session_key OR a display-name alias**.

**Channel sessions only.** `job` / `system` / `subconscious` targets are refused
— they run a fresh query per drain and hold no resident context to compact.

**Fire-and-forget.** `/compact` is queued and runs on the session's **next
turn**; this call returns no token delta. The compaction acknowledgement
(`📦` / "Nothing to compact") lands in the **target** session's outbox, not in
this command's output. So an agent running `compact` should not expect a
post-compact token count back — it only gets "queued" confirmation.

Use it to pre-empt context bloat on a long-lived channel session (e.g. an owner
DM that has accumulated a large history) without waiting for the session to hit
its own auto-compact threshold.

## `duoduo session model` / `duoduo session effort`

```
duoduo session model  <target> [<model-id>|reset] [--json|--plain]
duoduo session effort <target> [<level>|reset]    [--json|--plain]
```

The CLI form of the in-chat `/model` and `/effort` commands (duoduo 0.8.0+):
set a channel session's model or reasoning effort without entering its chat —
the SSH-friendly way to recover a session stuck on a bad model. `<target>` is
a **session_key OR a display-name alias**.

- No value → show the current view (stored override, runtime, live-query
  state). `reset` → clear the override; the runtime default applies again.
- Effort levels are `low | medium | high | xhigh | max`, rejected up front on a
  typo. Model ids are accepted if they contain no whitespace — validity is
  decided by the runtime on the next turn, exactly like in-chat `/model`.
- The result prints the session manager's answer unchanged: `applied: live`
  (running subprocess updated immediately), `stored` (takes effect on the
  next drain), `stored_pending_rebuild` (a context-profile change forces a
  subprocess rebuild first), and on a codex model set/reset additionally
  `pending_model_fork: true` (the next drain forks the thread to apply it —
  history is preserved).

**Channel sessions only** — anything else is refused as `forbidden_kind`: a
job's model comes from its job file, and a subconscious partition's
model/effort come from its partition frontmatter, so a per-session override
there would report success and never take effect. A target whose archival is
in flight is refused as `archiving`. Every refusal exits 2.

## `duoduo session archive`

```
duoduo session archive <session_key>
```

Moves the session's artifacts into `var/<kind>-archive/` — nothing is deleted.
The chat keeps its settings (workspace, runtime, mention rule), so its next
message starts a new session under them. What goes with the session: the
conversation, its alias, its `/model` and `/effort` choices. Its reminders are
lost when they fall due unless the chat has started over by then; a Notify to it
is `not_found` until then. Jobs it owns keep running.

| Refused (exit 2) | What to do |
| --- | --- |
| `main` | It is the main session. To start over in it, send `/clear` there. To retire it, make another session main first (`duoduo session alias <session_key> main --move`), or clear the alias to have no main session. |
| `active` | A turn is running or input is unread. `/cancel` it first; archive never cancels a turn. |

Recover by `mv`-ing the archived directory back. If the chat has started over
since, move its new directory aside first. Before 0.10.0 archive also took the
chat's settings with it, and accepted the main session.

## Output discipline (for agents)

When you run these via Bash and need to act on the result, pass `--json` and
parse it — do not screen-scrape the Markdown table. The Markdown form is for
the human reading the terminal.
