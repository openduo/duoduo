# Agy runtime (Google Antigravity CLI)

Contents:

- [Setup](#setup)
- [When agy does not work](#when-agy-does-not-work)
- [Skills crowding out duoduo's tools](#skills-crowding-out-duoduos-tools)
- [`prompt_mode`](#prompt_mode)
- [Model and effort](#model-and-effort)
- [Tools duoduo removes](#tools-duoduo-removes)
- [Behaviour to know](#behaviour-to-know)

## Setup

1. The owner installs it in their own terminal:

   ```bash
   curl -fsSL https://antigravity.google/cli/install.sh | bash
   ```

   This puts `agy` in `~/.local/bin`. `agy --version` must answer within 5 s on
   the daemon's PATH, which on macOS is the launchd job's:

   ```bash
   launchctl print gui/$(id -u)/ai.openduo.daemon | grep 'PATH =>'
   PATH="<the daemon's PATH>" agy --version
   ```

   If it is not found there, symlink `agy` into a directory on that PATH.
2. The owner signs in once in their own terminal: start `agy`, or run
   `agy acp --login`, which signs in and exits. duoduo does not check the
   sign-in. Signing in again later needs no restart.
3. `duoduo daemon restart -r "agy installed, re-probing runtimes"`.

Choosing agy, and moving a live session to it: "Runtime Selection" in
[SKILL.md](../SKILL.md#runtime-selection).

## When agy does not work

| what you see | cause | do |
| --- | --- | --- |
| `Agent runtime 'agy' is unavailable` … `not installed or not in PATH` | `agy --version` fails on the daemon's PATH | install or symlink, then restart the daemon |
| … `did not answer '--version' within 5 s` | agy hangs | fix it in a terminal, then restart the daemon |
| … `could not write its agy agent files under <dir>` | the runtime directory is not writable | fix it, then restart the daemon. Agy stays off on purpose: without these files it would run with every built-in tool |
| an authentication error on the first turn | not signed in, or lapsed | the owner runs `agy acp --login`, then resends |
| `The local Antigravity (agy) runtime process exited abnormally` | broken or upgraded install, or lapsed credentials | check `agy --version`, have the owner sign in, restart the daemon |
| a turn fails naming a model id | the account does not serve it | pick one from `agy models` |
| `ManageJob` missing in the first turn after a new session, a resume or `/clear` | expected: agy loads it late | nothing; it works from the next turn, and the session is told so |
| `ManageJob` never appears, or other duoduo tools are missing | the tool budget is full | next section |

## Skills crowding out duoduo's tools

agy keeps skills, subagents and MCP tools in one fixed pool of about 20,000
tokens. No setting changes it. When it overflows, agy drops the largest entries
and reports nothing. 69 skills took about 14.5k tokens.

| duoduo MCP server | tools | budget |
| --- | --- | --- |
| `aladuo` | all except `ManageJob` | in the pool, about 2.7k tokens |
| `aladuo-jobs` | `ManageJob` | outside the pool, loaded late. Partitions never get it |

To make room, remove skills or plugins agy does not need: `agy plugin list`, and
`~/.agents/skills`, `~/.gemini/skills`, `~/.gemini/config/skills`,
`~/.gemini/antigravity-cli/skills` and the work dir's `.agents/skills`.
`~/.agents/skills` is shared with other agent tools, so a skill removed there is
gone for them too. Ask the owner first.

## `prompt_mode`

agy cannot replace its system prompt, so `prompt_mode: override` is refused:

```text
The agy runtime cannot replace its system prompt, so prompt_mode: override is refused on agy. Set prompt_mode: "append" (or drop it), or choose another runtime (claude, grok or pi honour override).
```

The refusal comes when the pair is written (job creation, `duoduo session
config`) and again before every run, because the two keys can come from
different layers. Then a channel turn is refused, a job run fails, a partition
is skipped.

## Model and effort

- `agy models` lists each model once per level (`<model>-high`,
  `<model>-medium`). duoduo takes the id **without** the suffix; the level is
  the effort. Example: `agy.model=<model>` and `agy.effort=high`.
- A level the model does not offer is refused on a running session, with the
  offered ones listed. Before the first turn, or from config, it is only stored;
  the turn then runs at agy's level and the session is told once.
- `/model reset` and `/effort reset` leave the live session as it is until
  `/clear`.
- Without any stored or configured model, a resume returns the session to agy's
  own default model and level.

## Tools duoduo removes

| agy tool | channel and job sessions | subconscious partitions |
| --- | --- | --- |
| `schedule`, `run_workflow`, `swarm` | removed; use `ManageJob` | removed |
| `define_subagent`, `manage_subagents` | removed: a self-defined subagent gets every agy tool | removed |
| `invoke_subagent`, `send_message` | kept, with one shipped helper (files, shell, web search) | removed |
| the rest | kept | kept |

A removed tool does not exist for the agent, so there is no refusal message. The
helper's own tool calls do not reach `duoduo spine` or the usage counts.

This is not containment. The shell can still start work that outlives the turn,
or use cron and launchd.

The files under `<runtime_dir>/agy/.agents/agents/` are rewritten at every
daemon start. Do not edit them.

## Behaviour to know

- **Other subagent files run with every tool.** agy also loads definitions from
  a work dir's `.agents/agents/` and from `~/.gemini/config/agents`. When an agy
  session schedules work duoduo did not create, look there first.
- The work dir's `AGENTS.md`, and the skills, rules and MCP servers the owner
  set up for agy, apply in duoduo's sessions.
- agy reports tokens but no cost, so footers show no `$`.
- agy keeps every conversation, job runs included, under
  `~/.gemini/antigravity-cli/`, and they appear in the owner's own history.
  duoduo does not clean them up: `agy conversations list`,
  `agy conversations clean`.
- Turns have no time limit, and starting a session can take minutes when
  Google's service is slow. End a stuck turn with `/cancel`, a stuck job run
  with `duoduo job interrupt <id> -r "<reason>"`.
- It is not known whether `/cancel` kills a running shell command. Check for
  leftovers after cancelling a long one.
- duoduo starts agy with `--disable-telemetry` and leaves auto-update on.
- Idle auto-compaction works without token counts:
  [idle-compaction.md](idle-compaction.md#runtimes).
