# Architecture

## 1. System overview

AI Creative Library is one visual-knowledge system with two ways to use it:

- **Human interface:** understand what a visual element means and decide whether to use it in a project.
- **AI interface:** learn the element's visual logic and use it to write better, task-appropriate prompts.

The same knowledge serves both audiences. GitHub is the canonical, versioned source of truth. Telegram is the human-facing browsing, navigation, and sharing interface.

## 2. Knowledge layers

1. **Taxonomy** — category definitions and stable IDs in `config/categories.yaml`.
2. **Research method** — what a research assistant must investigate and how to classify evidence in `docs/RESEARCH_TEMPLATE.md`.
3. **Library cards** — curated, reusable and model-agnostic visual knowledge in `data/cards/`, checked against `data/schemas/visual-card.schema.json`.
4. **Model instruction files** — self-contained, model- and version-specific guidance in `models/`, including prompt construction, reference handling, settings, constraints, and tested patterns.
5. **Human documentation** — project overview and how-to-use guide for the Telegram group.
6. **Telegram interface** — category topics, browsing, retrieval, and publication workflow.
7. **Hosting/configuration** — deployment, topic mapping, and secret management, independent of library content.

## 3. Separation of concerns

- **A library card** explains what a visual element or style is, which visual principles define it, and how an AI assistant should express those principles in a prompt.
- **A model instruction file** explains how a specific model/version works: its prompt format, reference handling, settings, and workflow.
- **A project brief and references** define what the user actually wants to depict: subject, identity, appearance, action, objects, setting, and other task-specific content.
- **A composed prompt** is created by preserving the user's brief, applying the card's visual-language guidance, and expressing it according to the target model's instructions.

A style card must not dictate arbitrary subject details. It must not assume a particular person, hair/eye/skin colour, age, outfit, pose, prop, location, or story unless that detail is inherently part of the researched element. It teaches the AI how to communicate the style, not what the image must contain.

Keep model-specific syntax and settings out of general style knowledge. Keep the card model-agnostic and let the model instruction file handle model-specific implementation.

## 4. End-to-end library workflow

Research brief → source gathering and analysis → evidence-backed research handoff → structured card draft → review of the card structure → model-specific prompt guidance is tested where relevant → material is made available in the library.

For an actual generation project:

User brief and references + selected visual card + target-model instruction file → prompt that preserves requested content and communicates the chosen visual language in the model's required format → generation → evaluation → recorded observations.

The library does not require cards to contain compatibility matrices or to score combinations of categories. Users choose the elements they want to bring into a project.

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

Keep official documentation, research-backed claims, experiments, hypotheses, and validated patterns distinguishable. Record model version, mode, workflow, settings, and reference roles for relevant tests.

The exact card fields and lifecycle are still being reviewed with the project owner. The current JSON Schema is provisional and must not be treated as an approved final structure. In particular, compatibility/relationship fields are not an agreed requirement.

## 7. Telegram boundary

Telegram is not the canonical database. The bot may eventually publish reviewed material from GitHub and route it to the correct forum topic using configuration. Until this automation exists and is tested, publication is manual. Telegram IDs and credentials are configuration, not card content. Secrets must be stored in deployment environment variables, never in the repository or ordinary chat.

## 8. Implementation constraints

- Start with portable text formats and an explicit schema.
- Keep model-specific instructions self-contained so they can be supplied to another AI assistant.
- Keep the system inexpensive and avoid requiring the user's computer to remain online.
- Do not claim that a planned component is implemented.
- Keep card data independent of a particular bot, hosting provider, or generation model.
