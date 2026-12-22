---
name: Bug Report
about: Report a bug — optimized for agent submission
title: "[bug] <short description>"
labels: bug
assignees: ''
---

<!--
This issue template is designed for agents. Humans are also welcome to file bugs using this format.

Context: The published npm packages are your source. You do not need the original source tree.
- Look in the installed packages: `@openduo/duoduo` and, for a channel problem, its `@openduo/channel-*` package.
- Remove secrets and private messages before you paste anything.
- Include a minimal reproduction — ideally a shell sequence or a concrete filesystem state that triggers the bug.
-->

## Environment

- duoduo version: <!-- run `duoduo --version` -->
- Node.js version:
- OS / platform:
- Runtime (if relevant): <!-- claude | codex | grok | agy | pi -->
- Channel (if relevant): <!-- feishu | acp | ambient | tether | stdio | none -->

## What happened

<!-- Describe the observed behavior. Be concrete: what command was run, what input was sent, what output or error was produced. -->

## What was expected

<!-- Describe the correct behavior. -->

## Reproduction

<!-- Minimal steps to reproduce. Prefer a shell sequence or filesystem state description over prose. -->

```sh
# Example
duoduo daemon start
# send message via channel / trigger condition
```

## Relevant output or error

```
# Paste log output, stack traces, or error messages here.
# Set ALADUO_LOG_LEVEL=info for more daemon log output; `duoduo spine cat` prints the event log.
```

## Code location (if identified)

<!--
If you have identified the relevant code, say where it is. Useful formats for agents:
- Package, file and a recognizable symbol or string near the spot
- RPC method or runtime component: `channel.ingress` handler in the gateway layer
- Behavioral description if exact location is unclear: "how a session picks up its next message"

You do not need to paste the code — just enough to locate it.
-->

## Additional context

<!-- Anything else relevant: config files (redact secrets), filesystem layout anomalies, timing conditions, etc. -->
