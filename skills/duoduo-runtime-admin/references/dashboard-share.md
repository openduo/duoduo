# Dashboard shares, other web services, tailcat

The link kinds and commands are in [SKILL.md](../SKILL.md#remote-dashboard).

Contents:

- [Sending a share](#sending-a-share)
- [Lifetime and viewers](#lifetime-and-viewers)
- [Reading `--status`](#reading---status)
- [Notices the main session receives](#notices-the-main-session-receives)
- [Errors](#errors)
- [Another web service on this host](#another-web-service-on-this-host)
- [Installing tailcat v0.8.0](#installing-tailcat-v080)

## Sending a share

`share` prints the expiry, three links, the viewer limit and a 6-digit PIN that
the page asks for.

- Send one link: `feishu:` for Feishu (a sidebar on desktop, a web view on
  mobile), `lark:` for Lark, `browser:` anywhere else.
- Send the link and the PIN in separate messages.
  - Owner link: both to the owner's direct chat. Never in a group, a shared
    document or a job's output.
  - Public link: the link goes where the owner wants it seen. The PIN goes to
    each person directly, or to the owner. Never put a PIN in a group.
- Say when it expires, in the owner's time zone.
- Before the first public share, tell the owner what a public link still
  reveals; the CLI prints the list: partition names, which sessions notify
  which, when each is awake, how busy the host is, each session's runtime, the
  month the oldest session began, that something failed (not why), and the
  duoduo version. Ids are the same in every share, so someone who sees two can
  match sessions across them.
- `--status` never shows the PIN. If it is lost, start a new share.

## Lifetime and viewers

- `--ttl` defaults to 60 minutes. Choose the shortest that serves the request.
  An owner link should not outlive the conversation that asked for it: when the
  owner is done, run `--stop --owner`. Never leave one running for days.
- Never use an owner link for a display, a demo, or anyone but the owner.
- `--max-viewers` defaults to 2 for an owner link and 20 for a public one. It
  counts open connections, not people: a phone and a laptop are two. Each owner
  viewer costs the daemon noticeably more than a public one.
- Above 2 (owner) or 60 (public) the CLI warns and starts the share anyway.
  Pass the warning on.
- A viewer past the limit is turned away. Anyone with the link can hold a slot
  without the PIN. If the owner cannot get in, read `--status`, then start that
  kind again.

## Reading `--status`

| line | meaning |
| --- | --- |
| `Viewers: n of m` | open connections now; `peak` is the most at once; `connections` counts every one accepted, refused ones included |
| `PIN: passed n times` | requests with the right PIN. An open page polls every few seconds, so this is not a head count |
| `PIN: never passed` | nobody has opened it with the PIN yet |
| `last request at` | when recent, a page is still open |
| `n wrong` | wrong PINs so far; the fifth ends the share |
| `Refused requests` | requests with the PIN for something this kind does not serve; the page normally makes none |

The daemon sees only the tunnel, no address or identity. Do not tell the owner
who watched.

## Notices the main session receives

At most once per share each.

| notice | what happened | do |
| --- | --- | --- |
| five wrong PINs | the share was ended | tell the owner. Start a new one only if they ask |
| the tunnel stopped while the share was live | the link is dead; the other kind is not affected | tell the owner; start a new share if they still want one. For leftover processes see below |
| a request for something the public view never serves | refused; the share is still live | tell the owner. If they did not expect it, `--stop --public` |

`--stop` normally ends the tunnel. A leftover `tailcat serve` is possible only
after a daemon crash. `pgrep -fl "tailcat serve"` lists tunnels; a share's last
argument is `1:<socket path>`. Do not end the tunnel of a running share. If
unsure, run `--stop`, end the remaining share tunnels, and start again what the
owner still wants.

## Errors

| text | do |
| --- | --- |
| `tailcat ... does not match the pinned v0.8.0 ...`, ``cannot run `tailcat version` `` | install v0.8.0, below |
| `the share socket path is N bytes, over the 103-byte limit of a unix socket address` | the runtime directory path is too long. Use a shorter `ALADUO_RUNTIME_DIR` (or `ALADUO_DAEMON_SOCKET` if set) and restart the daemon |
| `this host's duoduo does not support public sharing. Upgrade duoduo and restart the daemon ...` | the running daemon is older than the package or needs an upgrade |
| an "upgrade it" screen on the page | this host's duoduo is too old for the page; the share itself is fine |

## Another web service on this host

`dashboard share` serves only the dashboard. For another localhost port, use
tailcat directly. The owner's device needs tailcat too, so a phone or the Feishu
sidebar will not work; say so.

1. The owner, on their device, once:
   `tailcat genkey --client --key=client-default`. They send you the public key
   it prints, which is not a secret.
2. On this host: `tailcat serve --key=new --allow=<that key> <port>`. Send the
   printed `tc...` address to the owner's direct chat.
3. The owner runs `tailcat forward --open-browser <tc-address> 0:<port>`.

- Always pass `--allow`. Without it, anyone with the address reaches the port.
  There is no PIN, expiry or viewer limit: access lasts as long as the
  `tailcat serve` process. End it when the owner is done.
- Serve one named port only. Never `all`, `exit-node`, `ssh`, `files`, a mapping
  to another machine, a Unix socket, or the daemon's own port.
- Tell the owner first what this exposes: everything the service serves, to
  their device, until the process stops.

## Installing tailcat v0.8.0

The daemon runs exactly v0.8.0 and refuses any other. It looks on its own PATH,
which on macOS is the launchd job's:

```bash
launchctl print gui/$(id -u)/ai.openduo.daemon | grep 'PATH =>'
PATH="<the daemon's PATH>" tailcat version    # must print v0.8.0
```

| host | route |
| --- | --- |
| Homebrew | `brew install tailcat` or `brew upgrade tailcat`, then check `tailcat version`: a later Homebrew release is refused too |
| Linux without Homebrew | `tailcat_0.8.0_linux_<arch>.tar.gz` from the v0.8.0 release of `github.com/tailscale/tailcat`, checked against its `checksums.txt` |
| no package | from the v0.8.0 tag: `go build -ldflags "-X main.version=v0.8.0" ./cmd/tailcat` |
| no access to GitHub or Homebrew | get it on another machine and copy it over |

It must come before any other `tailcat` on the daemon's PATH. No restart is
needed; the version is checked at every share start.
