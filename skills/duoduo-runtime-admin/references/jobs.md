# Jobs

Contents:

- [The job file](#the-job-file)
- [Schedules](#schedules)
- [Tools and prompt](#tools-and-prompt)
- [A script that wakes a job](#a-script-that-wakes-a-job)

The CLI verbs are in [SKILL.md](../SKILL.md#jobs).

## The job file

One Markdown file per job: `<runtime_dir>/var/jobs/active/<id>.md`, with its
state in `<id>.state.json` beside it. The body is the job's instruction. Edits
to either part take effect on the next run; the scheduler reads the file on
every scan (about once a minute).

```yaml
---
type: "job"
cron: "keepalive"
owner_session: "<session_key>"      # receives the outcome
cwd_rel: "my-monitor"
runtime: "grok"                      # claude | codex | grok | agy | pi
model: "<id>"                        # pi: provider/modelId
effort: "high"                       # optional
acceptance: "<how the job is judged done>"
stateless: true                      # optional
---
```

| key | behaviour |
| --- | --- |
| `cwd_rel` | a directory inside the daemon work dir, relative to it, that exists and contains a `CLAUDE.md`; otherwise creation fails. If the directory or its `CLAUDE.md` later disappears, each run fails. A file edited to a path outside the work dir is invalid (below). Without the key the job runs in a private workspace that persists across runs |
| `runtime` | omitted in the file: the host default. Omitted when a session creates the job: that session's runtime |
| `model`, `acceptance` | required when a session creates a job |
| `stateless` | a recurring job resumes the same conversation on every run and its context grows. `stateless: true` starts each run fresh. Refused with `keepalive` |

- The job's conversation is identified by its id, `cron` and `cwd_rel`.
  Changing any of them starts a fresh conversation, and the job's session key
  changes. The old session shows as an orphan in `duoduo session list --all`.
- A file whose frontmatter does not parse, that lacks `type: job`, or whose
  `cwd_rel` leaves the work dir is silently missing from `duoduo job list` and is not scheduled.
  `duoduo job read <id>` gives the reason.
- Creating a job never updates an existing one with the same id. To replace a
  job, archive it and create it again; the new one starts with fresh state and
  a fresh session.
- A successful result waits in the owner's inbox for the owner's next turn. It
  does not wake the owner. If a person needs the result at once, the
  instruction must say that the job calls `Notify`. A failure wakes the owner.
- A one-shot or `keepalive` run that fails before it starts is retried about
  every five minutes. A recurring job waits for its next time.

## Schedules

| `cron` | runs |
| --- | --- |
| `once` | on the next scan, then archived |
| `@in <duration>` | once after the delay, then archived |
| `@every <duration>` | on a fixed interval |
| 5-field cron, `@daily`, `@hourly`, … | at calendar times **in UTC**, not local time. When the conversion crosses midnight, the weekday field shifts too |
| `keepalive` | once, then dormant until a notification wakes it. Ends only with `duoduo job archive <id>` |

Durations join `<number><unit>` parts without spaces (`90m`, `2h30m`, `1d6h`;
units `s m h d w`). An invalid schedule is refused when the job is created. In
a hand-edited file it is not checked, and the job then never runs.

A one-shot can stay alive by scheduling its own next run with the
`RemindDuoduo` tool. If it ends a run without doing so, it is archived.

## Tools and prompt

A job file is the **instance** layer of the configuration. The **kind** layer,
for every job on the host, is `kernel/config/job.md`. The shipped file is all
comments, so it changes nothing until edited. It cannot set `runtime`: that comes
from the job file or the host default. Its Markdown body is added to
every job's prompt.

```yaml
prompt_mode: override
allowedTools: ["Bash"]
disallowedTools: ["mcp__some_server"]
claude:
  tools: ["WebFetch"]
```

- `allowedTools` auto-approves permissions. It does not add tools. A scheduled
  run has nobody to answer a permission prompt.
- `claude.tools` adds built-in tools to the core set. It cannot remove any, and
  only the claude runtime reads it.
- `disallowedTools` on claude acts only on `mcp__…` names.
- `prompt_mode: append` (the default) keeps the runtime's own agent prompt
  before duoduo's layers. `override` uses duoduo's layers alone; it works on
  claude, grok and pi. On codex the key has no effect, and creating a codex job
  with it is refused. On agy `override` is refused at creation and fails every
  run.

## A script that wakes a job

A source that is quiet most of the time does not need a model run per check. A
plain script on cron, launchd or a systemd timer polls it, and wakes a dormant
`keepalive` job only when something is new. Idle time then costs no model run.

```bash
duoduo session notify my-monitor -m "New items: $new_items"
```

- `-m` is required.
- A job's session is named after its id, so the id works as the target. Prefer
  it to the session key, which changes when the schedule or workspace is
  edited. After such an edit the session under the old key can stay behind and
  still accept a message, but the job no longer runs there. If the id is refused
  as `ambiguous`, use the current key from `duoduo job read <id>`.
- The script must run on the daemon's host: notify goes over the local socket.
- The job receives the text as a notification with a source label (`--source
  <label>`), not as a user message. Put the new data in the text, or a file
  path when it is large, so the job does not fetch it again.
- Exit code 2 means refused and nothing was delivered. Mark items as seen only
  after exit code 0, or a refusal loses them.
- The job keeps its conversation between wakes. Put the list of handled items
  in a file: the conversation is lost on `/clear`, a schedule edit or a
  re-created job.
- The job reaches the owner with `Notify` to `main`, or to a session key or
  alias written into its instruction.
