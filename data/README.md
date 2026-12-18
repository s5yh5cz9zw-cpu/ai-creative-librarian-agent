# Library data

Library entries are stored as structured text files so they can be reviewed, versioned, searched, and reused independently of Telegram.

## Planned organization

- `cards/drafts/` — entries being prepared or reviewed.
- `cards/approved/` — reviewed entries ready for use.
- `schemas/` — evolving card format and validation rules.

Do not treat the current schema as final until it has been tested against real entries and the target generation models.
