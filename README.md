# sb-pack-tasks

Rules and Markdown templates for working with `commitment` atoms: open tasks, tasks due soon (7 days), overdue tasks, and grouping by domain.

This is a declarative SBP pack, not a standalone Obsidian plugin or an automatic task manager. A user or agent fills in the templates; source atoms are not modified.

## What gets installed

- `plugins/surfaces/sb-pack-tasks/` — plugin manifest and rules;
- `surfaces/sb-pack-tasks/open.md` — all open commitments;
- `surfaces/sb-pack-tasks/due-soon.md` — commitments due within 7 days;
- `surfaces/sb-pack-tasks/overdue.md` — overdue commitments;
- `surfaces/sb-pack-tasks/by-domain.md` — summary grouped by domain.

## Installation

From the official SBP registry:

```bash
sb install alrevion/sb-pack-tasks /path/to/vault
sb check /path/to/vault
sb doctor /path/to/vault
```

You can also install a local directory instead of the registry:

```bash
sb install /path/to/sb-pack-tasks /path/to/vault
```

A release archive is also supported through `sb install <url-to-tar.gz> /path/to/vault --sha256 <hash>`.

## Usage

1. Install the pack and validate the vault with the commands above.
2. Open the relevant Markdown template, or ask an agent: “Show open commitments grouped by domain, tasks due soon, and overdue tasks. Do not create or modify atoms.”
3. Use `sb search` for content search. Projections are views, not new atoms.

Detailed rules and template fields: `plugins/**/USAGE.md`.

## Important

- Open: all `commitment` atoms that are not closed.
- Due soon: open commitments with `due` from today through the next 7 days.
- Overdue: open commitments with `due` before today.
- Group projections by `domain`, then by `due`; do not treat a projection as evidence or a new atom.

## License

PolyForm Noncommercial License 1.0.0. Required Notice: Copyright (c) 2026 Alrevion
(https://alrevion.com). Commercial licensing: see `COMMERCIAL-LICENSE.md`
(`team@alrevion.com`).
