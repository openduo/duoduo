# Channel lifecycle

For every channel plugin. Kind-specific behaviour is in that kind's reference.

## Commands

```bash
duoduo channel install @openduo/channel-<kind>        # from npm
duoduo channel install --from-path ./<plugin>.tgz     # local tarball; refused without the flag
duoduo channel list
duoduo channel <kind> start|stop|status|logs|doctor
```

- There is no `restart` verb. Use `stop`, then `start`.
- A Git URL or a source checkout cannot be installed. `--from-path` runs the
  tarball's code as a plugin of the daemon, so use it only for a file whose
  origin the owner knows.
- The Feishu channel can run several apps from one install. Each verb takes
  `--instance <name>`; `status` without it lists every instance. Without the flag
  `start` and `stop` act on the default instance only. See
  [feishu-second-app.md](feishu-second-app.md).

## Install only writes to disk

A running plugin keeps serving the old code after `install`. `status` then shows
the new version with the old pid. `stop` and `start` each running instance to
load the new code. A channel installed for the first time is `stopped`.

If `status` or `logs` shows a crash loop or no connection, read
`duoduo daemon logs` for the daemon's side.

## `doctor`

Feishu has it. It refuses to run while the plugin runs: `stop`, `doctor`, fix,
`start`.

## Credentials

They live in `~/.config/duoduo/.env`; a named Feishu instance has its own file.

| Edited keys | Restart |
| --- | --- |
| `FEISHU_*` and other channel keys | that channel (`stop`, `start`). Restarting the daemon does not reload them |
| `ALADUO_*` | `duoduo daemon restart -r "changed <setting>"`; also the channel if it uses the key |
