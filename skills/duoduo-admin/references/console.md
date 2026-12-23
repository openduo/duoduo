# Operator console: `duoduo console`

Needs duoduo 0.10 or later.

## Contents

- [Which surface to use](#which-surface-to-use)
- [Start it](#start-it)
- [Everyday jobs](#everyday-jobs)
- [Commands](#commands)
- [Keys](#keys)
- [Messages from sessions](#messages-from-sessions)
- [When something looks wrong](#when-something-looks-wrong)

## Which surface to use

| Need | Use |
| --- | --- |
| Look across the whole host from a terminal: switch sessions, watch one, send it a note, read jobs, history and usage | `duoduo console` |
| Just chat with duoduo in the current directory | `duoduo` (unchanged; the console is not the default) |
| One line in, one reply out, for a script or another agent | `echo '<message>' \| duoduo -n <name>` |
| Act on a session or job from a command, without a screen | `duoduo session …`, `duoduo job …` (see `duoduo-runtime-admin`) |

The console is an interactive screen for a person. As an agent, do not drive
it: tell the owner to run it, and use the commands in the last two rows for
your own work.

## Start it

```bash
duoduo daemon start          # if the daemon is not running
duoduo console               # the conversation of this directory
duoduo console -n ops        # a named conversation (also --named-session ops)
```

- It opens the same conversation that `duoduo` opens in that directory with
  the same `-n` name.
- It runs on the daemon's host and connects through the local socket only. It
  does not use `ALADUO_DAEMON_URL`. From another machine, run it over SSH with
  a terminal: `ssh -t <host> duoduo console`.
- With piped input or output, or with `ALADUO_CLI_PLAIN` set, it has no screen
  and behaves like piped `duoduo`: one line per turn, exit at end of input.

## Everyday jobs

**Watch another session.** Run `/sessions`, type to filter, press Enter. The
list opens on recently active sessions; Tab shows all of them. The status line
says `watching`, the history is replayed and live output follows. `/sessions`
again takes you back.

**Read a Feishu chat.** `‹` marks a message from the chat, and the unread
messages before the one that woke the session are shown above it. `→` marks
what the session sent with `duoduo channel feishu send`, also into another
chat. A person whose name the channel could not find appears as a shortened
id such as `ou_0a..899`.

**Say something to a watched session.** Type and press Enter. It is delivered
as a notification (the input mark is `»`), not as a chat message on that
session's channel. A running job takes it into its current turn. If the
session is refused because nobody reads it, the console asks whether to send
anyway (`y` / `n`).

**Stop a turn.** `Esc Esc`, or `/cancel`. A job run is not stopped this way:
open `/jobs`, select the running row and press `x`, then `y`.

**Change a job or a reminder.** The console only reads them. Tell the session
that owns it what should change; press Enter on a job in `/jobs` to go there.
Enter on a reminder shows its full text, and `g` goes to the session that owns it.

**Attach a file.** Paste its path into the input.

**See pictures.** Pictures in messages, and the ones a session sends as
attachments, are drawn inline in Rex, kitty and Ghostty. Any other
terminal, and any terminal inside tmux, shows the file name instead.

**Archive a session.** `/archive` acts on the session in front and asks twice:
first `y` / `n`, then the session's name typed in full (the word `archive` for
a chat that has no name). The main session is refused. What archive moves is
described under `duoduo session archive` in this skill's
[SKILL.md](../SKILL.md).

## Commands

Typing `/` lists them.

| Command | What it does |
| --- | --- |
| `/sessions` | list sessions and switch |
| `/inbox` | messages sessions sent to you; Enter opens one, `g` goes to the sender, `r` marks it read, `R` marks all read. A message already shown in its own conversation counts as read |
| `/jobs` | jobs and reminders of this session; Tab shows every session's |
| `/history` | this session's past in a pager |
| `/model`, `/effort` | pick a model or effort; `/model <id>` and `/effort <level>` also work |
| `/prompt` | the customised prompt layers this session runs with; `d` shows the difference from the shipped text |
| `/board` | the shared memory board |
| `/usage` | cost and quota; `d` shows token counts |
| `/alias` | name this session |
| `/compact` | compact the session's context |
| `/cancel` | cancel the running turn |
| `/archive` | archive the session in front |
| `/quit` | leave; running turns continue |
| `/clear` (`/reset`), `/status`, `/debug` (`#debug`), `/loop <text>` | act on your own conversation only; refused while another session is in front |

## Keys

| Key | Effect |
| --- | --- |
| Enter | send; during a turn the line joins that turn |
| Shift+Enter, Alt+Enter, Ctrl+J | new line |
| Up, Down | earlier inputs |
| Esc Esc | interrupt the running turn |
| Ctrl+C | clear the input; twice on an empty input quits; in a view it closes the view |
| Ctrl+O | open the history, with every tool step |
| Ctrl+G | edit the input in `$VISUAL` or `$EDITOR` |
| Tab on an empty input | focus jobs, reminders and inbox on the status line; arrows move, Enter opens |
| Space, `/` in a pager | page down, search |
| Esc | go back to the list, or close a view |

## Messages from sessions

A session answers the person at the console with its own command, run from
inside the session:

```bash
duoduo channel cli send --text "Deploy finished."
duoduo channel cli send --text "Ship it today?" --option yes --option no
```

With `--option` it is a question card: the owner selects with Up / Down and
Enter, or submits the option's number. The choice returns to the asking session
as a notification, so end the turn after asking. The command is refused from a
plain terminal, because the answer has to return to a session. A codex session
needs `ALADUO_CODEX_SANDBOX=danger-full-access`: the default sandbox blocks the
write to the runtime directory.

## When something looks wrong

| Symptom | Cause and fix |
| --- | --- |
| `daemon not reachable, waiting for it to return` | The daemon is stopped or restarting. Check `duoduo daemon status`. Lines typed meanwhile are held and sent after the reconnect |
| The console says the installation has no kernel executable | Reinstall `@openduo/duoduo` with optional dependencies enabled |
| `no external editor: set VISUAL or EDITOR` | Set one of them before starting the console |
| Another host's daemon is wanted | Not supported. Run the console on that host |
