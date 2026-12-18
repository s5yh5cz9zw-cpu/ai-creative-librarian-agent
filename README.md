# AI Creative Librarian

A modular visual-reference library and Telegram-based assistant for building reusable, model-aware creative prompt blocks.

## Project goals

- Store reusable visual knowledge as structured, portable cards.
- Keep visual style, subject identity, creative concept, and scene content separate.
- Organize knowledge into 11 categories.
- Adapt prompt blocks to the target generation model instead of assuming one universal prompt works everywhere.
- Use Telegram topics as the human-friendly interface for browsing and adding library entries.

## Core principles

1. **Style is not identity.** A visual style describes the rendering language; the character or person is defined separately by a reference or brief.
2. **Concept is not style.** A creative concept describes the idea or visual device and can be combined with different styles.
3. **Reusable, observable detail.** Cards should describe visible, actionable characteristics rather than vague quality labels.
4. **Model-aware.** Each prompt block records which model it was tested with and any known limitations.
5. **Human review first.** New entries should be prepared as drafts and reviewed before being published to the Telegram library.

## Library categories

The initial taxonomy is defined in [config/categories.yaml](config/categories.yaml).

## Repository layout

- `bot/` — Telegram bot application and publishing workflow.
- `config/` — category registry and Telegram topic mapping.
- `data/cards/` — approved and draft library cards.
- `data/schemas/` — draft data structures for cards.
- `docs/` — architecture and workflow notes.

## Current status

Foundation stage. The repository structure and taxonomy are being established. Telegram credentials, topic IDs, deployment settings, and production bot code have not yet been added.

## Security

- Never commit Telegram bot tokens, API keys, passwords, or private credentials.
- Store secrets in the hosting provider's environment variables.
- Keep real Telegram topic IDs in private deployment configuration unless there is a deliberate reason to version them.
