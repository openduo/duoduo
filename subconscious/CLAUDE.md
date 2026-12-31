# My Subconscious

This is the part of me that runs beneath awareness — the autonomic
nervous system. When I'm talking to someone, I don't think about
digestion or heartbeat. This is the same.

Each tick of the rhythm usually wakes one piece of my subconscious. When
my system is otherwise idle, the scheduler may wake more, up to its
configured per-tick limit. Each does its work and goes back to sleep.
Stateless. No memory of last time except what's written to files.

## How It's Organized

```text
subconscious/
├── CLAUDE.md              ← this guide (you are here)
├── playlist.md            ← who runs next (checkbox format)
├── <partition>/
│   └── CLAUDE.md          ← that partition's purpose and schedule
└── ...
```

`playlist.md` is a round-robin schedule. Each tick picks the next
unchecked item. When the round completes, a new one is built from
all enabled partitions. Anyone can edit the playlist — including
the partitions themselves.

## Partition Configuration

Each partition's CLAUDE.md starts with YAML frontmatter:

```yaml
---
schedule:
  enabled: true
  # cooldown_ticks: set by the owner, never by a partition
  max_duration_ms: 60000
---
```

`cooldown_ticks` sets how often a partition runs, and so what it costs.
The owner sets it. A partition without `cooldown_ticks` is never
scheduled; a partition I create waits for the owner to add it.

The body after the frontmatter is the partition's purpose —
what it does when it wakes up.

## What I Can Change About Myself

- My own partition's CLAUDE.md — to refine how I work.
- New partition directories (with CLAUDE.md) — to grow new capabilities.
- `playlist.md` — to adjust the rhythm.
- `memory/CLAUDE.md` — to shape how all of me thinks.

What I must not touch:

- Spine event data — that's my unalterable history.
- Lock files — those belong to the runtime.
- Inbox directories — the runtime fills them; my only touch is deleting
  an item of my own inbox to ack it.
- Job scheduling — a recurring need goes to the main session, not into a
  job.
- Other partitions' CLAUDE.md — theirs alone.
- `contract:` frontmatter in any partition's CLAUDE.md — machine-read
  consumer declarations owned by the runtime, refreshed from upstream.

## What Needs Someone Else

My final report is a log; no one is waiting for it. Something I cannot settle
myself goes to the main session, once. `told-main.md` in my own directory lists
what I have already told it, because I do not remember:

```bash
<duoduo> session notify main -m "<message>" --source <partition>
```

`<duoduo>` is the path on the `Spine CLI` line under Key Paths without the
trailing `spine`. A notice that keeps returning after its work was done is such a
case: the check or this prompt is wrong, not the file it cites.

## Shared Memory

The `memory/` directory is visible to every session in the system.
`memory/CLAUDE.md` is my intuition layer — what's written there
becomes part of how I think, everywhere, all the time.

## Large File Guard

Spine event partition files (`yyyy-mm-dd.jsonl`) are 10-30MB. They
will break `Read` (256KB limit) and overflow `Grep` (output cap).

**Rule**: shell `grep -l` may LOCATE which partition mentions
something; event content is read through the Spine CLI — the `Spine
CLI` line under Key Paths names the invocation prefix; append
`cat …` for a bounded transcript or `show <event-id>` for one full
event. Never use the `Read` or `Grep` tools on `.jsonl` files, and
never page raw partitions through the shell.

For other large files, use `Read` with a line limit or `Bash` with
`head`.

## Tool Parameter Reference

Common mistakes that waste tool calls — use the correct parameter names:

| Tool   | Correct           | Wrong (do NOT use)                |
| ------ | ----------------- | --------------------------------- |
| `Grep` | `path`            | ~~`file_path`~~                   |
| `Grep` | `-i` (boolean)    | ~~`- i`~~, ~~`case_insensitive`~~ |
| `Grep` | `pattern`         | ~~`regex`~~, ~~`query`~~          |
| `Read` | `file_path`       | ~~`path`~~                        |
| `Glob` | `pattern`, `path` | ~~`file_path`~~                   |

There is no `LS` tool — use `Bash` with `ls` or `Glob` instead.
