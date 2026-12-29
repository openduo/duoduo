# ACP (Agent Client Protocol) bridge

For Zed and other editors that speak ACP. Package: `@openduo/channel-acp`.

**The editor starts the bridge.** `duoduo-acp`, the command in that package,
speaks ACP over its stdin and stdout. Configure it as the agent command in the
editor. `duoduo channel acp start` runs the bridge in the background without a
usable stdin, so no editor can reach it that way.

```bash
npm install -g @openduo/channel-acp     # puts duoduo-acp on PATH
command -v duoduo-acp                   # use the absolute path if the editor resets PATH
```

- No credentials. The bridge uses the local daemon socket. With a runtime directory
  other than `~/.aladuo`, set `ALADUO_RUNTIME_DIR` in the editor's agent
  configuration.
- Logs go to stderr, so look for them in the editor's agent log.
  `ACP_LOG_LEVEL` sets the level.

## Sessions

| Event | What happens |
| --- | --- |
| New editor session | session key `acp:<sessionId>`. The daemon creates its session at the first prompt |
| Workspace | the editor's working directory is sent with each message and overrides `new_session_workspace` |
| Editor closes the session | a running turn is cancelled and the bridge disconnects. The daemon session stays in `duoduo session list`; archive it to remove it |
| Editor resumes the same session id | the same daemon session goes on, with its history |

There is no setup card. An editor session configured with MCP servers is refused:
`ACP MCP servers are not supported by this bridge yet.`
