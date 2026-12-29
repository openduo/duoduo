# Chat commands: `/compact`, `/clear`, `/model`, `/effort`

Contents:

- [`/compact`](#compact)
- [`/clear` and `/reset`](#clear-and-reset)
- [`/model`](#model)
- [`/effort`](#effort)

These are typed as chat messages in a channel session. A command applies to the
session its chat is bound to; in a group that is the whole group's session.
The same settings are available from a terminal:
`duoduo session compact|model|effort` ([session-cli.md](session-cli.md)).

## `/compact`

Summarizes earlier turns in place and keeps the session id, on every runtime.
It is queued like a message, so it runs after the turn in progress. The reply
is `📦 History compacted …`, or `ℹ️ Nothing to compact`. On grok and agy it
needs a session that has had at least one message. Only claude reports the
sizes before and after; pi reports the size before.

Silent compaction of idle sessions: [idle-compaction.md](idle-compaction.md).

## `/clear` and `/reset`

`/reset` is an alias for `/clear`. The current turn is interrupted, and the
next message starts a fresh conversation with a new id. `/clear` keeps the
session's `/effort`, and its `/model` when the runtime stays the same.

- The first ordinary turn afterwards carries a one-time notice with the
  **previous** session id. The old history stays on disk under that id, so the
  new session can look something up there.
- On pi, grok and agy, `/clear` also restarts the session's process, so the
  next message is slower.
- It is also the step that releases a session from its runtime: "Switching a
  session's runtime" in [SKILL.md](../SKILL.md#switching-a-sessions-runtime).

## `/model`

```text
/model                    show the current model
/model <model-id>         switch
/model reset              drop the override
```

| | claude | codex | grok, agy | pi |
| --- | --- | --- | --- | --- |
| a switch applies | next turn | next message, by an internal fork that keeps the history | to the live session | next message, with a rebuilt worker |
| list shown | known models, after the first message; and profiled models | none | none (agy: `agy models` in a terminal) | the models this daemon can use |
| a bad id shows up | next turn | next turn | in the reply; before the first turn it is only stored, and that turn fails | next turn |
| `reset` applies | next turn | next message | after `/clear` | next message |

- Any id without spaces is accepted and stored, listed or not. After a bad id,
  `/model reset` recovers.
- Pi needs `provider/modelId`; a bare id is refused. After `reset`, a pi
  session still needs a model from its config, or it refuses the turn.
- An agy id is the model without the level suffix `agy models` prints.
- `reset` lands on the configured default ([model-defaults.md](model-defaults.md))
  when a layer sets one, and otherwise on the runtime's own.
- On claude, switching to an id the Claude CLI does not know restarts the
  session's process once. History is kept.

The first lines of `/model` are the diagnosis for "the model will not stick":

| line | meaning |
| --- | --- |
| `Session model: <id>` | a stored override |
| `Session model: (<id>, from the <layer> config)` | a configured default and its layer |
| `Session model: (runtime default)` | nothing is stored or configured. On claude a `settings.json` may pick the model; the next line shows which one ran |
| `Session model: (none set …)` | pi, no model: the session cannot run |
| `Last served model: <id>` | what the last turn ran on. On codex this can lag, because a resumed conversation keeps its model until it forks |

On claude, the reply to a switch also states the context window and
`routed endpoint` when the model has a profile, or `No context profile is
known`: [model-context-profiles.md](model-context-profiles.md).

## `/effort`

```text
/effort                   show the current level
/effort <level>           low | medium | high | xhigh | max
/effort reset             drop the override
```

- Any other word is refused. On grok and agy the level must also be one the
  current model offers.
- It applies live on claude, grok and agy, and from the next message on codex
  and pi.
- A Claude model without `max` runs `max` as `high`.
- On grok and agy, a level stored before the first turn that the model does not
  offer does not stop the session: the turn runs at the runtime's own level and
  the session is told once.
- On grok and agy, `reset` leaves the live session at its level until `/clear`.
