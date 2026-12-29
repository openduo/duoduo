# Memory CLI (`duoduo memory`)

Contents:

- [`check`](#check)
- [Single lints](#single-lints)
- [`reclaim`](#reclaim)
- [Who receives a signal](#who-receives-a-signal)

The mechanical, model-free half of memory maintenance. It measures the memory
tree and posts `.pending` notes into partition inboxes; the partitions act on
them at their own ticks. It is left out of `duoduo --help` on purpose;
`duoduo memory --help` lists it.

## `check`

```bash
duoduo memory check --dry-run           # measure only
duoduo memory check [--limit=N] [--json]
```

Runs every lint and posts the worst finding of each class (`--limit`, default
1). It never deletes anything. The daemon runs the same lints before each tick
for the partitions that accept signals.

| line in the output | meaning |
| --- | --- |
| `board`, `entity`, `node` | entries that need converging |
| `gap` | the next stretch of the event log with no memory fragments yet, handed to `gradient-distiller` one bounded piece at a time |
| `fold` | some fragment is newer than the last `intuition-weaver` run |
| `board budget`, `board links`, `board headings` | the board is too long, has links that lead nowhere, or has headings |
| `activation` | which memory files are actually read |
| `orphan islands` | groups of files that nothing on the board leads to |
| `withheld <kind> → <partition>` | the partition does not accept that signal, with the reason |

## Single lints

```bash
duoduo memory board-lint | entity-lint | node-lint [--notify] [--limit=N]
```

Read-only, unlike `check`; `--notify` posts.

## `reclaim`

```bash
duoduo memory reclaim --tag=<id> --dry-run
duoduo memory reclaim --tag=<id>
```

**Destructive** and manual only. `--tag` is required.

| orphan | what happens |
| --- | --- |
| recent | a warning note to the partition that produced it |
| linked only by other orphans | a note to `intuition-weaver` |
| no inbound link, not on the board, 48 hours or older | the file is removed |

- A file git does not track yet is kept, silently, until `memory-committer` has
  committed it. The dry run lists it anyway. Outside a git repository nothing is
  removed.
- A file is spared when its producing partition cannot receive the warning
  (disabled, or its contract does not list it). `--force` overrides this.
- `reclaim` does not commit. `memory-committer` commits the removal on its next
  run.
- To recover a file: `git checkout HEAD -- memory/<path>` in the kernel
  repository before that commit, or `git checkout <commit>^ -- memory/<path>`
  after it. Edits made after the last commit are lost.

## Who receives a signal

A partition's `contract:` block decides which kinds it accepts; without one,
`ALADUO_EXP_MEMORY_CHECK` does
([subconscious-refresh.md](subconscious-refresh.md#the-contract-block)). A
disabled partition receives nothing. `--force` on any subcommand posts anyway.
