# Host-Mode Map

Use this reference when the request is "explain duoduo to me" or when you need
to orient a user before changing anything.

## Core Surfaces

- `duoduo daemon status`: runtime health, pid, runtime mode, plus the cadence
  heartbeat (last tick / interval), subconscious round progress (done/total),
  and the `memory_check` experiment-flag state — the reliable way to confirm an
  experiment flag landed, since the background daemon's env is not visible via
  `ps`. From 0.8.2 it also prints a `no_live_subscriber` block, only when some
  channel session has no attached WebSocket reader, with how long ago a consumer
  last took that session's output — an HTTP poller shows here too, so read the
  age, not the header, before concluding nobody is there.
- `duoduo daemon config`: effective config and resolved paths
- `duoduo daemon restart -r "<what changed>"`: replace the running background
  daemon with a freshly started process that picks up new code and env-backed
  settings. **Always pass a reason** — from v0.7.0 a restart run from inside a
  session is **refused** without one (exit 2, nothing restarts); a restart run
  by a human, a script or the menubar app is unaffected. It is delivered to every session that
  wakes after the restart, and a session whose turn the restart killed has no
  other way to learn why — otherwise its most likely conclusion is that a
  person interrupted it, which it will then state as fact. Say what changed
  ("upgraded core to 0.6.3"), not "restart". Add `--wake <session-or-alias>`
  (repeatable) for any session that was mid-answer: it does not wake on its
  own, so from that user's side an interrupted reply is indistinguishable from
  being ignored. The wake is carried by the restart itself, so it survives
  an agent restarting the daemon it is running inside
- `duoduo daemon logs`: daemon logs
- `duoduo channel list`: installed channels and running state
- `~/.config/duoduo/.env`: persistent host-mode env-backed settings

## Filesystem Model

- `kernel_dir/config/<kind>.md`
  Holds per-channel-kind defaults such as `new_session_workspace`,
  `prompt_mode`, `runtime`, tool allowlists, and the kind-level prompt body.
- `runtime_dir/var/channels/<channel_id>/descriptor.md`
  Holds per-channel-instance overrides such as `display_name`,
  `new_session_workspace`, `prompt_mode`, `runtime`, `stream`, tool lists, and the
  instance-level prompt body.
- `runtime_dir/var/channels/<channel_id>/`
  Holds per-channel runtime data such as inbox/outbox/session attachments.

Use `duoduo daemon config` to discover the actual `kernel_dir` and `runtime_dir`
instead of assuming `~/aladuo` or `~/.aladuo`.

## Mental Model

- `stdio` is the default direct operator surface after onboarding.
- The daemon runs under launchd on macOS. Other hosts use a detached
  background process with PID tracking.
- `duoduo` from the same real directory re-attaches the same stdio session
  rather than creating an unrelated one.
- Channel plugins extend duoduo to external surfaces such as Feishu.
- Kind descriptors define defaults for all channels of one kind.
- Instance descriptors override one specific channel instance.
- Host-mode persistence lives in files; changing a file is often the actual
  control-plane action.

## Optional native daemon

The native package supports Linux on arm64 and x64 with glibc or musl.
On macOS it requires Apple Silicon with arm64 Node. Intel Macs and x64
Node running under Rosetta are unsupported. These restrictions apply
only to the native package.

Install `@openduo/duoduo` as usual. A distribution that ships the native
daemon uses an exact-version dependency for the host OS, CPU and Linux
libc. Keep optional dependencies enabled. The Node CLI finds the executable
automatically. No separate kernel install or selector is needed.
Sessions keep their own Claude, Codex, Pi, Grok or agy configuration.

Check `duoduo daemon status` after every upgrade. If the platform dependency
is missing or has the wrong version, keep the healthy daemon running.
Repair the installation in the original prefix before restarting. See the
[upgrade precautions](upgrade-playbook.md#native-daemon-upgrades).

For a separately supplied executable, use a CLI with native host selection.

1. Check `duoduo daemon status` and `duoduo daemon config`. Keep one daemon
   per runtime directory. Starting again leaves a healthy process in place.
2. For an authorized switch, supply the absolute executable path to the CLI.
   If the daemon is stopped, use `daemon start` with the same environment.

   ```bash
   ALADUO_RUST_DAEMON="/absolute/path/to/duoduo-kernel" \
     duoduo daemon restart -r "selected the native daemon"
   duoduo daemon status
   ```

3. On a detached host, supply the selector on each start and restart. A
   loaded macOS job remembers the executable. Supply the selector again if
   the job is unloaded or the executable has moved. Check the path after
   an upgrade.
4. To return to the default after approval, remove the selector from the
   launch environment, stop the daemon, then start it and verify status.
   Restarting a loaded macOS job alone retains the selected program.

If the new process fails to start, read `duoduo daemon logs`. Keep the
existing runtime files. Never start a second writer or delete a lock to
force a switch.

## Upgrade Flow

Check the installed version and the latest published version:

```bash
duoduo --version
npm view @openduo/duoduo version
```

Update the CLI package:

```bash
npm install -g @openduo/duoduo@latest
```

Then restart the daemon, naming the version you just installed:

```bash
duoduo daemon restart -r "upgraded @openduo/duoduo to <version>"
```

Reason: the already-running background daemon keeps using the old code until it
is restarted. The `-r` string reaches every session woken afterwards, so a
session that was interrupted learns an upgrade happened instead of guessing it
was interrupted by a person.

On newer builds both steps collapse into `duoduo upgrade [version]`, which also
installs into the prefix that owns the running binary and supplies the reason
itself. See [upgrade-playbook.md](upgrade-playbook.md).

## Restart Rule

- Editing `~/.config/duoduo/.env`: requires
  `duoduo daemon restart -r "changed <setting>"` for env-backed daemon settings
  to take effect.
- Editing `kernel/config/<kind>.md` or `descriptor.md`: takes effect on the next
  relevant turn or new session binding; channel process restart is only needed
  when credentials or plugin process env changed.
