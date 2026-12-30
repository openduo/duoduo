---
name: duoduo-ultra
description: "What people mean when they ask duoduo to work like `ultra`: several copies of this conversation, each an equal with its own direction toward the goal, staying on it until it is settled. Use when someone says ultra, ultra 模式, 按 ultra 干, 分头探索, 多个方向一起推进, 派几个分身. Not for a hard goal on its own: a team costs several times one attempt, so it is the person who asks for it."
---

# Working like ultra

`ultra` is a mode of the Codex CLI. The main agent staffs the goal itself, without
being asked: each helper starts with the whole conversation, has the same model and
tools, owns one direction, and stays on it while results come in. People ask for it
because they get several serious attempts at the goal at once.

In duoduo a helper is a job with `cron: keepalive` and `fork: true` (duoduo 0.10.1 or
later). The job guide, `var/jobs/DUODUO.md` in the runtime directory, has the fields.

## What it is mistaken for

| What was built when someone asked for ultra | What they meant |
| --- | --- |
| Stages of one plan: one job writes, one checks, one repairs | A different idea about how to reach the goal per helper, carried from code to result |
| A written brief for a cheaper model | A fork. The corrections and dead ends in this conversation are what a brief leaves out |
| `once` jobs, with every judgement kept in this session | A helper that runs, reads its own failures and decides its next step, and that can be told more with `Notify` |
| Helpers reviewing each other | A measurement that decides |

The measurement is what makes it end: a check that can be run again and again, a
baseline to beat, and real records to hold the result against. A goal that comes
without one needs one first.

## How it differs from Codex here

- Forks start when your turn ends, so nothing happens while you wait inside it.
- A helper that finishes silently wakes nobody. It has to `Notify` you.
- Helpers share this session's directory. Two that edit the same file need a
  worktree each (`cwd_rel`).
- A helper can start `once` forks of itself for bounded pieces.
- Every fork reads the whole conversation. A `once` fork reads it from the cache on
  Claude and Codex, so it runs on your model and effort only. A `keepalive` fork on
  Codex reads it at full price once, and so does one on another model. Lookups and
  write-ups go to an ordinary job on a cheaper model.

What a helper reports is evidence for you to compare and combine. The person hears
from you when something important was found, or when the information available is
shown not to be enough.
