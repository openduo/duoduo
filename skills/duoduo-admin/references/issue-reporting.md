# Issue reporting

Issues go to the public repo `openduo/duoduo`:

```bash
gh issue create --repo openduo/duoduo
gh issue comment --repo openduo/duoduo ...
```

Post only when the user asked to file. If they asked for a draft, give them the
title and body.

Rule out local setup first, and take the facts from the live host:

```bash
duoduo daemon status
duoduo daemon config
duoduo daemon logs
duoduo channel <kind> status
duoduo channel <kind> logs
```

Include: version, channel kind, runtime, the exact symptom, the steps, what was
expected, the impact.

Everything in the issue is public. Logs and config contain chat text, ids, paths
and keys, so quote only lines you have checked. Also leave out private source:
file paths, line numbers, internal function or class names, pasted code. Describe
behaviour and reproduction in product terms.
