# Agy Runtime (Google Antigravity CLI)

Contents:

- [Add agy to this host](#add-agy-to-this-host)
- [When agy does not work](#when-agy-does-not-work)
- [Skills crowding out duoduo's tools](#skills-crowding-out-duoduos-tools)
- [Choose agy for a channel, job or partition](#choose-agy-for-a-channel-job-or-partition)
- [Model and effort](#model-and-effort)
- [What duoduo removes from agy, and why](#what-duoduo-removes-from-agy-and-why)
- [Known gaps to tell the owner](#known-gaps-to-tell-the-owner)
- [Caveats](#caveats)

Use this reference before adding agy to a host, routing work to it, or
explaining what an agy session can and cannot do. duoduo runs agy through
`agy acp`, the CLI's Agent Client Protocol server.

## Add agy to this host

1. **Install.** The owner runs the official installer in their own terminal:

   ```bash
   curl -fsSL https://antigravity.google/cli/install.sh | bash
   ```

   It puts `agy` in `~/.local/bin` and adds a PATH line to the shell
   profile. duoduo needs `agy --version` to answer within 5 s on the daemon's
   PATH, which on macOS is the launchd job's PATH, not your shell's:

   ```bash
   launchctl print gui/$(id -u)/ai.openduo.daemon | grep 'PATH =>'
   PATH="<the daemon's PATH>" agy --version
   ```

   If agy is not on that PATH, symlink it into a directory that is
   (`ln -s "$(command -v agy)" <dir on the daemon's PATH>/agy`).

2. **Sign in.** The owner signs in once, interactively, in their own
   terminal on this host: start `agy` and complete the Google sign-in, or run
   `agy acp --login`, which signs in and exits. Never ask for a token or a
   key in chat. duoduo does not check the sign-in; the first agy session reports a
   missing or lapsed one in agy's own words.

3. **Restart the daemon.** The daemon checks for agy at start; the
   setup-card and ManageJob runtime lists come from that check:

   ```bash
   duoduo daemon restart -r "agy installed — re-probing runtimes"
   ```

   Message routing alone re-checks a failed probe on the next message, but
   restart anyway so every list offers agy. Signing in again later needs no
   restart.

4. **Verify.** Run one agy session and read its reply. An unavailable agy
   refuses the turn with `Agent runtime 'agy' is unavailable` and the reason;
   the table below maps each reason to its fix.

## When agy does not work

| what you see | cause | do |
| --- | --- | --- |
| `Agent runtime 'agy' is unavailable` … `not installed or not in PATH` | `agy --version` fails on the daemon's PATH | install, or symlink `agy` into a directory on the daemon's PATH, then restart the daemon |
| … `did not answer '--version' within 5 s` | agy hangs on `--version` | make `agy --version` return in a terminal, then restart the daemon |
| … `could not write its agy agent files under <dir>` | the runtime dir is not writable | fix that directory, then restart the daemon. Until then agy is off on purpose: without these files agy would run with every built-in tool |
| an authentication error from agy on the first turn | not signed in, or the sign-in lapsed | the owner runs `agy acp --login`, then sends the message again |
| `The local Antigravity (agy) runtime process exited abnormally` | a broken or upgraded agy install, or lapsed credentials | check `agy --version`, have the owner sign in, then restart the daemon |
| a turn fails naming a model id | the signed-in account does not serve that id | pick an id from `agy models` (see [Model and effort](#model-and-effort)) |
| `prompt_mode: override is refused on agy` | the job or channel asks for override | see [Choose agy](#choose-agy-for-a-channel-job-or-partition) |
| `ManageJob` is missing in the first turn after a new session, a resume or `/clear` | expected: agy loads it lazily | nothing; it works from the next turn, and the session is told so |
| `ManageJob` never appears, or other duoduo tools go missing | agy's tool budget is full | see [Skills crowding out duoduo's tools](#skills-crowding-out-duoduos-tools) |

## Skills crowding out duoduo's tools

agy holds skills, subagents and the MCP tools a client passes in one fixed
pool of about 20,000 tokens. No setting changes it. When the pool
overflows, agy drops the largest entries first and reports nothing. A host
with many skills leaves little room: 69 skills took about 14.5k tokens.

duoduo's tools reach agy as two MCP servers:

| server | tools | loaded | budget |
| --- | --- | --- | --- |
| `aladuo` | every duoduo tool except `ManageJob` | at session start | counts against the pool (about 2.7k tokens) |
| `aladuo-jobs` | `ManageJob` only | lazily, when a prompt arrives | outside the pool; never dropped |

So `ManageJob` is not callable in the first turn after each agy process
start (a new session or a resume) and works from the next turn. The
session is told this itself; it is not a fault. Subconscious partitions get
only `aladuo`: they never have `ManageJob`.

If tools from `aladuo` go missing, the pool is full. Remove skills or
plugins agy loads that this host does not need: `agy plugin list`, and the
skill directories agy reads (`~/.agents/skills`, `~/.gemini/skills`,
`~/.gemini/config/skills`, `~/.gemini/antigravity-cli/skills`, and the work
dir's `.agents/skills`). `~/.agents/skills` is shared with other harnesses;
removing a skill there removes it for them too. Ask the owner before
removing anything.

## Choose agy for a channel, job or partition

Select it like any runtime: `runtime: agy` in a channel kind or instance
descriptor, in job frontmatter, in partition frontmatter, or
`ALADUO_DEFAULT_RUNTIME=agy` for the host. ManageJob accepts `runtime: agy`
only while agy is available. System sessions always run on claude, whatever
the default runtime says. A live session keeps the runtime it started on:
`/clear` it first (SKILL.md, "Switching a session's runtime").

`prompt_mode: override` is refused on agy, because agy cannot replace its
system prompt. The refusal reads:

```text
The agy runtime cannot replace its system prompt, so prompt_mode: override is refused on agy. Set prompt_mode: "append" (or drop it), or choose another runtime (claude, grok or pi honour override).
```

It fires when the combination is written (ManageJob create,
`duoduo session config` on a kind or instance) and again before any model
call, because job files and partition frontmatter are hand-editable and the
two keys can sit in different config layers. At that point a channel turn is
refused, a job run fails, and a partition is skipped. Fix it one of two ways:

| need | do |
| --- | --- |
| the job's prompt layers are enough on top of agy's own prompt | set `prompt_mode: append`, or remove the key |
| the job must run on its prompt layers alone | keep `override` and choose `claude`, `grok` or `pi` |

## Model and effort

The keys are `agy.model` and `agy.effort`, set at the same three layers as
every runtime's defaults ([model-defaults.md](model-defaults.md)). Job and
partition frontmatter take `model` and `effort` as usual. Without
`agy.model`, agy's own default model runs.

- **Model ids.** `agy models` lists each model once per level, for example
  `<model>-high`, `<model>-medium`. A session takes the model id without the
  level suffix; the level is the effort. Set `agy.model=<model>` and choose
  the level with `agy.effort` or `/effort`.
- **`/model <id>`** switches the live session. An id agy refuses is reported
  and nothing changes. Before the session's first turn the id is only
  stored; if agy refuses it then, that turn fails naming the id.
- **`/effort <level>`** takes duoduo's five words (`low`, `medium`, `high`,
  `xhigh`, `max`), but agy offers its own set per model. On a running
  session, a level the current model does not offer is refused, nothing
  changes, and the reply lists the offered ones. Before the first turn the
  level is only stored and is handled as the next point says.
- **A stored level agy does not offer** (from config or frontmatter) does not
  stop the session: the turn runs at agy's level, and the session is told
  once per model and level which level is in effect and which are offered.
- **`/model reset`, `/effort reset`** clear the override; the live agy
  session keeps its current model and level until `/clear`.

## What duoduo removes from agy, and why

duoduo owns scheduling, goals and background work: a recurring or long task
is a job (`ManageJob`), which survives restarts and reports to its owner.
agy's own versions of those would run outside duoduo, unseen. Each agy
session therefore starts with a duoduo agent definition that lists the agy
tools it may use:

| agy tool | channel and job sessions | subconscious partitions |
| --- | --- | --- |
| `schedule`, `run_workflow`, `swarm` | removed (use `ManageJob`) | removed |
| `define_subagent`, `manage_subagents` | removed: a subagent the agent defines itself gets agy's full tool set, scheduling included | removed |
| `invoke_subagent`, `send_message` | kept, with one shipped helper subagent (`read_file`, `run_command`, `write_file`, `edit_file`, `search_web`) | removed: no subagents |
| everything else (files, shell, web search, task list, plan steps, questions) | kept | kept |
| duoduo tools (servers `aladuo` and `aladuo-jobs`) | kept | kept, except `ManageJob` |

A removed tool does not exist for the agent: it never calls it, and there is
no refusal message. The helper's own tool calls do not reach `duoduo spine`
or the usage counts; only its result, returned to the session, does.

This is policy, not containment. The shell stays, so an agent can still
start a long command that keeps running past the turn, or schedule work
through cron or launchd. When that happens, the session needs a better
instruction, not a new gate.

**duoduo's agy agent files** live under `<runtime_dir>/agy/.agents/agents/`
and are rewritten at every daemon start. Do not edit them: agy adds that
directory to every session's workspace, so an edit there reaches every new
agy session until the next daemon start, and is then lost. A change to what
agy sessions may do is a duoduo issue to report, not a file to patch.

## Known gaps to tell the owner

- **Subagent files outside duoduo's control run with every tool.** agy also
  loads subagent definitions from a work dir's `.agents/agents/` and from
  `~/.gemini/config/agents`. A later agy session can invoke one of those,
  and it gets agy's full tool set, scheduling included; an earlier agy
  session with a shell can write one. When an agy session schedules work
  duoduo did not create, look in those two places first.
- **Host scope is inherited**, as on Claude: the work dir's `AGENTS.md`, and
  the skills, rules and MCP servers the owner configured for agy, all appear
  in duoduo's agy sessions.
- **No cost figure.** agy reports tokens only, so agy footers and usage
  show tokens without `$`.
- **Resume resets model and level.** When agy's process restarts and
  resumes a session, agy returns to its default model and level. duoduo sets
  the stored ones again before the next turn, so only a session with
  no model or level set at any layer moves to agy's defaults.
- **History grows on disk.** agy keeps every conversation duoduo starts,
  one-shot job runs included, under `~/.gemini/antigravity-cli/`, and they
  show in the owner's own agy history. duoduo does not clean them up. Check
  with `agy conversations list`; the owner can prune with
  `agy conversations clean`.
- **`/cancel` and running commands.** Whether a shell command still running
  when a turn is cancelled is killed was not verified. Check for leftover
  processes after cancelling a long command.

## Caveats

- **No time limit on a turn.** A turn over an hour is ordinary for long work,
  and starting a session can take minutes when Google's service is slow. End
  a stuck channel turn with `/cancel`, a stuck job run with
  `duoduo job interrupt <id> -r "<reason>"`.
- **Telemetry and updates.** duoduo starts every agy process with
  `--disable-telemetry`. It does not turn off agy's auto-update and never
  writes the owner's global agy config. Data settings on the owner's Google
  account have no per-process switch; they are the owner's to set with
  Google.
- **Compaction.** `/compact` runs agy's own compaction and keeps the session
  id. Idle auto-compact uses the same two knobs as Claude, but agy returns no
  token counts, so it never self-calibrates (smart-compaction skill).
- **`/clear`** restarts the session's agy process; the next message pays one
  process start.
