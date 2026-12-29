# Idle auto-compaction

Contents:

- [What it does](#what-it-does)
- [Settings](#settings)
- [Runtimes](#runtimes)
- [Stats](#stats)
- [The `<smart-compact-notice>` block](#the-smart-compact-notice-block)
- [When it stops firing](#when-it-stops-firing)

## What it does

A channel session keeps its whole context. When it has been idle longer than
the provider's prompt cache lives, the next message pays to write all of it
again. The daemon can compact the session silently before that. It checks once
a minute and compacts a session when all of these hold:

- the session's process is still running and no turn is in progress;
- it has been idle for at least `auto_compact_idle_minutes`;
- its context is at least `auto_compact_min_context_tokens`;
- it has had a turn since the last compaction.

It is off everywhere until both keys are set. A session's process is stopped
after `ALADUO_SESSION_IDLE_MS` (default one hour) without a turn, so an idle
value at or above that never fires.

## Settings

```bash
duoduo session config <session|alias> get
duoduo session config <session|alias> set auto_compact_idle_minutes=50 auto_compact_min_context_tokens=100000
duoduo session config <session|alias> set auto_compact_idle_minutes=0      # off, keeps the threshold
duoduo session config <session|alias> unset auto_compact_idle_minutes      # back to the kind's value
duoduo session config --kind <kind> set auto_compact_idle_minutes=50       # every session of the kind
```

- Scope is one channel or, with `--kind`, a channel kind. `--global` refuses
  these keys. Use `--kind` only when the owner asks for all sessions.
- Changes apply at the next check or turn, without a restart.
- 50 and 100000 are the usual starting values. 50 minutes is inside a one-hour
  prompt cache (Claude subscription), so the compaction itself reads cached
  input. On a backend with a five-minute cache (the default for metered API keys,
  Bedrock and Vertex) the compaction reads the whole
  context at full price, and pays off only for sessions that people return to
  several times after long gaps; use a higher threshold there.
- **Install the channel before using `--kind`.** On a kind that is not
  installed, `--kind <kind>` creates the kind file. The channel install then
  finds the file and skips its shipped defaults.

## Runtimes

| runtime | idle auto-compact | token counts |
| --- | --- | --- |
| claude | yes | yes: stats, notice and the stop below work |
| grok, agy | yes | none |
| pi | yes, beside pi's own threshold compaction | the size before only. With nothing to compact it is a free no-op |
| codex | no | none |

Without counts there are no stats and no notice, so nothing corrects a
threshold that is too low. It then costs one useless compaction after each
period of activity.

## Stats

`duoduo session config <session> get` prints `compact_stats` from the last
compaction, whether manual, idle or started by Claude Code itself:

| field | meaning |
| --- | --- |
| `pre_total`, `post_total` | whole context before and after. `post_total` is the floor: compaction cannot go below it |
| `history_pre`, `history_post` | the conversation part before and after |
| `p_estimate` | `post_total` minus `history_post`: prompts and tools, which compaction never removes |
| `suggested_min_context_tokens` | twice `post_total` |
| `g_gt1h_since_prev_compact`, `g_5m1h_since_prev_compact` | turns since the previous compaction that came after a gap of over an hour, and of five minutes to an hour |
| `origin` | `idle-compact`, `manual` or `auto` |
| `idle_ms`, `threshold_at_fire` | idle time and threshold when an idle compaction fired; absent otherwise |

## The `<smart-compact-notice>` block

On a claude session with the feature on, the first ordinary turn after any
compaction carries this block:

```text
<smart-compact-notice>
compacted <time>: ctx <pre>→<post>, history <pre>→<post>
threshold <T> < suggested <S> — raise it: duoduo session config '<session>' set auto_compact_min_context_tokens=<S>
full pre-compact transcript survives at <path> — …
</smart-compact-notice>
```

- The threshold line appears only after an idle compaction whose threshold was
  below the suggested value. Run the command it gives and tell the owner in one
  line. Version 0.10.0 and older name a "smart-compaction skill" there instead;
  the command is the same.
- The transcript path is the full record from before the compaction; nothing
  was deleted. To recover a recent detail, have a subagent search that file:
  reading it whole refills the context. Long-term memory lags the chat by
  hours, so it does not hold recent details.
- Without a recorded path, a line pointing to memory takes its place.

## When it stops firing

While the threshold is at or below the measured `post_total`, idle compaction
refuses to run: it could never bring the context under the threshold. The
daemon log says `[idle-compact] fuse: threshold ≤ measured floor`. Setting
`auto_compact_min_context_tokens` to the suggested value turns it on again.
