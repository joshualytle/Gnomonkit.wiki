# Private Overlay

Gnomonkit is the shared half of your setup: rules that are true anywhere and safe for anyone to
read. The other half is yours alone: how you like to work, rules that name your own tools, hosts and
people, identifiers that must never leak, and what you have learned from your own use. That half
lives in an **overlay**.

An overlay is a private git repository of your own that is also a Claude Code marketplace, so its
private skills and hooks install the same way Gnomonkit's do.

Full reference: [docs/OVERLAY.md](https://github.com/joshualytle/Gnomonkit/blob/main/docs/OVERLAY.md).

## Do you need one?

Not to start. First-run setup keeps your profile in `~/.gnomonkit/personal.toml`. An overlay is worth
making when you want your rules and profile to follow you between machines, when you have private
skills of your own, or when you contribute to a project with leak gates and need a denylist.

## What is in it

A marker file, `gnomonkit-overlay.toml`, tells Gnomonkit's tools that a folder is an overlay. The
overlay also holds a marketplace manifest, a plugin with your private skills (and optional hooks),
your personal profile, an optional lessons register, a private denylist for leakcheck, and an
`evidence/` folder for numbers and incidents from your own use.

## The commands

All four are part of the `gnomonkit` command. You can also ask Claude: "make me an overlay",
"convert this repo into an overlay", "check my overlay".

None of them creates a remote, pushes, or runs `gh repo create`. They print those commands for you to
run, always for a **private** repository; there is no option for a public one.

### Make one: `overlay init`

```text
gnomonkit overlay init <projects folder>/my-overlay
```

Makes the layout in an empty or missing folder from synthetic templates, runs `git init`, and makes
the first commit only when your git identity is set. It refuses a folder that holds anything else.

### Bring in an existing repository: `overlay convert`

```text
gnomonkit overlay convert <projects folder>/my-rules            # the plan; changes nothing
gnomonkit overlay convert <projects folder>/my-rules --apply    # makes the copies
```

Without `--apply` it only prints the plan. With it, it copies; it never moves, overwrites or deletes
anything, and it doesn't commit. A repository that is public on GitHub is refused.

### Check it: `overlay check`

```text
gnomonkit overlay check <projects folder>/my-overlay
```

Validates the marker, manifests, skills, profile, denylist and `.gitignore`, and, when the GitHub
repository is known, that it is private. Exit 0 means passed, 1 problems listed, 2 not an overlay.

### Connect it: `overlay link`

```text
gnomonkit overlay link <projects folder>/my-overlay
```

Prints the commands that connect the overlay on this machine (add the marketplace, install the
overlay plugin, point core's `personal_profile` setting and `GNOMONKIT_DENYLIST` at the overlay) and
runs none of them.

## Keeping it private

- Make the repository private when you create it, and keep it that way.
- Fill in the denylist with the names, products, hosts, domains and account IDs that must never
  appear in public.
- Don't copy from the overlay into a public repository. A rule worth sharing goes to Gnomonkit as an
  issue, in general terms; the evidence behind it stays in your `evidence/`.

## What goes where

| It is... | It goes in |
|---|---|
| a rule anyone could use | Gnomonkit (an issue) |
| a rule only you hold, or one naming your tools, hosts or people | the overlay's skills |
| a fact about one project | that project's CLAUDE.md or memory |
| a number or incident from your own use | the overlay's `evidence/` |
| an identifier that must never leak | the overlay's denylist |
