# Getting Started

This page is a short path to a working setup. The full guide is
[docs/ONBOARDING.md](https://github.com/joshualytle/Gnomonkit/blob/main/docs/ONBOARDING.md).

Before you start, read the
[disclaimer](https://github.com/joshualytle/Gnomonkit/blob/main/DISCLAIMER.md). The hooks run code in
every session, and sessions Gnomonkit starts act with your account. On a work machine, check your
employer's policies on AI tools and plugins first.

## Requirements

- Claude Code.
- Python 3 on the PATH, as `python3` or `python`. The hooks use only the standard library.
- On Windows, Git for Windows. Claude Code runs hooks in Git Bash; without it, hooks fall back to
  PowerShell, where the hook command can't parse. See
  [how the hooks start Python](https://github.com/joshualytle/Gnomonkit/blob/main/plugins/core/README.md#how-the-hooks-start-python).

## Install

From any terminal (this works whichever Claude Code you use: terminal, VS Code, JetBrains or
desktop):

```text
claude plugin marketplace add joshualytle/Gnomonkit
claude plugin install core@gnomonkit
```

Then start a new Claude Code session, or type `/reload-plugins` in an open one.

In the terminal CLI you can use `/plugin marketplace add joshualytle/Gnomonkit`, then
`/plugin install core@gnomonkit`. The `/plugin` command exists only in the terminal CLI, not in the
IDE extensions or the desktop app.

The optional plugins install the same way. See [Plugins](Plugins).

## Your first session

While you have no personal profile, Claude offers a one-time setup after answering whatever you
asked. It takes about two minutes, every question has a default, and you can skip it. It:

1. Shows the disclaimer and asks you to acknowledge it or skip.
2. Asks the default questions in one message (how decisions are laid out, reply length, when to ask
   before acting, and more). Answer by number, say "defaults", or "skip".
3. Saves your answers to `~/.gnomonkit/personal.toml` through the `gnomonkit` command. Claude never
   edits the file itself.
4. Suggests a memory backend.
5. Offers to install the `gnomonkit` launcher.

The offer is made at most twice, only on a fresh session start, and never in sessions nobody is
watching. Run it again any time by asking for "Gnomonkit setup", "change my preferences" or "what
can I set". See [docs/PROFILES.md](https://github.com/joshualytle/Gnomonkit/blob/main/docs/PROFILES.md)
for every setting.

From the first session start, core also indexes your past sessions locally. See
[Memory and Lessons](Memory-and-Lessons).

### Settings that grant permissions

Which sessions Claude may start for you, and which folders count as trusted, are permissions. Setup
doesn't ask them. Run this yourself, in a terminal:

```text
gnomonkit setup security
```

It refuses to run without a terminal, so an agent can't run it for you. On Windows, if it says it
isn't in a terminal when run from Git Bash, run it from PowerShell or Windows Terminal. See
[Orchestration grants](https://github.com/joshualytle/Gnomonkit/blob/main/docs/ONBOARDING.md#orchestration-grants)
and [Folder-trust levels](https://github.com/joshualytle/Gnomonkit/blob/main/docs/ONBOARDING.md#folder-trust-levels).

## Updating

When a session says *Plugin update pending*, run in a terminal:

```text
claude plugin marketplace update gnomonkit
claude plugin update core@gnomonkit
```

Repeat the last line for each Gnomonkit plugin you use, then type `/reload-plugins` in each open
session. A few things, such as the skill map, load only when a session starts; restart the session
for those.

To take updates only when they are signed by a key you approved, put the marketplace under the sync
gate:

```text
gnomonkit sync adopt gnomonkit
```

It prints the steps to run and runs none of them. See
[docs/SYNC.md](https://github.com/joshualytle/Gnomonkit/blob/main/docs/SYNC.md).

## Next

- [Private Overlay](Private-Overlay), when you want your rules and profile to follow you between
  machines.
- [FAQ](FAQ).
