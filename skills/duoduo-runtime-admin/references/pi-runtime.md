# Pi runtime

Contents:

- [Setup](#setup)
- [Provider credentials](#provider-credentials)
- [Custom endpoints in `models.json`](#custom-endpoints-in-modelsjson)
- [Checking a provider](#checking-a-provider)
- [When a change takes effect](#when-a-change-takes-effect)
- [Extensions and skills](#extensions-and-skills)
- [Channels, jobs, partitions](#channels-jobs-partitions)
- [Compaction](#compaction)
- [One-character replies](#one-character-replies)
- [Behaviour to know](#behaviour-to-know)

## Setup

duoduo runs the owner's own `pi` from the daemon's PATH and loads a duoduo
extension into it for that process only. It neither ships nor updates pi.

- The daemon checks `pi --version`. This does not prove that the version
  supports the duoduo extension or that a provider works. When pi starts but the
  session cannot open, check those two.
- A pi session needs a model, always as `provider/modelId`. There is no default:
  without one the turn is refused.
- The profile is `~/.pi/agent`, or `PI_CODING_AGENT_DIR` when the daemon's
  environment sets it.
- duoduo has no setting that gives pi a key. Channel descriptors and duoduo
  model profiles do not reach pi. Only pi's own files and the daemon's
  environment do.

## Provider credentials

pi looks in this order: the provider's entry in `auth.json`, then the
environment variable, then `apiKey` in `models.json`.

| way | notes |
| --- | --- |
| `/login` in an interactive `pi` | the only way to use a subscription (Claude, ChatGPT, GitHub Copilot, xAI, …). Tokens go to `auth.json` and refresh themselves. Over SSH the browser cannot reach the callback; paste the final redirect URL or code into the prompt (documented by pi for OpenRouter, not verified for every provider) |
| `~/.pi/agent/auth.json` | a flat map, file mode `0600`: `{"deepseek": {"type": "api_key", "key": "sk-…"}}` |
| environment variable | names are in `pi --help`. It must be in the **daemon's** environment, not your shell's: put it in `~/.config/duoduo/.env` and restart the daemon |

- A key value can be a literal, `$ENV_VAR`, or `!command`, which uses the
  command's output and keeps the secret out of the file and the environment.
- "It works when I run pi, but not in duoduo" is almost always a key that is
  only in the shell.
- When duoduo uses the local Claude Code login, the daemon removes the
  `ANTHROPIC_*` variables ([runtime-settings.md](runtime-settings.md#the-env-file)).
  Use `auth.json` for pi's `anthropic` provider.
- Do not hand-edit OAuth entries; run `/login` again.
- Never run `pi auth print-api-key` or `print-bearer-token` where the output
  reaches a chat or log, and never pass a key as a command argument.

## Custom endpoints in `models.json`

For any endpoint that is not one of pi's built-in providers. Aliyun Bailian /
DashScope is not built in; only `qwen-token-plan*` is.

```json
{
  "providers": {
    "my-gateway": {
      "baseUrl": "https://gateway.internal/v1",
      "api": "openai-completions",
      "apiKey": "$MY_GATEWAY_KEY",
      "models": [
        { "id": "some-model", "contextWindow": 131072, "maxTokens": 8192 }
      ]
    }
  }
}
```

- The `providers` wrapper is required, unlike in `auth.json`. A schema error
  makes pi ignore the whole file; the only sign is
  `Warning: errors loading models.json` when pi starts.
- pi does not query `/v1/models`. It knows only the models listed here.
- `contextWindow` defaults to 128000 and `maxTokens` to 16384. Set both.
- `api` and `baseUrl` must be set on the model or its provider. Common values of
  `api`: `openai-completions`, `openai-responses`, `anthropic-messages`,
  `google-generative-ai`.
- A local server without a key still needs a placeholder `apiKey`.

## Checking a provider

```bash
pi auth check --provider deepseek --json
pi --list-models deepseek
```

- `ready` means a credential was found, not that it works.
- `credentials_not_configured` means none was found. `invalid_state` means the
  provider did not load, usually a `models.json` schema error.
- `--list-models` leaves out providers without a credential, so a missing model
  is usually a credential problem.
- Both answer for your shell. `/model` in a pi session answers for the daemon:
  it lists the providers declared in `models.json` or by an extension whose key
  the daemon can see. A model listed in your shell but not there means the
  daemon lacks the key. `/model` still accepts unlisted ids.

## When a change takes effect

A pi session keeps one worker process and does not re-read the profile between
messages.

| changed | takes effect |
| --- | --- |
| `/model`, `/effort`, `pi.extensions`, `pi.skills`, most of `settings.json` | next message |
| `models.json`, `auth.json`, a `/login`, an extension's code, project trust | when the worker is next built: `duoduo daemon restart -r "configured <provider> for pi"` |
| `defaultModel`, `defaultProvider`, `enabledModels`, `cacheWarming`, proxy and TUI keys in `settings.json` | never; duoduo drops them. Use `/model` or `pi.model` |

A restart keeps each session's history. `/clear` also rebuilds the worker but
drops the conversation.

`/model` answers from a separate short-lived worker. When it lists a new
provider and the session still says the model is "not resolvable", rebuild the
worker.

## Extensions and skills

```yaml
pi:
  extensions: none     # all (default) | none | a list of paths
  skills: none
```

This goes in `kernel/config/<kind>.md` or a channel descriptor; for a job, in
the job file. A channel value replaces the kind's.

- `none` also drops the providers that extensions register, so their models stop
  resolving.
- A list is not a filter by name. It turns discovery off and loads exactly the
  paths given.
- An invalid value is ignored, and the kind's value applies.
- An extension that fails to load is not reported in the reply or the daemon
  log. If it provided the selected model, the user sees "model not resolvable".
  Start `pi` in a terminal under the daemon's account to see the load error.

## Channels, jobs, partitions

- A channel bound to pi from a setup card refuses its first message until a
  model is set with `/model <provider>/<modelId>`. The refused message is not
  replayed.
- A job needs `runtime: pi` and `model: provider/modelId`. So does a partition,
  unless the host sets `pi.model`. A partition without a model is skipped, never
  run on Claude. It runs without a session file, so only files it writes last.
- Partitions always load every extension and skill. `pi.*` in partition
  frontmatter has no effect.

## Compaction

pi compacts by its own threshold, with the settings in
`~/.pi/agent/settings.json`. Its defaults:

```json
{ "compaction": { "enabled": true, "reserveTokens": 16384, "keepRecentTokens": 20000 } }
```

An edit applies on the next message. The file is also used by the owner's own
pi; duoduo has no per-session override. duoduo's idle auto-compaction is a
second, separate layer: [idle-compaction.md](idle-compaction.md).

**`keepRecentTokens` keeps far more than it says in Chinese, Japanese and
Korean.** pi counts four characters per token; Chinese text is about 1.5.
Together with rounding to whole turns, one production Chinese session kept about
73,000 tokens for a setting of 20,000, a factor of 3.7. Set the value to the
wanted size divided by that factor. To measure it for a session, compare an
assistant message's length with its `output_tokens` in the usage ledger.

## One-character replies

A pi session that answers with a single character has a full context window, not
a broken model. pi limits each reply to the space left, which has reached one
token. The turn ends normally, no error appears, and every turn pays to write
the whole context to the cache. The last record in
`var/usage/<session_key>.jsonl` shows `output_tokens: 1` and a very large
`cache_creation_input_tokens`. Tool calls come back with "was not executed: the
response hit the output token limit".

1. `duoduo session model <session> <a model with a larger window>`. Compaction
   was seen to fail until this was done.
2. `duoduo session compact <session>`, then set the model back.
3. Lower `keepRecentTokens` so the next compaction leaves room.

Raising `contextWindow` in the profile helps only if the endpoint really serves
that window.

## Behaviour to know

- An extension can start a run outside a duoduo turn, and its own client can
  call models directly. Neither reaches the usage ledger, so the cost shown is
  too low.
- pi has no `Agent` tool. Delegate with `ManageJob`.
- pi has no tool allowlist: every extension tool is active. The only filter is
  `disallowedTools`, by tool name, applied when the worker is built.
- `permission_profile` does not apply to pi, codex, grok or agy. They run
  without permission prompts.
- duoduo never answers a project trust prompt. A project counts as trusted only
  when the owner trusted it in pi, or `defaultProjectTrust` is `always`.
  Untrusted projects load no project extensions.
- `packages` in `settings.json` with git or npm sources are fetched when loaded.
  Behind a firewall the load stalls.
- After a hard kill, a process an extension or command detached can survive.
- `prompt_mode: override` needs a pi version that exposes its tool and rule
  sections separately.
