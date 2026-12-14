# Subconscious Refresh

Contents:

- [Scope](#scope)
- [When to Use](#when-to-use)
- [Shipped Partitions](#shipped-partitions)
- [Preconditions](#preconditions)
- [Inspect Before Changing](#inspect-before-changing)
- [Executing the Refresh](#executing-the-refresh)
- [The `contract:` Frontmatter Block (memory-check consumer declaration)](#the-contract-frontmatter-block-memory-check-consumer-declaration)
- [After the Refresh](#after-the-refresh)
- [Common Situations](#common-situations)

Use this reference when the user wants to pull a newer version of the
subconscious partition prompts into their running duoduo installation,
or roll back to a specific tagged version.

## Scope

This procedure **only** touches `<kernel>/subconscious/` files that
come from the public repo (partition prompts + `playlist.md` +
`subconscious/CLAUDE.md`). It does not touch `memory/`, user data
under `var/`, user-created partitions that never existed in the
public repo, or agent-installed skills.

The kernel directory is duoduo's kernel — typically `~/aladuo/`,
but confirm with `duoduo daemon config` since operators can override
it.

## When to Use

- The user asks to "refresh" / "update" / "升级" / "同步" their
  subconscious / partition prompts.
- A new duoduo version was released and release notes mention
  subconscious prompt changes.
- The user wants to inspect the diff between their current
  subconscious and the published version of a given tag.

Do not run this for:

- Upgrading the duoduo daemon or channel packages — that is
  `npm install -g @openduo/duoduo@<version>` plus
  `duoduo daemon restart`, covered in the main admin skills.
- Editing partition prompts locally — that is a normal text edit
  plus `git commit` inside the kernel; no skill needed.

## Shipped Partitions

The 4 partitions shipped under `bootstrap/subconscious/` are:

| Partition | enabled | Role |
| --- | --- | --- |
| `gradient-distiller` | yes | Scan half of the gradient pipeline: dreams over one bounded day of the event log per `scan-gap` signal and distills line-referenced memory fragments. |
| `intuition-weaver` | yes | Settle half: folds accumulated fragments into the intuition board and works the board / entity / orphan lint debt. |
| `memory-committer` | yes | Commits memory/subconscious/config evolution to git. |
| `pattern-tracker` | yes | Detects behavioral patterns from fragments and writes `pattern-*.md` topics. |

A host upgraded from an earlier version may also carry partition
directories that no longer ship; daemon init retires those
automatically (disabled + marker, never deleted). See the upgrade
playbook in `duoduo-admin` → `references/upgrade-playbook.md`.

The meta-prompt lives in the npm package's `bootstrap/` directory and
is read at runtime — no `subconscious/` refresh is needed for
meta-prompt changes to take effect.

## Preconditions

Before doing anything destructive:

1. Confirm the kernel path and current duoduo version:

   ```bash
   duoduo daemon config
   duoduo --version
   ```

2. Confirm the kernel is a clean git tree:

   ```bash
   git -C <kernel> status
   ```

   If the tree is dirty, stop and surface the pending changes to the
   user. Refreshing on a dirty tree risks mixing unrelated edits into
   the refresh commit.

3. Confirm the user's intended target tag (default: the tag matching
   their installed duoduo version, e.g. `v0.5.0`). The public repo
   is `openduo/duoduo`; valid tags are `v<X.Y.Z>`.

## Inspect Before Changing

Always show the diff before overwriting. Agents should not destroy
local state silently — `memory-committer` is the only subconscious
layer that commits without asking, and even it skips trivial changes.

Typical shell sequence:

```bash
# Fetch only the subconscious tree for the target tag into a tmp dir.
tmp=$(mktemp -d)
git clone --depth 1 --branch <target-tag> \
  https://github.com/openduo/duoduo.git "$tmp/upstream"

# Diff against the kernel's current subconscious.
diff -ruN <kernel>/subconscious "$tmp/upstream/subconscious" | head -200
```

Summarize the diff for the user:

- Which partition prompts changed (added / removed / modified)?
- Are any user-authored partitions (present locally, absent upstream)
  going to be preserved? They should be — overwrite only files that
  exist upstream.
- Are there local changes to upstream files (user edited a shipped
  partition's CLAUDE.md)? If yes, those will be lost on overwrite.
  Ask the user explicitly before proceeding.

## Executing the Refresh

Once the user has approved:

1. Overwrite only files that exist in the upstream tag. Leave
   user-authored partition directories alone.

   ```bash
   # Rough sketch — adapt to the actual upstream layout. Copy each
   # path that exists upstream; do not rm -rf the whole directory.
   for path in $(cd "$tmp/upstream/subconscious" && find . -type f); do
     mkdir -p "$(dirname <kernel>/subconscious/$path)"
     cp "$tmp/upstream/subconscious/$path" "<kernel>/subconscious/$path"
   done
   ```

   **Frontmatter-aware merge (required for partition `CLAUDE.md` files).**
   A partition `CLAUDE.md`'s YAML frontmatter mixes two ownerships:
   `schedule:` keys (`enabled` / `cooldown_ticks` / `max_duration_ms`) are
   **user-tuned cost config** — they directly set how often the partition
   spends money — and the optional `runtime:` / `model:` / `effort:` keys
   are host-side tuning in the same ownership class (`effort` needs duoduo
   0.8.0+ and applies on the Claude runtime only) — while the prompt body
   and the `contract:` block are code-owned and must follow upstream. A blind wholesale `cp` of a
   partition `CLAUDE.md` silently reverts the user's cooldown tuning to
   the upstream baseline. From v0.9.1 a partition whose `schedule:` has no
   `cooldown_ticks` is not scheduled at all (there is no default), so a
   merge must never drop that key.

   So for each partition `CLAUDE.md` that exists on BOTH sides: take the
   upstream file, but if the local file's `schedule:` values differ from
   the upstream defaults (the user tuned them), re-apply the local
   `schedule:` keys — and any local `runtime:` / `model:` / `effort:` keys —
   onto the upstream frontmatter before writing. Body and `contract:`
   always come from upstream; keys the user tuned are preserved. Show the
   user which values were preserved.

2. Commit the result inside the kernel git repo:

   ```bash
   git -C <kernel> add subconscious/
   git -C <kernel> commit -m "subconscious: refresh to <target-tag>"
   ```

   This commit is the rollback point. The user can always
   `git revert` it if the refreshed prompts misbehave.

3. Clean up the temp clone:

   ```bash
   rm -rf "$tmp"
   ```

## The `contract:` Frontmatter Block (memory-check consumer declaration)

Official partitions shipped from upstream carry a `contract:` block in
their `CLAUDE.md` frontmatter:

```yaml
contract:
  partition: pattern-tracker
  consumes: [node-converge.v1, revise.v1, orphan-newborn.v1]
```

This is a **machine-read consumer declaration**, invisible to the
partition itself (frontmatter is stripped before the prompt reaches the
model). It tells the daemon's mechanical memory check which signal kinds
this version of the partition prompt knows how to consume. The gate rule,
per partition:

- **Valid declaration present** → it alone decides: the daemon posts a
  signal iff its kind is in `consumes`. The env flag is ignored. So
  **refreshing is what switches memory check on for a partition** — the
  declaration travels in the same file as the prompt it certifies.
- **No declaration (un-refreshed official, or user-custom partition)** →
  falls back to the legacy `ALADUO_EXP_MEMORY_CHECK` env flag during the
  transition: flag on → posted to as before; flag off → not posted to.
- **Broken/forged declaration** (unparseable frontmatter falls back like
  no-declaration; a `partition:` name that does not match the directory
  never does) and **disabled partitions** (`schedule.enabled: false`) →
  not posted to regardless of the flag.

Do not hand-edit the `contract:` block. `partition:` must equal the
directory name — the daemon treats a mismatch as unreadable and stops
posting (this is the guard against copying one partition's prompt into
another's directory). `duoduo daemon status` shows each partition's
contract state and declared kinds.

## After the Refresh

- Subconscious partitions reload their prompts from disk each tick.
  No daemon restart is required for prompt changes to take effect.
- The next cadence tick (up to one cadence interval away) will run
  the refreshed partitions. `duoduo daemon config` shows the
  current cadence interval.
- If the user regrets the refresh:

  ```bash
  git -C <kernel> revert <refresh-commit>
  ```

## Common Situations

**The user has edited an upstream partition's prompt.**
Their edit lives in the kernel git history. Refresh will overwrite
the current file. Offer two paths: (a) refresh now and the user
re-applies their edit in a follow-up commit; (b) skip the file (do
not copy it from upstream) and lose that file's upstream updates.
Most users want (a) — upstream wins, they port their edits forward.

**No network / git fetch fails.**
Surface the real error. Do not fall back to half-refreshed state.
Abort and leave the kernel untouched.

**Target tag does not exist.**
`git clone --branch` will fail cleanly. Ask the user for a valid
tag. Tags are listed at
<https://github.com/openduo/duoduo/releases>.
