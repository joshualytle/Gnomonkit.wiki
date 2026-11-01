# FAQ

## Does anything leave your machine?

Gnomonkit keeps its indexes, logs and profiles in local files, and they hold text from your own
sessions. The history index needs no network. Some features you choose do reach out: plugin update
checks, the supply-chain reviewer's registry downloads, and GitHub work items through `gh` with your
own login. The interjector's optional orchestrator in `api` mode sends redacted messages to the
Anthropic API. Secret scrubbing is best effort. Back these files up, protect them, and delete them
like any other sensitive data. See the
[disclaimer](https://github.com/joshualytle/Gnomonkit/blob/main/DISCLAIMER.md).

## What runs in your sessions?

Core's hooks run on session start, on each prompt and around tool calls. Most only add context or
suggest a skill. A few can block: the destructive-command interlock, the heredoc guard, the grants
guard, the sync guard, and the usage allocation (a prompt in a project past its share). The hooks
are heuristics, not a sandbox or a security boundary. The full table is in
[plugins/core/README.md](https://github.com/joshualytle/Gnomonkit/blob/main/plugins/core/README.md#hooks).

## Can Claude start or stop other sessions on its own?

Only within the orchestration grants you set, and those default to deny. You set them yourself in a
terminal with `gnomonkit setup security`, which refuses to run without one. Folder trust in Claude
Code is a separate question: a session needs both. See
[docs/ONBOARDING.md](https://github.com/joshualytle/Gnomonkit/blob/main/docs/ONBOARDING.md#before-claude-starts-sessions-for-you-two-separate-questions).

## Does it work on Windows?

Yes. Install Git for Windows: Claude Code runs hooks in Git Bash, and without it the hooks fall back
to PowerShell, where the hook command can't parse. The hooks call `python` on Windows rather than
`python3`, because `python3` there is often a store stub that only prints an install hint. If
`gnomonkit setup security` says it isn't in a terminal when run from Git Bash, run it from PowerShell
or Windows Terminal.

## Does it work with other agents?

The hooks, the profile, dispatch and the history index run only in Claude Code. Every skill is a
plain Markdown file under `plugins/*/skills/<name>/SKILL.md`, so you can point another agent at them
from its own instruction file. It gets the advice without the enforcement.

## Do I need MemPalace?

No. Core has its own local history index and lessons register. If MemPalace is set up on the
machine, core's own index and lessons stay off by default so two tools don't both record your
sessions. See [Memory and Lessons](Memory-and-Lessons).

## How do I remove my data or turn things off?

- History: `gnomonkit history forget --all --yes` deletes everything indexed, and
  `memory.history` / `memory.lessons` turn the two halves off.
- Portal: its installer's `--uninstall` removes the service and keeps the data folder unless you add
  `--purge`. See [docs/PORTAL.md](https://github.com/joshualytle/Gnomonkit/blob/main/docs/PORTAL.md#install).
- Several hooks have an off switch, such as `GNOMONKIT_FRESHNESS=off` or `GNOMONKIT_TRUST_AUTO=off`.

The Gnomonkit docs do not give a command for removing the plugins themselves; that is Claude Code's
plugin management.

## How do I keep it up to date?

```text
claude plugin marketplace update gnomonkit
claude plugin update core@gnomonkit
```

Repeat the second line for each Gnomonkit plugin you use, then `/reload-plugins` in each open
session. Only the latest release of each plugin gets fixes. See [Getting Started](Getting-Started#updating).

## How do I report a security problem?

Use GitHub's private vulnerability reporting: on the repository, open **Security → Report a
vulnerability**. Don't open a public issue or pull request for it, and don't include real
credentials, transcripts or personal data; a minimal synthetic reproduction is best. You should get
an acknowledgement within a week; no fix time is promised. See
[SECURITY.md](https://github.com/joshualytle/Gnomonkit/blob/main/SECURITY.md).

## Can I contribute?

Issues are open to everyone. Pull requests are limited to collaborators: Gnomonkit does not take
outside code, and the public repository only receives signed release commits built from a private
development line. You can:

- **Report a bug** or an unclear rule as an issue. Say which plugin and version (`claude plugin list`),
  what you expected, and what happened. Leave out anything private.
- **Suggest an idea** as an issue. If it's accepted, it ships in a later release and you're credited
  in that release's notes.

There is no promise of a reply time or a fix. See
[CONTRIBUTING.md](https://github.com/joshualytle/Gnomonkit/blob/main/CONTRIBUTING.md).

## Can I use it at work?

Check your employer's policies on AI tools, on installing plugins, and on where session data may be
stored before you install it on a work machine. See the
[disclaimer](https://github.com/joshualytle/Gnomonkit/blob/main/DISCLAIMER.md#at-work).

## Does it make a difference?

Gnomonkit Bench runs synthetic scenarios with and without Gnomonkit installed and scores what each
run did. The results and how to run it yourself are in the
[README](https://github.com/joshualytle/Gnomonkit/blob/main/README.md#does-it-make-a-difference).
