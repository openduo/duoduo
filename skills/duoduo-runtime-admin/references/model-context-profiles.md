# Model profiles (Claude runtime)

Contents:

- [What a profile does](#what-a-profile-does)
- [Commands](#commands)
- [Keys the owner hands over](#keys-the-owner-hands-over)
- [Finding the real window](#finding-the-real-window)
- [Subagent tiers](#subagent-tiers)
- [When a profile does not seem to work](#when-a-profile-does-not-seem-to-work)
- [Rules](#rules)

## What a profile does

A profile tells duoduo a third-party model's context window and, if wanted, its
own endpoint and credential. Other runtimes have no profiles.

Claude Code assumes a **1M window** for any model id it does not recognize. An
unprofiled model with a smaller window then fails turns at its limit before
compaction runs. Profile every such model on the host.

## Commands

```bash
duoduo session config <scope> profile set <exact-model-id> <tokens> [--base-url <url>] [credential flag]
duoduo session config <scope> profile unset <exact-model-id>
duoduo session config <scope> profile alias set <tier> <model-id>
duoduo session config <scope> profile alias unset <tier>
duoduo session config <scope> profile get
```

| `<scope>` | file | reaches |
| --- | --- | --- |
| `--global` | `kernel/config/runtime.md` | everything, background partitions included |
| `--kind <kind>` | `kernel/config/<kind>.md` | sessions of that kind; `job.md` for jobs |
| `<session\|alias>` | the channel's descriptor | that channel |

A job file has no scope of its own; write the block into its frontmatter by hand:
`claude.model_profiles.<model id>` is a token count, or an object with
`max_context_tokens` (required), `base_url` and one of `anthropic_auth_token` /
`claude_code_oauth_token`. Aliases are `claude.model_aliases.<tier>: <model id>`.

A closer scope replaces the entry for the same model id; the others stay.
`profile get` on a session shows the merged table with the winning scope.

- **`profile set` replaces the whole entry.** Without `--base-url` and a
  credential flag it removes the ones that were there.
- Give the raw window. Do not subtract an output reserve.
- The id must be exactly what the endpoint accepts, case included. Gateways
  rename models, and a mismatched id runs unprofiled without an error.
- Writing keeps the Markdown body of the file and drops YAML comments. Record
  where a window number came from in the body.
- Ask before a write that changes the window, endpoint or credential of a model
  in use: each affected session restarts its Claude process at its next
  message. History survives; the prompt cache and background helpers do not.
  Switching between models with the same setup does not restart it.

## Keys the owner hands over

You may receive a provider key from the owner. **Never emit it again**: not in a
reply, a command line, a log or a memory file. Store it at once and confirm with
the masked value from `profile get` (last four characters).

| how it arrives | flag |
| --- | --- |
| the owner is at a terminal | they run the command with `--auth-token-stdin` and paste at the hidden prompt; the key never passes through the chat |
| already in the environment of the shell that runs the command | `--auth-token-env <VAR>` |
| handed to you in chat | write it to a `0600` file with your file tool, then `--auth-token-file <path>`, then delete the file |

- `--oauth-token-stdin`, `-env` and `-file` are for Claude Code OAuth tokens. A
  profile holds one credential.
- If the key came through a chat, say once that the chat history keeps it, and
  suggest rotating it if others can read that chat.
- The value is stored in plain text and duoduo sets the file to `0600`. If the
  kernel directory is a git repository, tell the owner to ignore
  `config/runtime.md`, or keep the profile on the channel, whose descriptor is
  outside that directory.

## Finding the real window

The number belongs to the endpoint you call, not to the model name.
Aggregator listings are often wrong, vendor pages sometimes give two numbers,
and gateways can serve less than the vendor (32K was seen for a 256K model).
Too small wastes context; too large breaks turns.

When sources disagree, ask the endpoint: send a request clearly longer than the
suspected window with `max_tokens: 16`. The rejection costs almost nothing and
usually states the limit ("maximum context length is N tokens"). If it
succeeds, send a longer one. Take the key from the environment, never inline.

Vendor-documented values on 2026-07-30; check again before use:

| model id | window | source |
| --- | --- | --- |
| `deepseek-v4-pro`, `deepseek-v4-flash` | 1000000 | [DeepSeek](https://api-docs.deepseek.com/quick_start/pricing) |
| `kimi-k2.6` | 262144 | [Kimi](https://platform.moonshot.cn/) |
| `glm-5.1` | 200000 | [Z.AI](https://docs.z.ai/guides/llm/glm-5.1) |

`qwen3.7-max` is documented as both 256K and 1M; probe it.

## Subagent tiers

The Agent tool accepts only `sonnet`, `opus`, `haiku` and `fable`. An alias maps
one of these names to a model id:

```bash
duoduo session config --global profile alias set opus deepseek-v4-pro
```

- The name changes meaning everywhere in those sessions, `/model opus`
  included.
- A bare tier as the session's own model skips the profile, so its window and
  endpoint do not apply. For `/model`, use the concrete id.
- A subagent runs in its parent's process and uses that process's endpoint. An
  alias to a model on another endpoint fails; the command warns about it.
- If the host's Claude settings define `availableModels`, add the target there.
  Otherwise the subagent silently runs the parent's model.
- An alias applies when the session's process next starts.

## When a profile does not seem to work

1. `profile get` lists **Rejected entries**: a malformed entry makes the
   affected turns fail on purpose. Fix the named file or `profile unset` the
   entry. The model itself is fine.
2. The id differs from what the session runs. `/model` in the session shows the
   profiled models and the current one.
3. The session's model is a bare tier name. Use the concrete id.
4. Nobody ran `/model`: Claude Code takes the model from `.claude/settings.json`
   in the workspace, then `~/.claude/settings.json`, reading
   `env.ANTHROPIC_MODEL` before the top-level `model`. A profile for that model
   applies. `/model` shows it as `Last served model` after a turn.
5. `env.CLAUDE_CODE_MAX_CONTEXT_TOKENS` in a Claude settings file, or the same
   variable in the daemon's environment, sets the window of every model
   **without** a profile. Profiled models ignore it.
6. The reply to `/model <id>` says `No context profile is known`: there is no
   entry. With one it says `Context window 1,000,000 tokens (global profile,
   routed endpoint).`

## Rules

- Rejected on writing: ids with spaces, `claude-*` ids (they know their own
  window), ids ending in `[1m]`, token counts that are not positive whole
  numbers, base URLs that are not absolute http(s).
- `<id>[1m]` uses the profile of `<id>`: same endpoint and credential, with a
  1M window. Switching between the two forms does not restart the process.
- `runtime` cannot be used as a channel kind name; its kind file would be the
  global one.
