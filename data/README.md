# Library data

This directory contains the human-facing card content and related card metadata.

## Organization

- `cards/drafts/` — draft Telegram cards for visual styles and other library elements.
- `cards/approved/` — reviewed Telegram cards ready for publication.
- `cards/archived/` — superseded Telegram cards retained for history.
- `schemas/` — machine-readable structures and validation contracts for card metadata.

Detailed AI instructions for visual styles are stored separately in the repository root under `style-instructions/`. Model-specific instructions remain under `models/`.

## Standards

- Research instructions: `docs/RESEARCH_TEMPLATE.md`
- Telegram card index: `data/cards/README.md`
- AI style-instruction index: `style-instructions/README.md`
- Model instruction index: `models/README.md`

The Telegram card is a short human-facing introduction with a style ID, description, illustrative unnumbered images for human orientation, and one link to the relevant AI style-instruction file. To generate, provide the linked style instruction together with the exact model/task-mode instruction.
