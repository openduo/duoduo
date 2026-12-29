# Runtime settings

Contents:

- [Logs](#logs)
- [The `.env` file](#the-env-file)
- [Keys](#keys)
- [Claude Code executable](#claude-code-executable)
- [Transport](#transport)
- [Memory check](#memory-check)

## Logs

`duoduo daemon logs [--lines N]` prints the last 200 lines by default. Under
launchd the file is never rotated; read a larger window with `--lines` instead
of opening it.

`duoduo daemon status` shows the memory-check flags, cadence and partition
progress of the running daemon.

## The `.env` file

`~/.config/duoduo/.env` is read at daemon start. Every key in it goes into the
daemon's environment, not only `ALADUO_*`.

- A non-empty value the daemon already inherited wins over the file.
- Values are literal: no `$VAR` expansion, and a `#` after a value is part of
  the value.
- With `ALADUO_CLAUDE_AUTH_SOURCE=claude_code_local`, the daemon removes
  `ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN`, `ANTHROPIC_BASE_URL`, the
  opus/sonnet/haiku default-model keys and `API_TIMEOUT_MS`, wherever they came
  from.

## Keys

| key | meaning |
| --- | --- |
| `ALADUO_DEFAULT_RUNTIME` | `claude`, `codex`, `grok`, `agy` or `pi`. Empty means `claude`. Any other value stops the daemon at boot. Does not move existing sessions: each refuses its next turn until `/clear` or a revert. `pi` also needs a model |
| `ALADUO_LOG_LEVEL` | `error`, `warn` or `info`; the daemon logs at `warn` when it is unset. `debug` gives the same output as `info` |
| `ALADUO_TELEMETRY_ENABLED` | whether per-event telemetry is written under `var/telemetry/` |
| `ALADUO_CADENCE_INTERVAL_MS` | time between background ticks; default 37 minutes |
| `ALADUO_SESSION_IDLE_MS` | how long an idle session's process is kept; default 1 hour |
| `ALADUO_NOTIFY_UNCONSUMED_HOURS` | default `1`, `0` disables. After this long with unread replies, a notification into a channel session is refused with `no_consumer` |
| `ALADUO_SPINE_INDEX_RETENTION_DAYS` | default `7`. Older events leave the id index at boot; the log itself is untouched. Looking up an older bare id then takes a full scan |
| `ALADUO_CODEX_SANDBOX` | `workspace-write` (default), `read-only` or `danger-full-access`: [codex-runtime.md](codex-runtime.md) |
| `CLAUDE_CODE_EXECUTABLE` | the Claude Code program to run, see below |

These keys from 0.9 and earlier have no effect: `ALADUO_LOG_RUNNER_TOOL_EVENTS`,
`ALADUO_LOG_RUNNER_THOUGHT_CHUNKS`, `ALADUO_LOG_SESSION_LIFECYCLE`,
`ALADUO_LOG_LATENCY_STAGES`. Read tool calls with `duoduo spine`; per-turn
timings are in the `perf` block of the `usage.get` RPC. The Feishu footer and
process card are channel settings, in `duoduo-channel-admin`.

## Claude Code executable

New Claude processes and the local sign-in check use the Claude Code binary
that came with duoduo's native package. A global installation or a copy in
`~/.local/bin` is not used unless `CLAUDE_CODE_EXECUTABLE` names it. Use an
absolute path: a bare name is looked up on the daemon's PATH, not your shell's.

- A broken override stops selection even when the packaged copy is fine.
  Correct or remove it.
- An authentication error does not try another executable. The owner signs in
  through Claude Code or uses their configured API provider. Changing
  credentials does not repair a missing program.
- When no program is found, a message is refused and kept out of execution.
  After the repair, resend it.
- MCP servers in a project's `.mcp.json` follow Claude Code's own trust rules.

## Transport

The daemon's full interface is an owner-only unix socket. `127.0.0.1:20233` is
read-only and serves the dashboard. Local clients need no configuration.

- `ALADUO_PORT`: the read-only port. It is always loopback.
- `ALADUO_DAEMON_SOCKET`: absolute path of the socket. The OS limits it to
  about 100 characters and the daemon refuses to start with a longer one.
- `ALADUO_DAEMON_HOST`, `ALADUO_REMOTE_PORT`: ignored since 0.10, with one
  warning at startup. Remove them. Remote management over TCP and
  `duoduo daemon token new` are gone.
- `ALADUO_DAEMON_URL`, `ALADUO_WS_URL`, `ALADUO_DAEMON_TOKEN`: client side only,
  for connecting to another host's daemon older than 0.10. Keep them if still
  used.

## Memory check

`ALADUO_EXP_MEMORY_CHECK` (default off) runs the mechanical memory lint before
every background tick, for partitions whose prompt has no `contract:` block.
Partitions with one are switched by it and ignore the flag
([subconscious-refresh.md](subconscious-refresh.md#the-contract-block)). The
lint only writes `.pending` notes into partition inboxes.

The notes are parsed by the partition prompts, so refresh the prompts to the
installed version before turning the flag on. An older prompt misreads or
ignores them.

`ALADUO_EXP_MEMORY_FORGET` has no effect since 0.10 although `daemon status`
still shows it. Only `duoduo memory reclaim` removes memory files:
[memory-cli.md](memory-cli.md).
