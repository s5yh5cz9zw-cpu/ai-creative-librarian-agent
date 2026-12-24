# Library data

Library entries are stored as structured text files so they can be reviewed, versioned, searched, validated, and reused independently of Telegram.

## Organization

- `cards/drafts/` — entries being researched or reviewed.
- `cards/approved/` — reviewed entries ready for use.
- `cards/archived/` — superseded entries retained for history.
- `schemas/` — machine-readable card structures and validation contracts.

## Standards

- Research instructions: `docs/RESEARCH_TEMPLATE.md`
- Card contract: `data/schemas/visual-card.schema.json`
- Card lifecycle: `data/cards/README.md`

The JSON Schema is the current working v1 contract. It must be checked against real cards and may be refined as the first entry is researched and tested. Telegram is not the canonical storage location.
