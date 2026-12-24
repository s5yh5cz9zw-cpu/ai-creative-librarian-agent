# Architecture

## 1. System overview

AI Creative Library is one visual-knowledge system with two ways to use it:

- **Human interface:** browse, understand, compare, select, and combine visual elements.
- **AI interface:** read structured knowledge, reason about parameters and relationships, and translate selected knowledge into target-model instructions.

The two interfaces use the same underlying knowledge. GitHub is the canonical, versioned source of truth. Telegram is the human-facing browsing, navigation, and sharing interface.

## 2. Knowledge layers

1. **Taxonomy** — category definitions and stable IDs in `config/categories.yaml`.
2. **Research method** — what a research assistant must investigate and how to classify evidence in `docs/RESEARCH_TEMPLATE.md`.
3. **Library cards** — curated, reusable and model-agnostic visual knowledge in `data/cards/`, checked against `data/schemas/visual-card.schema.json`.
4. **Model instruction files** — self-contained, model- and version-specific guidance in `models/`, including prompt construction, reference handling, settings, constraints, and tested patterns.
5. **Human documentation** — project overview and how-to-use guide for the Telegram group.
6. **Telegram interface** — category topics, browsing, retrieval, and publication workflow.
7. **Hosting/configuration** — deployment, topic mapping, and secret management, independent of library content.

## 3. Separation of concerns

- A library card explains a visual element in a model-agnostic way.
- A model instruction file explains how a specific model/version works and how to express instructions for it.
- A project brief describes the concrete task, subject identity, references, scene, and desired outcome.
- A composed prompt/instruction set is produced by combining the relevant card knowledge, model instruction file, and project brief.

Do not put a model's exact syntax or settings into general style knowledge. Do not let a visual-style card define a person's identity. Model-specific adaptations may be linked from a card, but the complete technical guidance lives in the model's own file.

## 4. End-to-end library workflow

Research brief → source gathering and analysis → evidence-backed research handoff → structured card draft → schema validation → review → generation-model testing where relevant → approved/validated card → Telegram publication.

For an actual generation project:

Project brief + selected cards + target-model instruction file → compatibility analysis → model-appropriate prompt and settings → generation → evaluation → documented test record → knowledge update where justified.

## 5. Repository layout

- `config/` — category registry and Telegram topic-map example.
- `data/cards/drafts/` — entries being researched or reviewed.
- `data/cards/approved/` — reviewed entries ready for use.
- `data/cards/archived/` — superseded entries retained for history.
- `data/schemas/` — machine-readable data contracts.
- `models/` — model-specific instruction files and source notes.
- `docs/` — architecture, research method, operating guide, roadmap, and human-facing group description.
- `bot/` — Telegram bot application and publishing workflow.

## 6. Evidence and lifecycle

A card moves through explicit stages: `draft` → `research_in_progress` → `ready_for_review` → `approved` → `validated`. A card may return to research or testing when new evidence appears. Approval means the knowledge is reviewed; validation means the stated validation scope has actually been tested.

Keep official documentation, research-backed claims, experiments, hypotheses, and validated patterns distinguishable. Record model version, mode, workflow, settings, and reference roles for relevant tests.

## 7. Telegram boundary

Telegram is not the canonical database. The bot may eventually publish reviewed material from GitHub and route it to the correct forum topic using configuration. Until this automation exists and is tested, publication is manual. Telegram IDs and credentials are configuration, not card content. Secrets must be stored in deployment environment variables, never in the repository or ordinary chat.

## 8. Implementation constraints

- Start with portable text formats and an explicit schema.
- Keep model-specific instructions self-contained so they can be supplied to another AI assistant.
- Keep the system inexpensive and avoid requiring the user's computer to remain online.
- Do not claim that a planned component is implemented.
- Keep card data independent of a particular bot, hosting provider, or generation model.
