# Diagnose a Feishu channel

Contents:

- [Decision tree](#decision-tree)
  - [Symptom: card click does nothing / shows error 200340](#symptom-card-click-does-nothing--shows-error-200340)
  - [Symptom: "Setup failed: channel already configured (stale card)"](#symptom-setup-failed-channel-already-configured-stale-card)
  - [Symptom: "/setup does nothing on my DM" or "This is the owner's DM, bound to …"](#symptom-setup-does-nothing-on-my-dm-or-this-is-the-owners-dm-bound-to-)
  - [Symptom: "Bot responded with old conversation context after I reset"](#symptom-bot-responded-with-old-conversation-context-after-i-reset)
  - [Symptom: the bot replies 「抱歉，您没有权限与此机器人对话。如需访问，请联系管理员。」](#symptom-the-bot-replies-抱歉您没有权限与此机器人对话如需访问请联系管理员)
  - [Symptom: "Strangers can DM my bot and it responds"](#symptom-strangers-can-dm-my-bot-and-it-responds)
  - [Symptom: "Group /setup shows compact card but I want to change project"](#symptom-group-setup-shows-compact-card-but-i-want-to-change-project)
  - [Symptom: "Group bound to wrong project after we both clicked"](#symptom-group-bound-to-wrong-project-after-we-both-clicked)
  - [Symptom: "My bot lost its owner DM after I edited .env"](#symptom-my-bot-lost-its-owner-dm-after-i-edited-env)
  - [Symptom: a chat of a second app, or a forwarded chat, does not answer](#symptom-a-chat-of-a-second-app-or-a-forwarded-chat-does-not-answer)
- [When to escalate to a product bug](#when-to-escalate-to-a-product-bug)

Load this file when the user reports Feishu bot behaving unexpectedly
and the symptom isn't obvious. Walk the tree top-down; take the
first match.

## Decision tree

### Symptom: card click does nothing / shows error 200340

1. Check subscription & release state first:
   ```bash
   duoduo channel feishu stop
   duoduo channel feishu doctor
   ```
2. `doctor` walks three invisible layers (subscription enabled / app
   released / encryption config). Fix whichever it flags.
3. If `doctor` reports clean, grep `duoduo channel feishu logs` for
   `card.action.trigger` frames and handler stack traces — the
   handler might be crashing or exceeding Feishu's ~3s response
   budget.

### Symptom: "Setup failed: channel already configured (stale card)"

The click used a card that was rendered before someone else bound
the channel. Resolution: have the user send `/setup` to get a fresh
card. This error is a v0.5 guard, not a bug.

### Symptom: "/setup does nothing on my DM" or "This is the owner's DM, bound to …"

This is owner-DM refusal by design. Check:

1. Read the descriptor:
   ```bash
   cat ~/.aladuo/var/channels/feishu-<chat_id>/descriptor.md
   ```
2. If `bound_by` matches `FEISHU_BOT_OWNER` (or
   `FEISHU_ALLOW_FROM[0]` when `FEISHU_BOT_OWNER` unset), it's the
   locked owner DM. To rebind it, run the reset script —
   there's no in-chat path. (Moving the main role is separate and
   needs no reset: `duoduo-runtime-admin` → `references/main-session.md`.)
3. If `bound_by` does NOT match the current owner, the descriptor
   drifted (zero-config era or stale env). The owner's `/setup`
   should already route to the secondary card — verify by having
   them try.

### Symptom: "Bot responded with old conversation context after I reset"

Ingress / outbox / replay artifacts persisted across the naive reset.
Use the full reset script:

```bash
bash scripts/reset-feishu-session.sh --channel-id feishu-<chat_id>
duoduo channel feishu stop && duoduo channel feishu start
```

The script archives each matched session (session, ingress and outbox
artifacts), then moves the chat's settings, all to `var/<kind>-archive/`
siblings (reversible via `mv`). See
[reset-feishu-session.md](reset-feishu-session.md) for what it does
and why each step matters.

### Symptom: the bot replies 「抱歉，您没有权限与此机器人对话。如需访问，请联系管理员。」

The access policy denied the message, so that policy is `allowlist`: set
explicitly, an invalid value, or a named instance with the key missing (a
missing key means `open` on the default instance since v0.8.10). A DM is
admitted only from `FEISHU_BOT_OWNER` or an open_id in
`FEISHU_ALLOW_FROM`; a group message only from a chat in
`FEISHU_ALLOW_GROUPS` or a sender in `FEISHU_ALLOW_FROM`. The check runs
before the @mention check, so an unlisted group gets this reply to every
message the bot receives there.

Read the startup line `[policy] effective access policy` in
`duoduo channel feishu logs [--instance <name>]`. It carries the policies
and `allowFromCount`, `allowGroupsCount`, `botOwnerSet`. Warns follow it:

- an empty allowlist: the warn names the env file to edit;
- an invalid policy value: the warn names the key and the value used instead
  (`allowlist`), but no file — check `.env` or `feishu.<name>.env` yourself.

For a named instance the keys live in
`~/.config/duoduo/feishu.<name>.env`; they are not inherited from `.env`,
and open_ids differ per app. Fix: add the ids, then restart that instance.

### Symptom: "Strangers can DM my bot and it responds"

`FEISHU_DM_POLICY` is `open` or `pairing` (pairing currently behaves as
open), or it is unset on the default instance, where a missing key means
`open` since v0.8.10. With no owner configured (zero-config), any first DM
sender auto-spawns an owner-style DM session (it never becomes the main
session in this mode).
Fix:

```bash
# in ~/.config/duoduo/.env
FEISHU_BOT_OWNER=ou_yourOpenId
FEISHU_ALLOW_FROM=ou_you,ou_friend,…
FEISHU_DM_POLICY=allowlist
```

Then restart:

```bash
duoduo channel feishu stop
duoduo channel feishu start
```

If a stranger already auto-spawned the descriptor, their open_id is
NOT stamped as `bound_by` (zero-config omits it). The descriptor is
safe to continue using — but reset + re-bind if the project choice
was wrong.

### Symptom: "Group /setup shows compact card but I want to change project"

The host runs a version older than 0.10.0, where a bound group's card changes
only the mention rule; reassigning the project there takes the reset script.
From 0.10.0 `/setup` shows the full card with the current values preselected:

- Another project is another session. The previous one keeps its alias, jobs
  and reminders, and picking its project again returns to it.
- A runtime change is refused while a session of the chat holds history of
  another runtime. The refusal names the sessions: `/clear` the live one,
  `duoduo session archive` the others, then press Start again.

### Symptom: "Group bound to wrong project after we both clicked"

Known v0.5 limit: concurrent first-time clicks race. The later writer
wins. Fix: reset + bind deliberately (one operator clicks, others
wait).

### Symptom: "My bot lost its owner DM after I edited .env"

Check whether `FEISHU_BOT_OWNER` is currently set:

```bash
grep FEISHU_BOT_OWNER ~/.config/duoduo/.env
```

If the line is missing/typo'd, the owner-DM refusal gate lifted. The
DM may have been reassigned via `/setup`. Recovery:

1. Restore `FEISHU_BOT_OWNER` in `.env`
2. `duoduo channel feishu stop && duoduo channel feishu start`
3. If the descriptor was rewritten in the unlocked window, run the
   reset script

### Symptom: a chat of a second app, or a forwarded chat, does not answer

Name the instance in every command (`--instance <name>`). Check
`duoduo channel feishu status` (lists every instance), then
`duoduo channel feishu forward --instance <name>` (is the chat
forwarded, and to whom), then the instance log for
`forwarded mention not delivered` (the chat also got a "This message was not
delivered" reply) or `forwarded mention notify failed`. The full table is in
[feishu-forward.md](feishu-forward.md) → Troubleshooting.

## When to escalate to a product bug

Treat as a likely duoduo bug (and prepare a public issue) if all of
these hold:

- `doctor` reports clean on the dev console side
- logs show `card.action.trigger` frames arriving but no handler error
- `descriptor.md` looks correct for the user's intent
- reset + re-bind reproduces the same wrong behavior

See [../../duoduo-admin/references/issue-reporting.md](../../duoduo-admin/references/issue-reporting.md).
