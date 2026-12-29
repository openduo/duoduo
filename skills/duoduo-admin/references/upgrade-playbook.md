# Upgrade playbook (host mode)

Contents:

- [Upgrade with `duoduo upgrade`](#upgrade-with-duoduo-upgrade)
- [From inside a session](#from-inside-a-session)
- [Manual fallback with npm](#manual-fallback-with-npm)
- [Native daemon upgrades](#native-daemon-upgrades)
- [From 0.9.1 to 0.10](#from-091-to-010)
- [Claude Code on native daemon builds](#claude-code-on-native-daemon-builds)
- [Subconscious prompts are NOT auto-upgraded](#subconscious-prompts-are-not-auto-upgraded)
- [Refresh these skills](#refresh-these-skills)
- [Verify](#verify)
- [Recover](#recover)

## Upgrade with `duoduo upgrade`

```bash
npm view @openduo/duoduo version               # latest published
duoduo upgrade [version] [--wake <session-or-alias>]   # --wake is repeatable
```

What it does, in order:

1. Installs core into the prefix that owns the **running** binary. A bare
   `npm install -g` uses npm's default prefix. When duoduo lives elsewhere (the
   DuoduoManager app does this), that installs a second copy, the restart brings
   back the old daemon, and everything looks successful.
2. Installs the latest version of each channel plugin that is older than the
   published one. A plugin at or above that version is skipped, and so is one
   that is not published on npm. If a plugin's install fails, it keeps running
   its old build.
3. Stops the upgraded channels that were running, named instances included,
   restarts the daemon with the reason filled in, then starts those channels
   again. Stopped channels and a stopped daemon stay stopped.
4. Wakes the `--wake` sessions last, when their gateways are back. A session cut
   off in the middle of an answer does not resume by itself.

Results that are easy to misread:

| Result | Meaning |
| --- | --- |
| npm install fails or times out (limit: 120 s) | Nothing was stopped. On a slow network, run `npm install -g --prefix <owning prefix> @openduo/duoduo@<version>` by hand first (it has no time limit), then `duoduo upgrade <version>` |
| `the daemon had not answered a health check yet`, exit 0 | The restart was issued. A slow start and an immediate crash look the same here. Check `duoduo daemon status` and `duoduo daemon logs`. A second restart now would kill a daemon that is still starting |
| `warning: the daemon did not restart` | The old process still runs the old code, and the command can still exit 0. Restart by hand with the `duoduo daemon restart -r` command it prints |
| `could not confirm daemon health`, exit 1 | A daemon that ran before is unavailable. See [Recover](#recover) |

## From inside a session

A daemon restart kills every session process, including the one that runs your
command. Steps you planned after the restart do not happen, and you cannot
report that.

- `duoduo upgrade` detects this and prints `upgrade handed off to a detached
  process` with a log path. The detached process survives the restart and starts
  the channels again. Pass `--wake <your own session or alias>` to be woken when
  it is done, then read that log for the result.
- Do not run the manual steps from a session: the channel steps after the
  restart never run, and a stopped gateway stays down.

A terminal, SSH and DuoduoManager are outside the daemon's process tree and are
not affected.

## Manual fallback with npm

```bash
which duoduo                        # the binary in use
npm root -g                         # where a bare `npm install -g` writes
npm install -g @openduo/duoduo@latest      # add --prefix <prefix> if they differ
duoduo daemon restart -r "upgraded @openduo/duoduo to <version>"
duoduo channel install @openduo/channel-<kind>     # each installed channel
duoduo channel <kind> stop
duoduo channel <kind> start         # repeat stop/start with --instance <name>
```

The running daemon and channels keep the old code until they are restarted.
Restart the daemon right after the install.

## Native daemon upgrades

The kernel is a native executable in a per-platform optional dependency. Check
the [supported platforms](host-mode-map.md#optional-native-daemon) first.

- Keep optional dependencies enabled. `--omit=optional` or
  `NPM_CONFIG_OPTIONAL=false` leaves out the kernel and Claude Code. If the
  matching kernel is missing, do not restart a healthy daemon: repair the
  installation in the same prefix first.
- With npm lifecycle scripts disabled, a 0.9 CLI running the upgrade can stop a
  working daemon although the kernel is missing. Install the new package in the
  prefix that owns the CLI, then restart with the **new** CLI. Check
  `duoduo daemon status` even if the upgrade reports success.
- Preserve an [operator-selected executable](host-mode-map.md#optional-native-daemon).
- On macOS, `daemon start` works over SSH. It fails when nobody is logged in to
  the Mac's desktop.

To roll back: leave a running daemon alone, stop the new one if it was started,
restore the previous core package with its dependencies and the matching channel
packages in the same prefixes, start the daemon and verify.

## From 0.9.1 to 0.10

An install older than 0.8.0 first runs `duoduo upgrade 0.9.0` and starts healthy
once. Later versions no longer contain its data migrations.

Check before the upgrade:

- **Platform.** Intel Macs, Node under Rosetta and Windows stay on 0.9.1.
- **Pi is no longer bundled.** If any session, job or partition uses `pi`,
  install the Pi CLI and check `pi --version` on the daemon's PATH first.
  Without it, Pi sessions refuse their turns.
- **Remote management is gone.** `ALADUO_DAEMON_HOST` and `ALADUO_REMOTE_PORT`
  are ignored with a warning, and `duoduo daemon token new` no longer exists.
  Clients that manage this host through that listener lose the connection at
  the restart. Manage the host from the host itself or over SSH. Local channels
  and `duoduo dashboard share` are not affected. Keep `ALADUO_DAEMON_URL` and
  `ALADUO_DAEMON_TOKEN` if this machine is a client of a pre-0.10 daemon.
- **Upgrade the daemon and the Feishu channel together.**
- **Proxied Claude.** With `ANTHROPIC_AUTH_TOKEN` and a custom
  `ANTHROPIC_BASE_URL`, Claude Code no longer also sends the token as
  `x-api-key`. If the proxy answers 401, set `ANTHROPIC_API_KEY`,
  `apiKeyHelper` or a custom header.

After the upgrade:

- **Restart once more on macOS.** When a 0.9 CLI ran the upgrade, launchd still
  starts the daemon through Node. When the daemon is healthy, run
  `duoduo daemon restart -r "start the kernel directly"` with the new CLI.
  Privacy grants given to `node` must be given again to **DuoDuo**
  (`duoduo-runtime-admin` → "Full Disk Access on macOS").
- **The new daemon refuses to start and names `run/locks/daemon-writer.json` and
  `run/daemon.sock`.** A 0.9 daemon that was killed left them. The upgrade and
  `duoduo daemon start` / `restart` remove them when that daemon is dead. Remove
  them by hand only after confirming that no daemon runs on that runtime
  directory and no supervisor is about to start one.

Tell the user what differs:

- A Claude session with no model set can move to Opus 5.6 or Sonnet 5.6, which
  start at medium effort. An effort or auto-compact window saved for 5.5 does
  not carry over. Set model or effort explicitly to keep the old ones.
- `duoduo session archive` leaves the chat's settings in place, so the next
  message starts a new session instead of asking for setup. The main session is
  refused. To unbind a Feishu chat, use the reset script of
  `duoduo-channel-admin`. A copy of that script from before 0.10 does not move
  the settings, so refresh the skill.
- `/setup` in a bound group can change the project and the runtime, not only the
  mention rule.

## Claude Code on native daemon builds

The kernel uses the Claude Code package installed with it. A separately
installed `claude` is used only when `CLAUDE_CODE_EXECUTABLE` selects it, and a
broken value there makes Claude unavailable; nothing else is tried.

`duoduo upgrade <installed-version>` keeps duoduo's version and lets npm resolve
a newer compatible Claude Code patch. Without a version the command also upgrades
duoduo. A running Claude process keeps its executable until it exits. No
`/clear` is needed.

duoduo sets these to `1` in every Claude process it starts:
`CLAUDE_CODE_DISABLE_AUTO_MEMORY`, `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC`,
`DISABLE_TELEMETRY`, `DISABLE_ERROR_REPORTING`. An `env` entry for the same key
in a Claude settings file the session loads still wins, so look there if auto
memory is active.

If the daemon cannot find Claude Code, check the override, the service
environment and the optional platform package. Then resend any message marked as
unexecuted; an unstarted one-time job stays scheduled. More in
[runtime settings](../../duoduo-runtime-admin/references/runtime-settings.md).

## Subconscious prompts are NOT auto-upgraded

An upgrade adds missing files under `<kernel>/subconscious/` and never changes
existing ones, because partitions edit their own prompts and users add their
own. After an upgrade every shipped partition still runs its old prompt.

Mention this when the release notes name a partition prompt change, or when the
user asks why behaviour did not change. The refresh is opt-in, and a plain copy
loses the host's schedule and model settings: follow
[subconscious-refresh.md](../../duoduo-runtime-admin/references/subconscious-refresh.md).

## Refresh these skills

The skills come from the GitHub repo. The npm package does not contain them, so
no upgrade path changes them, and old skills name commands the new CLI no longer
has. When the version changes, offer to refresh; do not do it silently.

```bash
npx -y skills add https://github.com/openduo/duoduo --global --all </dev/null
```

- Without `</dev/null` the installer can wait forever on a menu over SSH.
- `--skill <name>` can hang on the same menu. `--all` does not.
- Skills land in `~/.agents/skills/`. New sessions pick them up without a
  restart.

## Verify

```bash
duoduo --version
duoduo daemon status      # healthy: yes, and the same version
duoduo channel list       # package version and running state
```

- `duoduo channel list` shows the version **on disk**. A channel that was not
  restarted still runs the old code: `stop`, then `start`.
- If the daemon reports an older version than `duoduo --version`, compare
  `which duoduo` with `npm root -g`. If the prefixes differ, run
  `duoduo upgrade <version>`. If they agree, restart once more with a reason.
- A codex session keeps the tool list it started with. If the release changed
  duoduo's agent tools, its owner has to send `/reset`, which drops its history.

## Recover

- Daemon does not start: `duoduo daemon logs`. Never start a second daemon on the
  same runtime directory.
- Channel does not start: `duoduo channel <kind> logs`.
- Feishu symptoms: `duoduo-channel-admin` →
  [diagnose-feishu.md](../../duoduo-channel-admin/references/diagnose-feishu.md).
