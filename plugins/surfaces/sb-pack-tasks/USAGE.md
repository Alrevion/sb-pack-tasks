# sb-pack-tasks

Read-only Markdown projections of `commitment` atoms. No JavaScript and no writes to memory.

- Open commitments: all `commitment` atoms not closed.
- Due soon: `due` within the next 7 days, including today.
- Overdue: `due` before today and still open.
- Group projections by `domain` and then by `due` date.

Use these views with `sb search`, Markdown links, and the supplied query templates.
Do not treat a projection as a new atom or as verified evidence.
