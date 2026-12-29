# Grok runtime

Contents:

- [Setup](#setup)
- [Tools duoduo gives and refuses](#tools-duoduo-gives-and-refuses)
- [Behaviour to know](#behaviour-to-know)

## Setup

`grok` must be on the daemon's PATH, and the owner must have run `grok login` in
their own terminal. Restart the daemon after a first install. `grok update` and
`grok login` need no restart.

- Any version works. xAI ships two channels with different numbering (2.x and
  1.0.x); the number says nothing about support.
- The daemon checks only `grok --version`. Do not use `grok models` to test the
  login: with an expired access token it prints "You are not authenticated."
  and exits 0 although the login is fine. A real session shows the truth.
- Do not set `GROK_HOME` or `XAI_API_KEY`. duoduo uses the owner's `~/.grok`.

Choosing grok, and moving a live session to it: "Runtime Selection" in
[SKILL.md](../SKILL.md#runtime-selection).

## Tools duoduo gives and refuses

duoduo passes its own tools, `ManageJob` included, to each grok session as the
MCP server `aladuo` (`aladuo__<Tool>`). Do not add duoduo to grok's MCP
settings.

| grok tool | channel and job sessions | subconscious partitions |
| --- | --- | --- |
| goals (`CreateGoal`, `UpdateGoal`) | refused; use a job | refused |
| subagents | allowed | refused |
| the tether relay's tools | refused; the relay is for assistants outside duoduo | refused |
| `Skip` called by a subagent | refused | — |

- The check fails open: when duoduo's answer is late or unreadable, grok runs
  the call.
- The relay is recognized by its server name. Registered under another name, it
  is not refused.
- A subagent's text does not join the session's reply, and its tool calls do not
  reach `duoduo spine` or the usage counts.
- Subagents and shell commands can run in the background past the turn.

## Behaviour to know

- Turns have no time limit. End a stuck turn with `/cancel`, a stuck job run
  with `duoduo job interrupt <id> -r "<reason>"`.
- `~/.grok` is shared with the owner's grok: their MCP servers (also those
  synced from their account) and global hooks apply in duoduo sessions, and
  duoduo's sessions appear in the TUI's `/resume` list.
- With `prompt_mode: append`, duoduo's prompt is set when the session is
  created. Editing a kind prompt does not change a live session.
- Grok reads the working directory's `CLAUDE.md` itself. Do not add an
  `AGENTS.md` symlink for it.
- duoduo starts grok with telemetry, trace upload and feedback off, and leaves
  auto-update on.
- Idle auto-compaction works without token counts:
  [idle-compaction.md](idle-compaction.md#runtimes).
