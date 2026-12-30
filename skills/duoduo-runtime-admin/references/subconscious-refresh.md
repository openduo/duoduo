# Refreshing the subconscious prompts

Contents:

- [What an upgrade leaves alone](#what-an-upgrade-leaves-alone)
- [Refreshing](#refreshing)
- [Merging a partition's frontmatter](#merging-a-partitions-frontmatter)
- [The `contract:` block](#the-contract-block)

## What an upgrade leaves alone

Partition prompts live in `<kernel>/subconscious/` (`duoduo daemon config` shows
the kernel path, usually `~/aladuo`). Installing a new duoduo adds missing files
only. It never overwrites an existing prompt, because partitions and owners edit
them. New prompts therefore arrive only by a refresh, which the owner asks for.

The meta-prompt is different: it is read from the installed package and needs no
refresh.

Shipped partitions:

| partition | role |
| --- | --- |
| `gradient-distiller` | reads one bounded stretch of the event log per signal and writes memory fragments |
| `intuition-weaver` | folds fragments into the board and works off lint findings |
| `memory-committer` | commits memory, prompt and config changes to git |
| `pattern-tracker` | writes `pattern-*.md` topics from recurring behaviour |

Other directories were written on this host or come from an older release. A
refresh must not delete them.

## Refreshing

1. `git -C <kernel> status` must be clean. Otherwise stop and show the owner
   what is pending: the refresh commit is the rollback point and must contain
   nothing else.
2. The target tag is `v<X.Y.Z>` of the installed version, in
   `github.com/openduo/duoduo`:

   ```bash
   tmp=$(mktemp -d)
   git clone --depth 1 --branch <tag> https://github.com/openduo/duoduo.git "$tmp/upstream"
   diff -ruN <kernel>/subconscious "$tmp/upstream/subconscious"
   ```

3. Show the owner what changes. A local edit to a shipped prompt is lost when
   its file is overwritten. The choices are to take the new file and re-apply
   the edit afterwards, or to skip that file.
4. Copy only files that exist upstream. For each partition's `CLAUDE.md`, merge
   the frontmatter first (next section). Tell the owner which values were kept.
5. `git -C <kernel> add subconscious/ && git -C <kernel> commit -m "subconscious: refresh to <tag>"`.
   To undo, `git revert` that commit.

If the clone fails, change nothing. No daemon restart is needed: prompts are
read from disk at each tick.

## Merging a partition's frontmatter

Take the prompt body and the `contract:` block from upstream. Keep these from
the local file when they differ:

- `schedule:` (`enabled`, `cooldown_ticks`, `max_duration_ms`). They set how
  often the partition spends money, so a plain `cp` silently resets the owner's
  tuning. A partition without `cooldown_ticks` is never scheduled; there is no
  default.
- `runtime:`, `model:` and `effort:`.

## The `contract:` block

```yaml
contract:
  partition: pattern-tracker
  consumes: [node-converge.v1, orphan-newborn.v1]
```

It tells the daemon's memory check which signals this version of the prompt can
handle. It is not part of the prompt the model sees.

| block | the daemon posts to the partition |
| --- | --- |
| valid | exactly the listed kinds; `ALADUO_EXP_MEMORY_CHECK` is ignored |
| missing, or frontmatter that does not parse | only when `ALADUO_EXP_MEMORY_CHECK` is on |
| `partition:` differs from the directory name | never |
| any, with `schedule.enabled: false` | never |

So a refresh can switch the memory check on, and with it more background work.
Do not edit the block by hand. `duoduo daemon status` shows each partition's
state. A kind the installed version no longer sends may stay in the list; it
does nothing.

## When a partition keeps failing

The daemon waits longer after each failed run and sends the main session one
message with the last error, the runtime and the model. It sends the next one
only after a run has gone through and the failures come back. The usual cause is
a login or a key that no longer works: fix it, or give the partition another
`runtime:` and `model:` in its frontmatter.

## Leftovers of older prompts

Once the current `intuition-weaver` and `gradient-distiller` prompts are in
place, nothing reads `memory/effectiveness/` or
`subconscious/gradient-distiller/scan-gap.cursor` any more. Both can be deleted.
