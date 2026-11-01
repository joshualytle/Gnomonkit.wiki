# Plugins

Gnomonkit is a Claude Code marketplace with four plugins. Core is the one you install first. The
other three are optional, and you install each one only if you want it.

All four install from any terminal after adding the marketplace once:

```text
claude plugin marketplace add joshualytle/Gnomonkit
```

To update one later: `claude plugin marketplace update gnomonkit`, then
`claude plugin update <plugin>@gnomonkit`, then `/reload-plugins` in each open session. See
[Getting Started](Getting-Started#updating).

## core

The shared working discipline: safety hooks, skills that load when their situation comes up, and the
`gnomonkit` command.

- **Hooks.** Among them: an interlock that blocks irreversible commands (wipes, drops, recursive
  deletes, force pushes) until the target has been listed; a guard that keeps an agent from changing
  its own permissions; a router that suggests the skill that applies to a command or file; and hooks
  that inject your profile and lessons at session start. Only a few hooks ever block; the rest only
  suggest.
- **Skills.** Plain Markdown files, each with a description of the situations it applies to.
- **The `gnomonkit` command.** Profiles, setup, grants, folder trust, overlays, the sync gate, work
  items, history and lessons.

The hooks are heuristics. They catch some mistakes and miss others, and they are not a sandbox.

Install:

```text
claude plugin install core@gnomonkit
```

Requires Python 3 on the PATH. Detail:
[plugins/core/README.md](https://github.com/joshualytle/Gnomonkit/blob/main/plugins/core/README.md).

## interjector (opt-in)

Lets you, or a watcher, step into a running Claude Code session at its next step:

- **comment**: add a note to Claude's context.
- **block**: refuse the next tool call that matches a pattern, with your reason.
- **hold**: keep Claude from ending its turn, and have it continue with your note.
- **predict-then-confirm**: before a question reaches you, your history is searched; if it has an
  answer, Claude is told to act on it or ask with it as the guess.

It also carries session dispatch, which lets a session start, hand off to and stop other sessions,
within the orchestration grants you set. Sessions it starts run with your account, your credentials
and your permissions.

Install:

```text
claude plugin install interjector@gnomonkit
```

Requires Python 3 on the PATH. Detail:
[plugins/interjector/README.md](https://github.com/joshualytle/Gnomonkit/blob/main/plugins/interjector/README.md).

## portal (optional)

A read-only web dashboard over core's effectiveness metrics: effectiveness, launch readiness, usage,
where the cost goes, sync-gate updates, open work items, folder trust, and a search of your history.
It runs on your desktop (loopback only) or on a server behind a token or an authenticating reverse
proxy. It can also write the page as one static HTML file that needs no server. Nothing else in
Gnomonkit needs it.

Serving it beyond your own machine exposes metrics from your sessions; securing that server is your
responsibility.

Install:

```text
claude plugin install portal@gnomonkit
```

Then run the installer from the plugin's folder (see the plugin README's quick start), and re-run it
after each portal update. Python 3.10 or newer. Detail:
[plugins/portal/README.md](https://github.com/joshualytle/Gnomonkit/blob/main/plugins/portal/README.md)
and [docs/PORTAL.md](https://github.com/joshualytle/Gnomonkit/blob/main/docs/PORTAL.md).

## supply-chain (optional)

Reviews what a dependency update actually ships. It downloads the old and new registry artifacts
(npm, PyPI, crates.io, pub.dev), reads them in memory without running anything, flags risky
additions with deterministic rules, and says which changes come from an author new to the project.
It works on a bump in your lockfile (patch review) or on any package and version range (release
review). The router hook suggests it when a command moves a dependency version; it never blocks.

A clean review is not a guarantee that a package is safe.

Install:

```text
claude plugin install supply-chain@gnomonkit
```

Requires Python 3 on the PATH (3.11 or newer for the TOML lockfiles) and git. Detail:
[plugins/supply-chain/README.md](https://github.com/joshualytle/Gnomonkit/blob/main/plugins/supply-chain/README.md).
