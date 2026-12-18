# AI Creative Library

AI Creative Library is a dual-use visual knowledge system: a practical library for people and a structured knowledge source for AI.

It is designed to help creators explore, select, combine, research, and apply visual directions across image and video projects. It is **not** merely a collection of finished prompts.

## Two ways to use the library

### For people: explore and build a visual direction

A creator can browse the library, understand individual visual elements, and combine them according to a project's needs. For example, a project might combine a visual style, a color system, a lighting approach, a composition method, and a creative concept.

The library should make each element understandable and selectable on its own, while also helping people see how elements can work together.

### For AI: interpret structured visual knowledge

The same library is stored in a machine-readable structure. AI systems can use the detailed descriptions and relationships in its cards to understand what a selected visual element means, identify the parameters that matter, and translate the combination into model-appropriate instructions.

The human-facing and AI-facing uses are not separate databases. They are two interfaces to the same underlying knowledge.

## What the library stores

The library contains structured knowledge about visual elements, including (but not limited to):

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

## Core conceptual rules

1. **Style is not identity.** A visual style describes the visual/rendering language, not a particular person's face, body, or identity. Subject identity is supplied separately through a reference or brief.
2. **Style is not concept.** A style describes how something is rendered. A creative concept describes the idea or visual device. They can be combined.
3. **The library is not a prompt dump.** Cards primarily store structured visual knowledge and reusable semantic blocks, not one universal finished prompt.
4. **Describe observable properties.** Avoid vague labels such as “beautiful,” “natural,” or “high quality” when concrete visual characteristics can be described instead.
5. **Keep knowledge modular.** Visual elements should be selectable independently and combinable without losing their meaning.
6. **Separate facts from hypotheses.** Official model documentation, our own experimental observations, and validated patterns must be clearly distinguished.
7. **Model-aware translation.** The same visual knowledge may need different wording, structure, or workflow for different generation models.

## How knowledge is created

A research template defines **what an AI researcher must investigate and describe**. Its fields are questions or dimensions to be examined, not values that must be manually pre-filled by the library maintainer.

For example, a photorealism card may ask the researcher to investigate pore distribution, pore visibility, skin micro-relief, fine lines, pigmentation, redness, and specular response. The researcher then studies reliable references and fills those fields with specific, actionable descriptions.

The research process should:
1. identify the scope and definition of the visual element;
2. investigate each required parameter;
3. use references and sources where appropriate;
4. describe concrete, observable characteristics;
5. record uncertainty, source quality, and gaps;
6. create modular prompt/description blocks derived from the researched knowledge;
7. validate the card for clarity, completeness, and usefulness.

## Model documentation and adaptation

Each generation model should have its own documentation/profile area. It may contain:
- official documentation and source links;
- supported inputs, modes, controls, and constraints;
- recommended prompt structure and syntax;
- known limitations and workflow requirements;
- our experimental observations;
- validated wording/patterns, with test context.

When preparing work for a model, use the relevant model profile alongside the selected library cards. Do not present an untested assumption as an official model capability or a validated result.

## Repository layout

- `config/` — category registry and configuration examples.
- `data/cards/` — structured visual knowledge cards.
- `data/schemas/` — card data structures and validation schemas.
- `models/` — model-specific documentation, profiles, and tested patterns.
- `bot/` — Telegram bot application and publishing workflow.
- `docs/` — project architecture, research process, and operating guidance.

## Current status

Foundation stage. The repository structure and initial taxonomy exist. Card and research schemas are still being designed and should not be treated as final until tested. Telegram credentials, real topic IDs, deployment settings, and production bot code are not yet configured.

## Security

- Never commit Telegram bot tokens, API keys, passwords, or private credentials.
- Store secrets in the hosting provider's environment variables.
- Keep private deployment configuration and sensitive identifiers out of public documentation.
