# Reset a Feishu channel's session state

Contents:

- [Where state lives](#where-state-lives)
- [The script](#the-script)
- [Finding the channel_id](#finding-the-channel_id)
- [Recovery — how to undo](#recovery--how-to-undo)
- [Why the restart is non-negotiable](#why-the-restart-is-non-negotiable)
- [What NOT to reset this way](#what-not-to-reset-this-way)

Use this when a chat has accumulated stale state and you want the next
`/setup` to behave as if the channel had never been bound. Common triggers:

- An experiment left behind sessions under the wrong runtime or workspace.
- A previous owner bound the channel with `bound_by`; the new owner wants a
  clean slate.
- A channel is bound to a workspace that no longer exists on disk.

To start one conversation over and keep the chat as it is, do not reset it:

| The user wants | Do |
| --- | --- |
| a fresh conversation, same model, effort and alias | `/clear` in the chat |
| to retire one session; the next message starts a new one under the same settings | `duoduo session archive <session_key>` |
| another workspace, runtime or mention rule for a group | `/setup` in the group |
| the chat as if it had never been bound | this script |

The script does three things:

1. On the daemon host, archive every session that points at the chat, one
   `duoduo session archive` per session_key.
2. When all of them are archived, move the chat's own directory (settings and
   message log) to `var/channels-archive/`.
3. On the plugin host, prune `watched-sessions.json` so the plugin stops
   re-subscribing to the old session_key, then print a restart reminder.

"Archive" literally: nothing is deleted, everything moves to a
`<name>-archive/` sibling so recovery is a `mv` back.

## Where state lives

| Host              | Path                                         | What it holds                            | Owner                     |
| ----------------- | -------------------------------------------- | ---------------------------------------- | ------------------------- |
| Daemon host       | `~/.aladuo/var/sessions/<hash>/`             | Session state.json, mailbox, inbox       | `duoduo session archive`  |
| Daemon host       | `~/.aladuo/var/ingress/<hash>/`              | Raw inbound message snapshots            | `duoduo session archive`  |
| Daemon host       | `~/.aladuo/var/outbox/<kind>/*.json`         | Outbound records (filtered by session_key)| `duoduo session archive`  |
| Daemon host       | `~/.aladuo/var/outbox/replay/*.jsonl`        | Reply replay log (one file per session_key)| `duoduo session archive`|
| Daemon host       | `~/.aladuo/var/channels/<channel_id>/`       | Chat settings (`descriptor.md`), message log | this script (moved last) |
| Feishu plugin host| `~/.cache/feishu-channel/watched-sessions.json` | Plugin's WebSocket subscriptions      | this script (file edit)   |

When daemon and plugin run on the same host (the common case), the
script's default `--role=auto` handles both. For a split deployment run
the script on each host with the matching `--role`.

## The script

`scripts/reset-feishu-session.sh --channel-id <id>` does the following,
skipping any step whose target does not exist:

1. **daemon host**: grep `~/.aladuo/var/sessions/*/state.json` for
   `source_channel_id == <channel_id>`. For each match, extract the
   `session_key` and call `duoduo session archive <key>`; the dashboard stops
   showing the session immediately. The main session is refused as `main`, so
   the script takes it last: when every other session is archived it releases the
   role with `duoduo session alias <key> --clear`, and gives it back if the
   archive is still refused. After the reset the first message in the owner's DM
   on the default instance claims the role again. If any other chat held it, no
   session is main until you name one (`duoduo-runtime-admin` → `references/main-session.md`).
2. **daemon host**: move `var/channels/<channel_id>/` to
   `var/channels-archive/<channel_id>.<timestamp>/`. If any session was not
   archived the script stops before this with exit code 2, and the chat stays
   bound. Run it again after `/cancel`.
3. **plugin host**: rewrite `~/.cache/feishu-channel/watched-sessions.json`,
   removing every entry whose `session_key` contains the chat OpenID.
4. **plugin host**: print a reminder to run `duoduo channel feishu stop && duoduo channel feishu start`.

### Flags

| Flag                    | Purpose                                                                 |
| ----------------------- | ----------------------------------------------------------------------- |
| `--channel-id <id>`     | Required. Shape: `feishu-oc_xxx`.                                        |
| `--role auto`           | Default. Detect which halves exist on this host and run those.          |
| `--role daemon`         | Only the sessions and the chat's settings.                              |
| `--role plugin`         | Only touch `~/.cache/feishu-channel/`.                                  |
| `--role both`           | Force both halves even if auto-detect would skip one.                   |
| `--aladuo-home PATH`    | Override the daemon-host root (default `$HOME/.aladuo`).                |
| `--plugin-cache PATH`   | Override the plugin cache root (default `$HOME/.cache/feishu-channel`). |
| `--duoduo-bin PATH`     | Absolute path to the `duoduo` CLI. Required when the binary is not on PATH (e.g. under the duoduo-manager install at `~/.duoduo-manager/bin/duoduo`). |
| `--keep-descriptor`     | Archive the sessions and leave the chat bound. The main session is left alone (exit code 2): use `/clear` there. Needs duoduo 0.10.0: an older daemon archives the settings together with the session. |
| `--dry-run`             | Print the plan without touching the daemon or filesystem.               |

### Typical invocations

Single host (daemon + plugin together):

```bash
bash reset-feishu-session.sh --channel-id feishu-oc_5713a942f1e8e60d34b0ca644e3478b1
duoduo channel feishu stop && duoduo channel feishu start
```

Split deployment:

```bash
# on the daemon host
bash reset-feishu-session.sh --channel-id feishu-oc_5713a942f1e8e60d34b0ca644e3478b1 --role daemon

# on the feishu plugin host
bash reset-feishu-session.sh --channel-id feishu-oc_5713a942f1e8e60d34b0ca644e3478b1 --role plugin
duoduo channel feishu stop && duoduo channel feishu start
```

duoduo-manager install (no `duoduo` on PATH):

```bash
bash reset-feishu-session.sh --channel-id feishu-oc_xxx \
  --duoduo-bin ~/.duoduo-manager/bin/duoduo
```

## Finding the channel_id

The channel_id is `feishu-<chat_id>`. Get the chat_id from:

- The setup card request URL / daemon logs
  (`[card-action] card.action.trigger received`).
- The plugin log entry `[bot] handleFeishuMessage entry chatId=…`.
- The existing `~/.aladuo/var/channels/` listing on the daemon host.

## Recovery — how to undo

Nothing is deleted, only moved. Each target has an archive
sibling under `~/.aladuo/var/`:

| Live path                              | Archive path                                          |
| -------------------------------------- | ----------------------------------------------------- |
| `var/sessions/<hash>/`                 | `var/sessions-archive/<hash>/[.<ts>]`                 |
| `var/ingress/<hash>/`                  | `var/ingress-archive/<hash>/[.<ts>]`                  |
| `var/outbox/replay/<key>.jsonl`        | `var/outbox-archive/replay/<key>.<ts>.jsonl`          |
| `var/outbox/<kind>/<file>.json`        | `var/outbox-archive/<kind>/<file>.<ts>.json`          |
| `var/channels/<channel_id>/`           | `var/channels-archive/<channel_id>.<ts>/`             |

To recover: `mv` the archive back to its live location. If the chat has been
used since, a new directory has the same name: move that one aside first. (The daemon does
not re-scan archived dirs, so you may need to restart it for the restored
session to become visible on the dashboard.)

To **permanently** delete: after you're confident you won't need the
state, `rm -rf ~/.aladuo/var/*-archive/`. Nothing in the daemon lifecycle
cleans this up for you — by design.

## Why the restart is non-negotiable

`watched-sessions.json` is read at plugin startup. The plugin caches the
list in memory and writes it back on each subscribe/unsubscribe. Editing
the file while the plugin is running does NOT detach the old subscription —
the in-memory map still maps the chat to the old session_key. Only a
restart forces the plugin to reload the pruned list.

## What NOT to reset this way

- A session that is running a turn or has unread input: `duoduo session
  archive` refuses it (exit code 2, `active`). Send `/cancel` in the chat and
  retry. Idle sessions are archived; on a daemon older than 0.10.0 an idle one
  is refused too until its process has been reclaimed.
- Sessions belonging to other channel kinds (stdio, ACP). The
  grep filter is scoped to one feishu channel_id; other kinds have
  different `source_channel_id` shapes and are not touched. To archive
  those manually, run `duoduo session archive <session_key>` directly.
- Jobs. Job sessions persist independently under `var/jobs/`; archive
  them with `duoduo job archive <id>`, which takes the job off the
  schedule and archives its session in the same call.
