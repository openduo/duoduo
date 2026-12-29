# Unbind a Feishu chat (reset script)

Contents:

- [Is this the right tool](#is-this-the-right-tool)
- [Run it](#run-it)
- [What it does](#what-it-does)
- [Flags](#flags)
- [Undo](#undo)

## Is this the right tool

| The user wants | Do |
| --- | --- |
| a fresh conversation, same model, effort and alias | `/clear` in the chat |
| to retire one session; the next message starts a new one under the same settings | `duoduo session archive <session_key>` |
| another workspace, runtime or mention rule for a group | `/setup` in the group |
| the chat as if it had never been bound | this script |
| the main role on another session | `duoduo-runtime-admin` → `references/main-session.md` |

## Run it

```bash
bash scripts/reset-feishu-session.sh --channel-id feishu-<chat_id> --dry-run
bash scripts/reset-feishu-session.sh --channel-id feishu-<chat_id>
duoduo channel feishu stop && duoduo channel feishu start
```

**The channel restart is required.** The plugin holds its subscriptions in memory and
writes the file back, so an edited file alone does not detach the old session, and
the bot goes on in the old conversation.

- Channel id: `feishu-<chat_id>`, for a named instance `feishu-<name>-<chat_id>`. It
  is the directory name under `<runtime_dir>/var/channels/`; `chatId` is also in the
  channel log.
- Named instance: add
  `--plugin-cache <runtime_dir>/plugins/channels/feishu/instances/<name>/cache`, and
  use `--instance <name>` on `stop` and `start`.
- Plugin on another host than the daemon: run the script on the daemon host with
  `--role daemon`, then on the plugin host with `--role plugin`, then restart the
  channel there.

## What it does

1. Daemon host: runs `duoduo session archive` for every session whose
   `source_channel_id` is this chat. The main session is taken last: its role is
   released, and given back if the archive is still refused.
2. When all are archived, moves `var/channels/<channel_id>/` (settings and message
   log) to `var/channels-archive/`.
3. Plugin host: removes the chat's entries from `watched-sessions.json`.

**Exit code 2 with sessions left:** the chat is still bound. A session that runs a
turn or has unread input is refused as `active`. Send `/cancel` in the chat and run
the script again. A 0.9 daemon also refuses an idle session until its process has
been reclaimed: wait, then run it again.

After a reset of the main chat, the first message in the owner's DM on the default
instance claims the main role again. If another chat held it, no session is main until
you name one.

Jobs are not touched. End them with `duoduo job archive <id>`.

## Flags

| Flag | Purpose |
| --- | --- |
| `--channel-id <id>` | required |
| `--role auto\|daemon\|plugin\|both` | which half to run. `auto` (default) runs what exists on this host |
| `--aladuo-home PATH` | the daemon's runtime directory, default `$HOME/.aladuo` |
| `--plugin-cache PATH` | the plugin's cache, default `$HOME/.cache/feishu-channel` |
| `--duoduo-bin PATH` | the `duoduo` CLI, when it is neither on PATH nor in `~/.duoduo-manager/bin/` |
| `--keep-descriptor` | archive the sessions and leave the chat bound. The main session is left alone (exit code 2): use `/clear` there. Needs duoduo 0.10: a 0.9 daemon archives the settings with the session |
| `--dry-run` | print the plan only |

## Undo

Nothing is deleted. Under `<runtime_dir>/var/`:

| Live path | Archive path |
| --- | --- |
| `sessions/<hash>/` | `sessions-archive/<hash>[.<ts>]/` |
| `ingress/<hash>/` | `ingress-archive/<hash>[.<ts>]/` |
| `outbox/replay/<key>.jsonl` | `outbox-archive/replay/<key>.<ts>.jsonl` |
| `outbox/<kind>/<file>.json` | `outbox-archive/<kind>/<file>.<ts>.json` |
| `channels/<channel_id>/` | `channels-archive/<channel_id>.<ts>/` |

`mv` them back. If the chat has been used since, move the new directory aside first.
Restart the daemon if the restored session does not appear. Nothing cleans the
archives up; delete them only when the user asks.
