# Diagnose a Feishu channel

For a second app add `--instance <name>` to every `duoduo channel feishu` command.
Its keys are in `~/.config/duoduo/feishu.<name>.env`, not in `.env`.

Contents:

- [Card click does nothing, or error 200340](#card-click-does-nothing-or-error-200340)
- [`/setup` or a card click is refused](#setup-or-a-card-click-is-refused)
- [The bot replies 「抱歉，您没有权限与此机器人对话…」](#the-bot-replies-抱歉您没有权限与此机器人对话)
- [Strangers can use the bot](#strangers-can-use-the-bot)
- [Old context after a reset](#old-context-after-a-reset)
- [Wrong project after two people clicked](#wrong-project-after-two-people-clicked)
- [The owner DM lost its lock](#the-owner-dm-lost-its-lock)
- [Messages arrive, no answer](#messages-arrive-no-answer)
- [Product bug](#product-bug)

## Card click does nothing, or error 200340

```bash
duoduo channel feishu stop
duoduo channel feishu doctor      # refuses to run while the channel runs
duoduo channel feishu start
```

`doctor` prints what has to be checked by hand in the developer console, because
Feishu has no API for it: event `im.message.receive_v1` (事件配置), card callback
`card.action.trigger` over the long connection (回调配置), and a **released** app
version. A saved change that is not released has no effect. After the release the next
click works without a restart.

If all of them are right, search `duoduo channel feishu logs` for
`card.action.trigger` and a stack trace after it. A handler that crashes or takes
longer than about 3 seconds gives the same error.

## `/setup` or a card click is refused

| Text | Meaning |
| --- | --- |
| "This is the owner's DM, bound to …" | intended: the owner DM is locked. Only the [reset script](reset-feishu-session.md) unbinds it |
| "/setup can only be run by the user who originally bound this group." | that person is `bound_by` in the descriptor |
| "Setup failed: not authorized to rebind this channel." | an old card: someone else has bound the group since. The person in `bound_by` sends `/setup` for a new card |
| "/setup is not available: … FEISHU_GROUP_CMD_USERS is not set.", "You are not on the FEISHU_GROUP_CMD_USERS allowlist" | the descriptor has no `bound_by`; add the open_id to that key |
| a runtime change is refused, with session names | those sessions hold history of another runtime: `/clear` the live one, `duoduo session archive` the others, press Start again |

If the owner gets a card in their own DM, `bound_by` in
`<runtime_dir>/var/channels/feishu-<chat_id>/descriptor.md` differs from the
configured owner.

## The bot replies 「抱歉，您没有权限与此机器人对话。…」

The access policy refused the message. Read the startup line
`[policy] effective access policy` in the log and the warnings after it. An empty
allowlist names the env file to edit. An invalid policy value names the key and is
treated as `allowlist`. Add the open_id or chat_id as described in
[feishu.md](feishu.md#access-policy), then restart that instance.

## Strangers can use the bot

`FEISHU_DM_POLICY` is `open` or `pairing`, or it is missing on the default instance,
which means `open`. The same holds for `FEISHU_GROUP_POLICY` in groups. Set the keys
as in [feishu.md](feishu.md#access-policy) and restart the channel. A DM that a
stranger already opened keeps its session: archive it, or reset the chat.

## Old context after a reset

The session was archived or its files were moved by hand, and the plugin still
watches the old session. Use the [reset script](reset-feishu-session.md), then `stop`
and `start` the channel.

## Wrong project after two people clicked

Two first-time clicks at the same moment in an unbound group: the later one wins. The
person in `bound_by` sends `/setup` and chooses the right project.

## The owner DM lost its lock

`FEISHU_BOT_OWNER` is missing or misspelled in the env file. Restore it and restart
the channel. If the DM was rebound meanwhile, run the reset script.

## Messages arrive, no answer

1. `duoduo channel feishu status`: is every instance running?
2. `duoduo channel feishu forward [--instance <name>]`: is the chat forwarded, and to
   whom? For `forwarded mention not delivered` or `forwarded mention notify failed`
   in the log, use the table in [feishu-forward.md](feishu-forward.md#diagnose).
3. Only messages without `@` get no answer: the app lacks a scope, see
   [feishu.md](feishu.md#groups-without-bot).

## Product bug

Likely when `doctor` is clean, `card.action.trigger` arrives without a handler error,
the descriptor is right, and the behaviour returns after a reset and a new bind. See
[issue-reporting.md](../../duoduo-admin/references/issue-reporting.md).
