---
name: duoduo-channel-admin
description: "Install, start, stop, inspect, reset, and configure duoduo host-mode channels. Use when the request involves: channel lifecycle (install/list/start/stop/status/logs), Feishu setup card or /setup command, Feishu owner DM / FEISHU_BOT_OWNER configuration, the owner-DM rebind refusal, a second Feishu or Lark app (--instance), a chat forwarded to an existing session (forward / send), asking someone in a Feishu chat to choose, approve or answer (ask, question card, approval card), stale card error, resetting a bound Feishu chat, ACP editor integration, channel descriptor editing (kind vs instance). Also trigger for Chinese: 拉起 feishu 通道, 配置 channel 提示词, 改 stdio 的 workspace, 查看 channel 状态, 飞书机器人怎么配, 设置 owner, 清除 session, 重置 channel, 加一个 Lark 应用, 第二个飞书应用, 把群转给已有会话, 回复转发的群, 发提问卡片, 让群里的人选择, 审批卡片."
---

# Duoduo Channel Admin

Take `kernel_dir` and `runtime_dir` from `duoduo daemon config`, and the
installed channels from `duoduo channel list`. Before changing one chat, read its
`<runtime_dir>/var/channels/<channel_id>/descriptor.md`.

| Task | Read |
| --- | --- |
| Install, start, stop, upgrade a channel; where credentials take effect | [references/channel-lifecycle.md](references/channel-lifecycle.md) |
| Prompt, workspace, runtime, tools of a channel kind or of one chat | [references/channel-config-model.md](references/channel-config-model.md) |
| Feishu: credentials, `/setup` and who may run it, owner DM and `FEISHU_BOT_OWNER`, access policy, a new group, files and voice notes, process card, groups without `@` | [references/feishu.md](references/feishu.md) |
| A message arrives while a turn runs; `send` or `ask` fails from a codex session | [references/feishu.md](references/feishu.md#a-message-sent-while-a-turn-runs) |
| A second Feishu or Lark app: another tenant, company or the international domain | [references/feishu-second-app.md](references/feishu-second-app.md) |
| A chat served by an existing session; answering a forwarded chat; addressing another bot or mentioning a person; asking someone in a chat to choose, approve or answer | [references/feishu-forward.md](references/feishu-forward.md) |
| A Feishu channel misbehaves: card errors, refusals, old history, strangers, a silent chat | [references/diagnose-feishu.md](references/diagnose-feishu.md) |
| Unbind a Feishu chat | [references/reset-feishu-session.md](references/reset-feishu-session.md) |
| Editor integration (ACP) | [references/acp.md](references/acp.md) |

Runtimes, models, telemetry, cadence and debug logs: `duoduo-runtime-admin`.
Reporting a likely product bug:
[issue-reporting.md](../duoduo-admin/references/issue-reporting.md).

## Three rules that cause most mistakes

- Changing a chat's `runtime` while its session holds a conversation is refused.
  `/clear` first.
- `allowedTools` does not add a tool. `claude.tools` does.
- `/clear` starts a conversation over. `duoduo session archive` retires a session
  and keeps the chat's settings. Only the reset script unbinds a Feishu chat, and
  it needs a channel `stop` and `start` afterwards.
