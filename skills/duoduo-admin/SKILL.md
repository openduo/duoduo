---
name: duoduo-admin
description: "Explain and manage a host-mode duoduo installation after onboarding. Use when the user asks how duoduo works, how stdio/daemon/channel/session fit together, where duoduo stores config and state, how to inspect current setup, how to upgrade duoduo itself, look at or control duoduo from a terminal (`duoduo console`), where something lives on disk (kernel_dir, runtime_dir, .env, descriptor.md), how to archive or recover a specific session (`duoduo session archive`, sessions-archive directory, restoring an archived session), or for broad 'configure duoduo' / 'fix my duoduo' requests that haven't narrowed to a specific channel or runtime setting yet. Also trigger for Chinese: 帮我理解 duoduo, duoduo 是怎么工作的, 看看我现在的 duoduo 配置, 帮我管理 duoduo, 在终端里看多多, 升级 duoduo, 升级要注意什么, duoduo 哪个路径存什么, 归档 session, 删掉 session, 恢复归档 session."
---

# Duoduo Admin

Take paths and active settings from `duoduo daemon config`, and state from
`duoduo daemon status`. Every install can use other directories than the
defaults. A machine that was never set up needs `duoduo` onboarding first.

| The user wants | Read |
| --- | --- |
| to know how the parts fit, where something is on disk, what a restart does, or which kernel runs | [references/host-mode-map.md](references/host-mode-map.md) |
| to upgrade, or to recover from an upgrade | [references/upgrade-playbook.md](references/upgrade-playbook.md) |
| to look at or control duoduo from a terminal | [references/console.md](references/console.md) |
| to report a bug or a docs gap | [references/issue-reporting.md](references/issue-reporting.md) |
| channels, Feishu, ACP, a chat's prompt or workspace | [../duoduo-channel-admin/SKILL.md](../duoduo-channel-admin/SKILL.md) |
| runtimes, models, `.env` settings, sessions, jobs, logs, the event log | [../duoduo-runtime-admin/SKILL.md](../duoduo-runtime-admin/SKILL.md) |

## Upgrade in short

```bash
duoduo --version
npm view @openduo/duoduo version
duoduo upgrade [version] [--wake <session-or-alias>]
```

- `duoduo upgrade` installs core and channel plugins, restarts the daemon and
  brings the running channels back. A bare `npm install -g` can write to another
  prefix than the running binary's, and it restarts nothing.
- From inside a session, use `duoduo upgrade` and not the manual steps: the
  restart ends your turn.
- These skills are not in the npm package. When the version changes, offer:
  `npx -y skills add https://github.com/openduo/duoduo --global --all </dev/null`

## Archive and recover a session

`duoduo session archive <session_key>` moves the session directory, its ingress
snapshots and its outbox records to `<runtime_dir>/var/<kind>-archive/`. Nothing
is deleted. The chat keeps its settings, and its next message starts a new
session.

| Refused as | What to do |
| --- | --- |
| `main` | it is the main session: `/clear` starts it over, or give the role to another session first |
| `active` | it runs a turn or has unread input: let the work finish, or `/cancel` a turn you mean to stop |

- To restore, `mv` the directories back. If there are timestamped entries, choose
  the right one. If the session has started again since, move its new directory
  aside first.
- If archive reports that a link target would change, leave the session in
  place. Look for links in the session directory and its `state.json` that
  depend on the path.
- Housekeeping, one cadence interval after the start and then regularly, deletes
  sent and failed outbox records and replay logs left at the live paths of an
  archived session. Pending replies are kept. A broken session link counts as
  live on 0.10; a 0.9 daemon deletes the records while the link is broken. Restore
  its target first and do not remove the link.
- To unbind a Feishu chat, archive is not enough: use the reset script of
  `duoduo-channel-admin`.

## Setup and failure behaviour

- **`duoduo onboard`** runs the setup wizard and exits; it never opens the chat.
  Without a TTY it takes its answers from environment variables, at least
  `ALADUO_CLAUDE_AUTH_SOURCE`. If one is missing it exits with code 2 and prints
  the full list on stderr: pass that list on. For `claude_code_local` the owner
  must have run `claude login` before.
- The wizard can finish with only a warning when Claude Code is unavailable.
  Check `CLAUDE_CODE_EXECUTABLE`, or restore the optional Claude platform
  package, before using Claude sessions.
- **`DUODUO_NODE_BIN`**: absolute path of the `node` that the `duoduo` wrapper
  uses. Set it when the caller resets PATH (`bash -lc`, a GUI app with its own
  Node).
- **`[duoduo:drain-error]`** at the start of a reply: the model turn failed, and
  the text has the original error. With a third-party compatible endpoint the
  usual cause is an unsupported `thinking` feature. Set
  `CLAUDE_CODE_DISABLE_ADAPTIVE_THINKING=1 CLAUDE_CODE_DISABLE_THINKING=1 DISABLE_INTERLEAVED_THINKING=1 MAX_THINKING_TOKENS=0`
  in `~/.config/duoduo/.env`, one per line, and restart the daemon.
- A turn never moves to another runtime when the chosen one is unavailable or
  misspelled; it is refused.
