# Feishu channel operations

Plugin: `@openduo/channel-feishu`.

## Contents

- [Install and credentials](#install-and-credentials)
- [`/setup`: who gets what](#setup-who-gets-what)
- [Owner DM](#owner-dm)
- [Access policy](#access-policy), with [a new group](#a-new-group)
- [Groups without `@bot`](#groups-without-bot)
- [A message sent while a turn runs](#a-message-sent-while-a-turn-runs)
- [Files and voice notes](#files-and-voice-notes)
- [Process card](#process-card)
- [Card footer](#card-footer)

Other references: a second app [feishu-second-app.md](feishu-second-app.md);
forwarding, `send` and `ask` [feishu-forward.md](feishu-forward.md); symptoms
[diagnose-feishu.md](diagnose-feishu.md); unbinding a chat
[reset-feishu-session.md](reset-feishu-session.md).

## Install and credentials

```bash
duoduo channel install @openduo/channel-feishu
duoduo channel feishu start
```

`~/.config/duoduo/.env` needs `FEISHU_APP_ID` and `FEISHU_APP_SECRET`.

| App | Where to get it |
| --- | --- |
| Feishu, simplest | official bot: `https://open.feishu.cn/page/openclaw?form=multiAgent` |
| Feishu, manual | developer console: `https://open.feishu.cn/app` |
| Lark (international) | `https://open.larksuite.com/app`, and add `FEISHU_DOMAIN=lark`. Without it the channel talks to the China endpoints and the credentials are refused |

The owner writes the secret into the file from their own terminal (the handover in
[feishu-second-app.md](feishu-second-app.md#steps) works for `.env` too). If they
paste it into chat, write it to the file, warn once about the leak, and never
repeat the value.

## `/setup`: who gets what

First match wins.

| Chat | Bound? | Descriptor | Who | Result |
| --- | --- | --- | --- | --- |
| group | no | | any admitted sender | setup card; the workspace root (⌂) is offered and preselected |
| group | yes | has `bound_by` | that person | card with the current values preselected |
| group | yes | has `bound_by` | anyone else | text refusal |
| group | yes | no `bound_by` | listed in `FEISHU_GROUP_CMD_USERS` | the same card |
| group | yes | no `bound_by` | not listed | text refusal |
| DM | no | | the owner; anyone when there is no owner and the DM policy admits them | bound to the default workspace at once, no card |
| DM | no | | not the owner | card without ⌂ |
| DM | yes | `bound_by` is the owner | the owner | text refusal: "This is the owner's DM, bound to …" |
| DM | yes | anything else | any | card without ⌂ |

- The rule is checked again when the button is clicked, so an old card cannot get
  around it: "Setup failed: not authorized to rebind this channel."
- ⌂ is hidden in other people's DMs, because the workspace root shows every
  project.
- Another project is another session. The previous one keeps its alias, jobs and
  reminders, and choosing its project again returns to it.
- A runtime change is refused while a session of the chat holds history of
  another runtime. The refusal names the sessions: `/clear` the live one,
  `duoduo session archive` the others, then press Start again.
- The project list has the directories under the daemon's work dir that contain a
  `CLAUDE.md`.
- The card lists the runtimes the daemon found when it started. After installing
  a runtime CLI, restart the daemon to see it there. A Pi chat also needs
  `/model <provider>/<modelId>`: see
  [pi-runtime.md](../../duoduo-runtime-admin/references/pi-runtime.md).

## Owner DM

- The owner is `FEISHU_BOT_OWNER`, else the first entry of `FEISHU_ALLOW_FROM`.
  It is read when the plugin starts.
- The owner's first message binds the DM to the default workspace, with the kind's
  `runtime` from `config/feishu.md` if that runtime is available, else the first
  available one. The message itself is answered normally.
- The DM then stays bound there, so the owner always has a working control chat.
  Only the reset script unbinds it. If the owner setting is lost from the env file,
  this lock is gone after a restart and `/setup` can rebind the DM.
- **With no owner configured**, the first DM sender the policy admits gets such an
  unrestricted DM. `bound_by` is not stored, and the DM never becomes the main
  session. Under `allowlist` every DM is denied.
- On the default instance a configured owner's DM claims the main role when nobody
  holds it, also at every start. Named instances never claim it. Moving the role
  needs no reset: `duoduo-runtime-admin` → `references/main-session.md`.

## Access policy

| Key | Admits |
| --- | --- |
| `FEISHU_DM_POLICY=allowlist` | `FEISHU_BOT_OWNER` and `FEISHU_ALLOW_FROM` |
| `FEISHU_DM_POLICY=open`, `pairing` | every DM sender; the two behave the same |
| `FEISHU_GROUP_POLICY=allowlist` | groups in `FEISHU_ALLOW_GROUPS`; in any group, senders in `FEISHU_ALLOW_FROM`. `FEISHU_BOT_OWNER` alone does not reach groups |
| `FEISHU_GROUP_POLICY=open` | every member of every group the bot is in |
| `FEISHU_GROUP_POLICY=disabled` | no group |

**A missing key means `open` on the default instance and `allowlist` on a named
one.** An invalid value means `allowlist`. Use `open` for the first setup only. For
regular use:

```bash
FEISHU_BOT_OWNER=ou_…                # locks the owner DM, lets it claim main
FEISHU_DM_POLICY=allowlist
FEISHU_GROUP_POLICY=allowlist
FEISHU_ALLOW_FROM=ou_…,ou_…          # more DM senders; each may also use the bot in any group
FEISHU_ALLOW_GROUPS=oc_…             # every bound group that must keep working
FEISHU_GROUP_CMD_USERS=ou_…          # may run /setup in groups without bound_by
```

- Before switching to `allowlist`, list every group in use. Otherwise those groups
  stop working.
- A denied message gets
  「抱歉，您没有权限与此机器人对话。如需访问，请联系管理员。」. The access check runs
  before the mention check, so an unlisted group gets that reply to **every**
  message the bot receives there.
- To find an open_id, have the person write to the bot and read `senderId` in
  `duoduo channel feishu logs [--instance <name>]`. Open_ids differ per app.
- The startup line `[policy] effective access policy` in
  `duoduo channel feishu logs [--instance <name>]` shows the policies in force,
  `allowFromCount`, `allowGroupsCount` and `botOwnerSet`.

### A new group

Under group `allowlist`, ask the owner first: every member of a listed group can use
the bot there. Under `open` nothing below is needed.

1. Take the `chat_id` (`oc_…`) from the create response or from the chat.
2. Add it to `FEISHU_ALLOW_GROUPS` in the env file of the instance whose
   bot is in the group: `~/.config/duoduo/.env` for the default app,
   `~/.config/duoduo/feishu.<name>.env` for a named one (named instances
   inherit no `FEISHU_*` key from `.env`).
   - The key exists: append `,oc_…` to its value. Never drop an entry.
   - The key is absent: make sure the file ends with a newline, then add
     one `FEISHU_ALLOW_GROUPS=oc_…` line.
   - Never write a second `FEISHU_ALLOW_GROUPS` line.
   `duoduo-runtime-admin`'s
   [scripts/update_host_env.py](../../duoduo-runtime-admin/scripts/update_host_env.py)
   does both safely: read with `--file <env file> get FEISHU_ALLOW_GROUPS`,
   then write the full list with `--file <env file> set FEISHU_ALLOW_GROUPS
   <old>,oc_…` (`set` replaces the value in place).
3. Restart that instance (`duoduo channel feishu stop` + `start`, with
   `--instance <name>` for a named one); the lists are read at startup.
4. Check its startup line in `duoduo channel feishu logs [--instance <name>]`:
   `[policy] effective access policy` shows the new `allowGroupsCount`.

## Groups without `@bot`

`FEISHU_REQUIRE_MENTION=false`, or the unchecked "Require @" box in `/setup`, does
nothing by itself. Feishu delivers messages without a mention only when the app has
the sensitive scope `im:message.group_msg` (获取群组中所有消息). Without it nothing
arrives and no error is logged.

1. Developer console → Permissions → request `im:message.group_msg`. An admin has to
   approve it.
2. **Publish a new app version.** The scope is not live before that.
3. `duoduo channel feishu stop`, then `start`, and test without `@`.

## A message sent while a turn runs

A person's message sent while the chat's session is working joins that turn, whether
a person or a system event started it. A question it can answer now, the session
answers at once and goes on with the work:

```bash
duoduo channel feishu send [--instance <name>] --chat <chat_id> --reply-to <om_…> --text '<answer>'
```

- The channel supplies this command, with the ids filled in, on the line before
  the message. Use it as given. `--instance` appears for a named instance.
- The sent answer is already in the chat: leave it out of the final message.
  The result of the work still goes in the final message as usual. If nothing
  else is owed, end with Skip.
- A message that stops or changes the work is followed from the next step on;
  no separate confirmation is sent.
- Commands, reactions and messages from other bots get no such line.
- A codex session needs `ALADUO_CODEX_SANDBOX=danger-full-access` in
  `~/.config/duoduo/.env`, then a daemon restart: the default
  `workspace-write` sandbox does not let `send` or `ask` reach the channel. The
  setting removes the sandbox for every codex session on the host, so ask the
  owner before changing it.

## Files and voice notes

- Text and files in one message, or in the message it replies to, arrive as one
  input with the files' local paths. Folder attachments are not expanded.
- If the text arrives without its file, look in `duoduo channel feishu logs` before
  that message for `download+upload failed` or `empty media response`. If no
  download was tried, look at the raw `post`: files are in its top-level `files`
  field, not in the paragraphs.
- Outgoing attachments (`QueueOutboundAttachment`): `.opus` and `.ogg` become a
  voice note that plays in the chat; use them for speech. `.mp3` and `.wav` arrive
  as files, `image/*` as an inline picture, everything else as a file.

## Process card

`config/feishu.md` sets it for all Feishu chats, an instance descriptor for one:

```yaml
feishu:
  process_card: replace   # off (default) | replace | keep
```

| Value | What the chat sees |
| --- | --- |
| `off`, missing, or invalid (logged each turn) | the streaming card, with reactions per stage |
| `replace` | one card with the steps, which becomes the answer at the end |
| `keep` | the finished step card stays, and the answer comes as its own card that can be forwarded alone |

- The change applies to the next message, without any restart.
- Never put a credential in the `feishu:` block. Its contents are handed to the channel
  with every message.
- With the card on, a message gets one `Get` reaction, removed at the end, so the
  sender's phone rings once per turn.
- Titles: 「工作中」, then 「任务已完成」, or 「已停止」 after `/cancel`. Skip recalls
  the card.
- Only a person's message gets a process card. Wakes, notifications and job results
  arrive as plain text.
- The step panel cannot scroll or be limited in height: Feishu has no such option.

## Card footer

`↑in(cache%) ↓out · ctx N · model · $cost` appears when the reply ends. Parts the
runtime does not report are left out (Codex has no cost). A turn without usage has no
footer. There is no setting.
