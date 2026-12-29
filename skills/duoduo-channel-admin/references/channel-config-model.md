# Channel config model

Contents:

- [Two layers](#two-layers)
- [Frontmatter keys](#frontmatter-keys)
- [Built-in tool surface (allowlist)](#built-in-tool-surface-allowlist)
- [Runtime](#runtime)
- [Workspace](#workspace)

## Two layers

| Layer | File | Applies to |
| --- | --- | --- |
| kind | `<kernel_dir>/config/<kind>.md` | every channel of the kind, e.g. `stdio`, `feishu` |
| instance | `<runtime_dir>/var/channels/<channel_id>/descriptor.md` | one chat |

- Frontmatter: an instance value replaces the kind value for the same key.
  Exceptions: `claude.tools` is a union, and the `feishu:` block merges key by
  key.
- Markdown body: the prompt. Both bodies are used, in the order identity, kind,
  instance. An instance prompt does not replace the kind prompt.

To change frontmatter without losing YAML comments or the body, use
[scripts/patch_markdown_frontmatter.py](../scripts/patch_markdown_frontmatter.py).

## Frontmatter keys

| Key | Meaning |
| --- | --- |
| `new_session_workspace` | working directory, see [Workspace](#workspace) |
| `prompt_mode` | `append` or `override`. For claude, grok and pi. Refused on a job with `runtime: codex`; `override` is refused with `runtime: agy`, which cannot replace its system prompt |
| `time_gap_minutes` | idle time after which the next message carries a time note. Default 60; `0` turns it off |
| `runtime` | see [Runtime](#runtime) |
| `require_mention` | groups: answer only when mentioned. A hand edit takes up to 60 seconds on Feishu |
| `allowedTools` | approves tools without a permission prompt. Does **not** add a tool |
| `disallowedTools` | blocks MCP tools (`mcp__server`, `mcp__server__Tool`). A built-in name here does nothing. A name also in `allowedTools` is not blocked |
| `claude.tools` | adds built-in tools, see below |
| `auto_compact_idle_minutes`, `auto_compact_min_context_tokens` | idle compaction: `duoduo-runtime-admin` → `references/idle-compaction.md` |
| `feishu:` block | behaviour switches such as `process_card`, see [feishu.md](feishu.md#process-card). It is handed to the channel with each message: never put a credential there |
| `bound_by` | written at setup: who bound the chat (a Feishu open_id). It decides who may run `/setup` in a group. Without it, `FEISHU_GROUP_CMD_USERS` decides |
| `bound_at` | written at setup; no effect |

## Built-in tool surface (allowlist)

On the claude runtime every channel session has exactly these built-in tools:

`Bash, Read, Write, Edit, Grep, Glob, Agent, TaskStop, Skill, ToolSearch,
TaskCreate, TaskGet, TaskUpdate, TaskList, SendMessage`

WebSearch, WebFetch, TodoWrite, Workflow, Monitor, Cron\*, ScheduleWakeup, and the
plan and worktree tools are absent. Add them per kind or per instance:

```yaml
---
claude:
  tools:
    - WebSearch
    - WebFetch
---
```

- Kind and instance lists are added to the core. Nothing can be removed from it.
- It applies on the session's next turn, without a daemon restart. Codex sessions
  ignore it; Codex built-ins cannot be restricted.
- `duoduo session config <target> get` shows the effective tools and which layer
  added each (`claude_tools`). It is read-only there: edit the file.
- An agent does not recognise a missing tool as policy. Asked to search the web,
  it tries WebSearch, WebFetch, then `curl`, and reports "no internet". Look at
  the effective tools before treating that as a defect. No log line warns about a
  built-in name in `allowedTools` or `disallowedTools`.

## Runtime

`claude` (when nothing is written), `codex`, `grok`, `agy`, `pi`, or `void`.

- **A session is bound to the runtime that owns its conversation.** `/clear` it
  before the change. Otherwise the change is refused through `/setup` or
  `duoduo session config`, and after an edit by hand or at kind level the bound
  session refuses its next turn.
- **An unknown value is refused, never replaced** by another layer or by the
  default: every turn it would select, and `/model` and `/effort`. A valid
  instance value overrides an unknown kind value.
- If the selected `codex`, `grok`, `agy` or `pi` CLI is unavailable, the turn is
  refused. A `pi` session also needs a model, `provider/modelId`.
- For Feishu use the `/setup` card. It keeps the plugin's cache and the
  descriptor in step.
- `void` never runs a model: messages wait in the outbox for the plugin to
  collect, and `/model`, `/effort`, `/compact` and wakes are refused. It is meant
  for plugins such as tether. On an ordinary chat the plugin may send the
  incoming messages back.

## Workspace

For each message the first match wins:

1. the working directory the channel sends with the message;
2. `new_session_workspace`, created if it is missing;
3. the session's stored directory;
4. the daemon's work dir.

| Channel | Sends a directory | Effect of editing `new_session_workspace` |
| --- | --- | --- |
| `feishu` | yes, from its cache of the chat's binding | none until the channel is restarted. `/setup` applies at once |
| `stdio` | yes, the directory `duoduo` was started in | none: start `duoduo` in the wanted directory |
| `acp` | yes, when the editor supplies one | none in that case |

For Feishu the workspace is part of the session key: another project is another
session, and the previous one keeps its history, alias and jobs.
