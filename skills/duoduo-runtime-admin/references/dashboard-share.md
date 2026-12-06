# Remote dashboard share: sending, limits, status, errors, other web services, tailcat

Read after `SKILL.md` → "Remote Dashboard", which has the two link kinds and the commands.

Contents:

- [Sending a share](#sending-a-share)
- [How long, and for how many](#how-long-and-for-how-many)
- [Reading `--status`](#reading---status)
- [Notices the main session receives](#notices-the-main-session-receives)
- [Errors](#errors)
- [Another web service on this host](#another-web-service-on-this-host)
- [Prerequisite: tailcat v0.8.0](#prerequisite-tailcat-v080)

## Sending a share

`share` prints the expiry, three links, the viewer limit, and a 6-digit PIN
on its own line. Every share has a PIN; the page asks for it.

1. Pick one link by where the holder will open it: the `feishu:` link for
   Feishu (desktop opens it in the sidebar, mobile in a web view), the `lark:`
   link for Lark, the `browser:` link anywhere else.
2. Send the link and the PIN in separate messages.
   - Owner link: both go to the owner's direct chat, one message each. Never
     post an owner link in a group, a shared document, or a job's output.
   - Public link: the link may go where the owner wants it seen. The PIN goes
     to each person directly, or to the owner to pass on. Never put a PIN in
     a group.
3. Say when the share expires, in the owner's time zone.
4. Before the first public share, tell the owner what a public link still
   reveals. The CLI prints the list: partition names, which sessions notify
   which, when each session is awake, how busy the host is, which runtime
   each session uses, the month the earliest session began, that something
   failed (not why), and this host's duoduo version. Ids are the same in every
   share, so someone who sees two shares can match sessions across them.
5. Do not repeat the PIN anywhere else. `--status` never shows it; if it is
   lost, start a new share (new link, new PIN).

## How long, and for how many

General rule: choose the shortest `--ttl` that serves the request (default
60 minutes). An owner link should not outlive the conversation that asked for
it: when the owner says they are done, run `--stop --owner`.

| situation | kind | `--ttl` | `--max-viewers` |
| --- | --- | --- | --- |
| the owner wants a look now | owner | 15 | default (2) |
| the owner wants to watch a task finish | owner | the task's expected length plus a margin | default (2) |
| the owner wants to show a friend or a few people the town | public | 30-60 | default (20) |
| a demo to a room or a meeting | public | the length of the meeting | the audience size, if above 20 |
| a wall display left running | public | until the end of the day; start a new one the next day | default (20) |

- Never use an owner link for a display, a demo, or anyone but the owner.
- The CLI accepts long TTLs, but never leave an owner link running for days.
  If the owner asks for one "to keep", give a short one now and a new one
  whenever they ask.
- Viewers count open connections, not people: one person on a phone and a
  laptop is two. The owner default of 2 is one person on two devices; raise it
  only when the owner says they want more devices open. Each owner viewer
  costs the daemon noticeably more than a public one.
- The CLI warns when the limit is above 2 for an owner link or 60 for a
  public link, and starts the share anyway. Tell the owner the warning.
- A viewer past the limit is turned away. Anyone with the link can hold
  slots without the PIN; if the owner cannot get in and expected room, read
  `--status`, then start that kind again (new link, new PIN).

## Reading `--status`

```text
Public town share running until <time>.
Started <time>.
Viewers: 1 of 20 (peak 3, 41 connections).
PIN: passed 512 times, first at <time>; last request at <time>; 1 wrong.
Refused requests: 0.
```

| line | meaning |
| --- | --- |
| `Viewers: n of m` | open connections now, against the limit; `peak` is the most at once; `connections` counts every connection accepted, refused ones included |
| `PIN: passed n times` | requests that carried the right PIN. An open page polls every few seconds, so this grows on its own. It is not a head count |
| `PIN: never passed` | nobody has opened the share with the PIN yet |
| `last request at` | the last request with the right PIN; if it is recent, a page is still open |
| `n wrong` | wrong PINs so far (0-4); the fifth ends the share |
| `Refused requests` | requests that had the PIN but asked for something this kind does not serve; the page normally never does |

No remote address or identity is knowable: the daemon sees only the tunnel.
Do not tell the owner who watched; tell them what the counters say.

## Notices the main session receives

The daemon tells the main session about three events, at most once per share.

| notice | what already happened | what to do |
| --- | --- | --- |
| five wrong PINs | the share was ended; its link and PIN no longer work | tell the owner it ended and why (someone guessing, or a holder mistyping). Start a new share only if they ask; the new one has a new link and PIN |
| the tunnel stopped while the share was live | the link no longer reaches the host; the other kind, if running, is not affected | run `--status`. `duoduo dashboard share --stop` is the normal way to end a tunnel; a leftover `tailcat serve` process is possible only after a daemon crash. To look for one, list tunnels by command line with `pgrep -fl "tailcat serve"`: each one's last argument is `1:<socket path>`, and a share listens on a Unix socket, not on any TCP port. Never end the tunnel of a share that is still running. If unsure, run `--stop`, end every remaining `tailcat serve`, then start again what the owner still wants. Tell the owner, and start a new share if they still want one |
| a request asked for something the public view never serves | the daemon refused it and answered nothing; the share is still live | tell the owner. If they did not expect it, run `--stop --public` |

## Errors

- `tailcat ... does not match the pinned v0.8.0 ...; install tailcat v0.8.0`
  or `cannot run \`tailcat version\``: install tailcat v0.8.0, see the
  prerequisite below.
- `the share socket path is N bytes, over the 103-byte limit of a unix socket
  address: ...`: the share listens on a Unix socket in the daemon's run
  directory, and the runtime directory path is too long for one. Use a
  shorter runtime directory (`ALADUO_RUNTIME_DIR`, or `ALADUO_DAEMON_SOCKET`
  if it is set), then restart the daemon.
- `this host's duoduo does not support public sharing. Upgrade duoduo and
  restart the daemon ...`: the running daemon predates public links. If the
  package was already upgraded, the daemon was not restarted:
  `duoduo daemon restart -r "<what changed>"`. Otherwise upgrade first.
- An "upgrade it" screen on the page: this host's duoduo predates the remote
  dashboard; the share itself is fine.

## Another web service on this host

`duoduo dashboard share` serves the dashboard and nothing else. When the owner
asks to open another web service of this host (a port on localhost) from
another machine, use tailcat directly. This needs tailcat on the owner's
device too, so it does not work from a phone or the Feishu sidebar; say so
if that is where they want it.

1. The owner, on their device, creates a client key once:
   `tailcat genkey --client --key=client-default`. They send you the public
   key it prints (it is not a secret).
2. On this host: `tailcat serve --key=new --allow=<that key> <port>`. It
   prints a `tc...` address; send it to the owner's direct chat.
3. The owner runs `tailcat forward --open-browser <tc-address> 0:<port>`.

Rules:

- Always pass `--allow`. Without it, anyone holding the address reaches the
  port. There is no PIN, no expiry and no viewer limit: access lasts as long
  as the `tailcat serve` process. End it when the owner is done.
- Serve one named port only. Never `all`, `exit-node`, `ssh`, `files`, a
  port mapping to another machine, a Unix socket, or the daemon's own port.
- Before starting, tell the owner what this exposes: everything the service
  serves, to their device, until you stop the process.

## Prerequisite: tailcat v0.8.0

The daemon runs exactly `tailcat` v0.8.0, the version the page is built
from, and refuses any other (v0.7.0 cannot serve the Unix socket a share
listens on). It finds `tailcat` on its own PATH, which on macOS is the
launchd job's PATH, not your shell's:

```bash
launchctl print gui/$(id -u)/ai.openduo.daemon | grep 'PATH =>'
PATH="<the daemon's PATH>" tailcat version    # must print v0.8.0
```

To get v0.8.0:

| host | route |
| --- | --- |
| has Homebrew | `brew install tailcat`, or `brew upgrade tailcat` if an older one is installed; Homebrew ships 0.8.0. Check `tailcat version` after it, since a later Homebrew release would be refused too |
| Linux without Homebrew | the `tailcat_0.8.0_linux_<arch>.tar.gz` asset of the v0.8.0 release of `github.com/tailscale/tailcat`; check it against that release's `checksums.txt` |
| no package route | build it from the v0.8.0 tag: `go build -ldflags "-X main.version=v0.8.0" ./cmd/tailcat` |
| cannot reach GitHub or Homebrew | fetch or build it on a machine that can, copy it over (`scp`), then install it as above |

Put the binary in a directory that comes before any other `tailcat` on the
daemon's PATH, make it executable, and check `tailcat version`. No restart is
needed: the daemon checks the version at every share start.
