# Usage ledger archive

`~/.aladuo/var/usage/<session_key>.jsonl` holds one append-only file per
session. duoduo never prunes it, so a long-lived host collects hundreds of MB.
Old files can be moved to a sibling directory while the daemon runs:

- The daemon reads only the `*.jsonl` files at the top level of `usage/`, on
  every `usage.get` call. No restart is needed.
- The archive is `var/usage-archive/<YYYY-MM-DD>/`, beside `usage/`, not inside
  it.
- Judge age by file mtime, which is the last append. A session that started
  long ago but is still in use has a fresh mtime.

```bash
cd ~/.aladuo/var
bucket="usage-archive/$(date +%Y-%m-%d)"
mkdir -p "$bucket"
find usage -maxdepth 1 -type f -name '*.jsonl' -mtime +14 -print0 | xargs -0 -I{} mv {} "$bucket"/
```

- Keep `-maxdepth 1` and `-name '*.jsonl'`: `usage/` also holds other files.
  `-print0` is needed because session keys contain `:`.
- An archived session that runs again starts a new file. If it writes between
  the `find` and the `mv`, its history is split over two files. Nothing is
  lost.
- To restore, `mv` the file back into `usage/`. If a new file with that name
  exists, append instead: `mv` would overwrite it.
- Space is freed only when the owner deletes the archive directory.

`duoduo session archive` does not move the session's usage file. The ledger is
meant to outlive the session.
