# sb-pack-tasks

Rules and Markdown templates for working with `commitment` atoms: open tasks, tasks due soon (7 days), overdue tasks, and grouping by domain.

## Rules

- Open: all `commitment` atoms that are not closed.
- Due soon: open commitments with `due` from today through the next 7 days.
- Overdue: open commitments with `due` before today.
- Group projections by `domain`, then by `due`; do not treat a projection as evidence or a new atom.

## Files

- `plugins/surfaces/sb-pack-tasks/` — plugin manifest and rules;
- `surfaces/sb-pack-tasks/open.md` — all open commitments;
- `surfaces/sb-pack-tasks/due-soon.md` — commitments due within 7 days;
- `surfaces/sb-pack-tasks/overdue.md` — overdue commitments;
- `surfaces/sb-pack-tasks/by-domain.md` — summary grouped by domain.

This is a declarative pack with no executable code. Users or agents apply the templates and rules; there are no automatic writes to `memory/`.
