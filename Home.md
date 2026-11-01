# Gnomonkit

Gnomonkit is working discipline and memory for AI coding agents: skills, safety hooks and a memory
toolkit for Claude Code. It is packaged so you can adopt it in your own setup and keep your private
rules private.

A gnomon is the pointer on a sundial. It doesn't move; it shows you where you are. Gnomonkit is the
shared, generic core your agents orient by. You pair it with **your own private overlay**: a private
repository of your rules, vocabulary and learned lessons. Nothing from your overlay flows back to
Gnomonkit.

## Who it is for

- People who use Claude Code and want safety hooks, skills that load at the right moment, and a
  local, searchable history of past sessions.
- People who want their own rules and lessons to follow them between machines, in a repository
  only they can read.

The hooks, the profile, session dispatch and the history index run only in Claude Code. The skills
are plain Markdown files, so other agents can read them as guidance, without the enforcement.

Gnomonkit is maintained by one person and provided as is, without warranty. The hooks run code in
your agent's sessions, and sessions it starts act as you. Read the
[disclaimer](https://github.com/joshualytle/Gnomonkit/blob/main/DISCLAIMER.md) before you install it,
and check your employer's policies before using it at work.

## Pages

- [Getting Started](Getting-Started): install, first session, updating, requirements.
- [Plugins](Plugins): core, interjector, portal and supply-chain.
- [Private Overlay](Private-Overlay): your private half of the setup, and the `gnomonkit overlay`
  commands.
- [Memory and Lessons](Memory-and-Lessons): the local session history index and the lessons
  register.
- [FAQ](FAQ): privacy, what runs in your sessions, Windows, removal, security reports, contributing.

## Elsewhere

- [README](https://github.com/joshualytle/Gnomonkit/blob/main/README.md), including
  [Does it make a difference?](https://github.com/joshualytle/Gnomonkit/blob/main/README.md#does-it-make-a-difference)
  for the bench results.
- [License (MIT)](https://github.com/joshualytle/Gnomonkit/blob/main/LICENSE)
