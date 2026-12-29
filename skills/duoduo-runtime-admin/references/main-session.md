# The main session

Contents:

- [What it is](#what-it-is)
- [What lands there](#what-lands-there)
- [How a session becomes main](#how-a-session-becomes-main)
- [Who may change it](#who-may-change-it)
- [Moving main](#moving-main)
- [Two sessions aliased `main`](#two-sessions-aliased-main)

## What it is

The main session is the **channel** session whose alias is `main`. There is no
other setting, and at most one holder. It is the place a delivery goes when it
has no better target. It has the same tools as any channel session; its only
extra authority is over this role and over Feishu forwards. A job named `main`
is never the main session.

`duoduo session list` shows it in the `MAIN` column (`main since <time>`, or
`main? (ambiguous)` on every candidate). In `--json`: `main: "held" |
"candidate"` and `main_since`.

## What lands there

An explicit target always wins.

| delivery | when it goes to main |
| --- | --- |
| Job outcome | the job's owner session is missing, archived, or has had unread output for `ALADUO_NOTIFY_UNCONSUMED_HOURS` (default 1). The receipt names that owner. `job.fail` wakes main; `job.complete` waits for its next turn. If main is absent, ambiguous or unread, the outcome goes to the live owner; with no live owner, only to the log |
| `Notify` or `duoduo session notify` to `main` | always, resolved at delivery. There is no default target. With main absent or ambiguous the call fails |
| A Feishu chat forwarded to `main` | every mention in that chat; every message in a forwarded DM. See `duoduo-channel-admin`, `references/feishu-forward.md` |
| A setup-card request | someone in an unconfigured Feishu chat clicked "Hand to an existing session" |
| Role notices | when a session gains or loses the role |

## How a session becomes main

| situation | what happens |
| --- | --- |
| Feishu default instance with `FEISHU_BOT_OWNER` (or a first `FEISHU_ALLOW_FROM` entry): the owner sends the first DM | that DM session claims `main` if nobody holds it, and is told so |
| the same, but the owner's DM already exists and main is absent | it claims `main` when the default instance next starts, if exactly one such session exists. To trigger it now: `duoduo channel feishu stop && duoduo channel feishu start` |
| Feishu without a configured owner, a second Feishu/Lark app (`--instance`), or a host with only CLI, ACP, tether or ambient | never automatic; set it by hand. Until then, fallbacks behave as if there were no main |

```bash
duoduo session alias <key> main            # claim; refused as main_held when taken
duoduo session alias <key> main --move     # take it from the current holder
duoduo session alias <main_key> --clear    # leave the role empty
```

`--move` works only with the name `main`. Renaming the holder also empties the
role. `duoduo session archive` refuses the main session.

## Who may change it

| caller | result |
| --- | --- |
| the owner at their own terminal | allowed |
| the current main session, through Bash | allowed |
| any other session, or any session while main is absent | refused (`not_main`), with the command for the owner to run |
| a session that cannot be identified | refused (`no_caller`) |

If the owner's own terminal is refused because duoduo "could not tell whether
this command runs inside a session", the daemon was not started with
`duoduo daemon start`. Start it that way and repeat. `forward` and `send` from
such a terminal are refused for the same reason, without the hint.

## Moving main

1. The current main runs `duoduo session alias <new_key> main --move`. Both
   sessions are told.
2. The command moves only the alias. The old main sends its open requests,
   commitments and jobs to the new one with `Notify`.
3. Forwards to `main` follow the move. Forwards to a session key do not.

## Two sessions aliased `main`

Possible only on a host that set the alias twice before the role existed. While
it lasts, no session is used as main. `duoduo daemon status` prints
`main: ambiguous — N sessions are aliased main`. The owner fixes it from their
own terminal:

```bash
duoduo session alias <the_one_to_keep> main --move
```

Do not post the candidate list in a chat other people can read.
