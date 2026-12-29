# Host-mode map

## Commands

| Command | What it shows or does |
| --- | --- |
| `duoduo` | chat for the current directory. The same real path attaches to the same session |
| `duoduo console` | terminal screen for the whole host: [console.md](console.md) |
| `duoduo daemon status` | health, pid, version, launcher (macOS), cadence, partitions done, `memory_check` state, and the blocks below |
| `duoduo daemon config` | effective settings and resolved paths |
| `duoduo daemon logs [--lines N]` | the end of the daemon log. The log is never rotated |
| `duoduo daemon restart -r "<what changed>"` | restart, needed for new code and for `.env` changes |
| `duoduo channel list` | installed channels and whether they run |

`daemon status` prints some blocks only when there is something to report:

- `in_flight`: tool calls that are running now.
- `no_live_subscriber`: channel sessions with no attached WebSocket reader, and
  how long ago a consumer last took their output. An HTTP poller appears here
  too, so judge by the age.
- `main: ambiguous`: more than one session is aliased `main`; none is used.

`memory_check` in `daemon status` is the reliable way to see whether an
experiment flag arrived: `ps` does not show the background daemon's environment.

## Restarting the daemon

- A restart run from inside a session without a reason is refused with exit
  code 2, and nothing restarts.
- The reason reaches every session that wakes after the restart. A session whose
  turn was killed has no other way to learn why, and otherwise concludes that a
  person interrupted it. Say what changed ("changed ALADUO_LOG_LEVEL"), not
  "restart".
- A session that was in the middle of an answer does not resume by itself. Add
  `--wake <session-or-alias>` (repeatable). It works for your own session too:
  the restart carries it.
- If launchd's start arguments changed, a restart from inside a session prints
  `restart handed off to a detached process` and a log path.

| Edited | Takes effect |
| --- | --- |
| `~/.config/duoduo/.env`, daemon keys | after `duoduo daemon restart -r "changed <setting>"` |
| `~/.config/duoduo/.env`, channel credentials and `FEISHU_*` | after that channel's `stop` and `start` |
| `config/<kind>.md`, `descriptor.md` | on the session's next turn; workspace and runtime have extra rules, see `duoduo-channel-admin` → `references/channel-config-model.md` |

## Files

Take `kernel_dir` and `runtime_dir` from `duoduo daemon config`. The defaults
are `~/aladuo` and `~/.aladuo`.

| Path | Holds |
| --- | --- |
| `~/.config/duoduo/.env` | persistent settings and credentials |
| `<kernel_dir>/config/<kind>.md` | defaults and prompt for one channel kind |
| `<runtime_dir>/var/channels/<channel_id>/descriptor.md` | settings and prompt for one chat |
| `<runtime_dir>/var/sessions/<hash>/` | one session's state |
| `<runtime_dir>/var/<kind>-archive/` | archived sessions, ingress, outbox and channels |
| `<runtime_dir>/run/daemon.sock` | the daemon's full-access socket, for its owner only |

`127.0.0.1:20233` is a read-only port for the dashboard. It has no WebSocket and
no write methods. The CLI treats an `ALADUO_DAEMON_URL` that points there as the
socket, so such a value needs no fix.

On macOS launchd runs the daemon. Other hosts run a detached process with a pid
file.

## Optional native daemon

The daemon is a native executable, in an optional npm dependency with exactly the
core package's version. The CLI finds it. There is no separate install and no
selector to set.

| OS | Supported |
| --- | --- |
| macOS 11 or later | Apple Silicon with arm64 Node. Not Intel, not x64 Node under Rosetta |
| Linux arm64, x64 | glibc 2.35 or newer, or musl |
| Windows | no |

If the platform dependency is missing or has the wrong version, keep a healthy
daemon running and repair the installation in the same prefix before any restart.
See [native daemon upgrades](upgrade-playbook.md#native-daemon-upgrades).

To run a separately supplied executable, when the owner asks for it:

```bash
ALADUO_RUST_DAEMON="/absolute/path/to/duoduo-kernel" \
  duoduo daemon restart -r "selected another kernel"
duoduo daemon status
```

- If the daemon is stopped, use `daemon start` with the same variable.
- On a detached host, give the variable on every start and restart.
- A loaded macOS job remembers the executable, also across restarts without the
  variable. Give it again if the job was unloaded or the file moved.
- To return to the packaged kernel: remove the variable, `daemon stop`, then
  `daemon start`. A restart alone keeps the selected one on macOS.
- One daemon per runtime directory. Never start a second one and never delete a
  lock to force a switch.
