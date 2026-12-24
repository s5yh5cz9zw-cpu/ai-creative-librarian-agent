# AI Creative Library

AI Creative Library is a dual-use visual knowledge system: a practical library for people and a structured knowledge source for AI.

It helps creators explore, select, combine, research, and apply visual directions across image and video projects. It is **not** merely a collection of finished prompts.

## Two ways to use the library

### For people: explore and build a visual direction

A creator can browse the library, understand individual visual elements, and combine them according to a project's needs. A project might combine a visual style, color system, lighting approach, composition method, posing direction, motion language, and creative concept.

Each element should be understandable and selectable on its own, while also helping people see how elements work together.

### For AI: interpret structured visual knowledge

The same library is stored in a machine-readable structure. AI systems use its cards to understand what a selected visual element means, identify the visual principles that define it, and learn how to express those principles correctly in a prompt while preserving the content of the user's brief.

The human-facing and AI-facing uses are not separate databases. They are two interfaces to the same underlying knowledge.

## What the library stores

- visual styles and rendering approaches;
- color systems and palettes;
- composition and framing;
- lighting;
- posing;
- motion and movement language;
- creative concepts and visual devices;
- themes and worlds;
- fashion and styling;
- detail techniques;
- complete visual recipes.

The initial category taxonomy is maintained in [config/categories.yaml](config/categories.yaml).

## Core principles

1. **Style is not identity.** A visual style describes rendering language, not a particular person's face, body, or identity. Subject identity comes from a separate reference or brief.
2. **Style is not concept.** A style describes how something is rendered. A creative concept describes the idea or visual device. They can be combined.
3. **The library is not a prompt dump.** Cards teach AI what a visual element means and how to write a prompt that communicates it; they do not prescribe a fixed subject, scene, or universal finished prompt.
4. **Describe observable properties.** Prefer concrete visual characteristics over vague labels such as “beautiful,” “natural,” or “high quality.”
5. **Keep knowledge modular.** Visual elements should be selectable independently and combinable without losing their meaning.
6. **Separate evidence classes.** Official documentation, research-backed findings, experiments, hypotheses, and validated patterns must not be conflated.
7. **Model-aware translation.** General visual knowledge is translated using a separate instruction file for the target generation model and version.

## How knowledge is researched

A research template defines what an AI researcher must investigate and how to report it. Its fields are research questions and dimensions, not values the maintainer must manually pre-fill.

The process defines scope, investigates relevant parameters, uses sources and visual references, records uncertainty, and creates guidance that teaches AI how to formulate prompts for the visual element without inventing task-specific content.

See [docs/RESEARCH_TEMPLATE.md](docs/RESEARCH_TEMPLATE.md).

## Model instruction files

Each generation model used in the project gets a separate, self-contained instruction file. It explains the model/version, supported modes and inputs, prompt construction, reference roles, settings, constraints, limitations, and tested patterns, with official facts distinguished from experiments.

These files are designed to be supplied to an AI assistant as context before asking it to work with that specific model. Do not assume that prompt formats or settings transfer between models or versions.

## Repository layout

- `config/` — category registry and Telegram topic-map example.
- `data/cards/` — structured visual knowledge cards.
- `data/schemas/` — machine-readable card structures and validation schemas.
- `models/` — self-contained, model-specific instruction files.
- `docs/` — research process, architecture, operating guide, and human-facing group documentation.
- `bot/` — Telegram bot application and publishing workflow.

## Current status

The repository foundation, initial taxonomy, research template, and draft JSON card schema are present. The schema still needs to be tested against a real card. The group guide, individual model instruction files, the first card, and practical validation are upcoming work. The Telegram bot and production deployment are not implemented yet.

## Security

- Never commit Telegram bot tokens, API keys, passwords, or private credentials.
- Store secrets in hosting-provider environment variables.
- Keep private deployment configuration and sensitive identifiers out of public documentation.
