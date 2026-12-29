# Model and effort defaults

Contents:

- [Keys and layers](#keys-and-layers)
- [What wins](#what-wins)
- [Behaviour to know](#behaviour-to-know)

For a model or effort that applies to more than one running session: a channel,
every session of a kind, or the host.

## Keys and layers

| | keys | accepted values |
| --- | --- | --- |
| model | `claude.model`, `codex.model`, `pi.model`, `grok.model`, `agy.model` | any id without spaces (pi: `provider/modelId`; agy: without the level suffix `agy models` prints) |
| effort | `claude.effort`, `codex.effort`, `pi.effort`, `grok.effort`, `agy.effort` | `low`, `medium`, `high`, `xhigh`, `max`; anything else is refused |

```bash
duoduo session config --global set codex.model=<model-id>        # the host
duoduo session config --kind feishu set claude.effort=high       # a channel kind
duoduo session config <target> set pi.model=<provider>/<id>      # one channel
duoduo session config --global unset codex.model
duoduo session config <target> get                               # shows each value's layer
```

The files behind them are `kernel/config/runtime.md` (host),
`kernel/config/<kind>.md` (`job.md` for jobs) and the channel's descriptor. The
merge is per key: a kind's `codex.model` leaves the host's `claude.model` in
force.

## What wins

Highest first:

1. The session's own `/model` or `/effort`, or `duoduo session model|effort`.
2. The `model` or `effort` in a job's or partition's frontmatter.
3. The channel's key, then the kind's, then the host's.
4. The runtime's own configuration (`~/.claude/settings.json`,
   `~/.codex/config.toml`, …). Without a key above it, changing the owner's
   interactive default also changes every duoduo session.

`/model reset` and `/effort reset` land on level 3 when it is set.

## Behaviour to know

- An unknown model id is accepted. The next turn fails and names it; nothing
  falls back.
- These keys choose a model, not how it is reached. Endpoints and keys come
  from the runtime's own configuration or, on claude, from a
  [model profile](model-context-profiles.md).
- "I set it but it still uses the old model": run `/model`. The first line
  names the stored override or the layer; `Last served model` is what really
  ran. They differ on codex while a resumed conversation keeps the model it
  started with.
- A level that a grok or agy model does not offer does not stop the session.
  The turn runs at the runtime's own level and the session is told once.
- A pi session picks up a change on its next message, when its worker is
  rebuilt.
