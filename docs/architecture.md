# Architecture

## 1. System overview

AI Creative Library is one visual-knowledge system with two ways to use it:

- **Human interface:** browse Telegram cards, understand a visual element, inspect illustrative visual examples, and decide whether to use it.
- **AI interface:** combine the selected style's detailed AI instruction with the selected model's separate instruction to prepare an appropriate generation prompt.

GitHub is the canonical, versioned source of truth. Telegram is the human-facing browsing, navigation, and sharing interface.

## 2. Knowledge layers

1. **Taxonomy** — category definitions and stable IDs in `config/categories.yaml`.
2. **Research method** — what a research assistant must investigate and how to classify evidence in `docs/RESEARCH_TEMPLATE.md`.
3. **Human-facing Telegram cards** — concise descriptions of styles and other visual elements, with illustrative, unnumbered visual examples and a link to the AI style-instruction file; stored in `data/cards/`.
4. **AI style-instruction files** — detailed, model-agnostic explanations of visual styles and how to express them in generation prompts; stored in `style-instructions/`.
5. **Model instruction files** — self-contained, model- and version-specific guidance in `models/`, including prompt construction, reference handling, settings, constraints, and tested patterns.
6. **Human documentation** — project overview and how-to-use guide for the Telegram group.
7. **Telegram interface** — category topics, browsing, retrieval, visual examples, and publication workflow.
8. **Hosting/configuration** — deployment, topic mapping, and secret management, independent of library content.

## 3. Separation of concerns

- **Telegram style card:** helps a person recognize and choose a style. It contains the style ID/name, a short description, characteristic visible traits, when to use it, illustrative visual examples, and a link to the AI style-instruction file.
- **AI style-instruction file:** defines the style's visual logic and teaches an AI assistant how to communicate that style in prompts. It is model-agnostic.
- **Model instruction file:** explains how a specific model/version/task mode works: its prompt format, reference handling, settings, and workflow.
- **User brief and project references:** define what must be depicted — subject, identity, appearance, action, objects, setting, story, and project-specific art direction.
- **Composed prompt:** preserves the user brief, applies the selected style principles, and expresses them according to the target model's instructions.

A style instruction must not dictate arbitrary subject details. It must not assume a particular person, hair/eye/skin colour, age, outfit, pose, prop, location, palette, or story unless that detail is inherently part of the researched element.

For a generation task, the AI assistant uses the user's brief + selected AI style instruction + exact target-model instruction. These are complementary files, not alternatives.

## 4. End-to-end library workflow

Research brief → evidence gathering and analysis → detailed AI style instruction → concise Telegram card with illustrative, unnumbered visual examples and a single link to the detailed file → owner review → publication.

For an actual generation project:

User brief and project references + selected AI style instruction + target-model instruction → model-appropriate prompt preserving the requested content and visual style → generation → evaluation → recorded observations.

The library does not require cards to contain compatibility matrices or to score combinations of categories. Users choose the elements they want to bring into a project.

## 5. Repository layout

- `config/` — category registry and Telegram topic-map example.
- `data/cards/drafts/` — draft human-facing Telegram cards.
- `data/cards/approved/` — reviewed Telegram cards ready for use.
- `data/cards/archived/` — superseded cards retained for history.
- `data/schemas/` — machine-readable data contracts for card metadata.
- `style-instructions/` — detailed, reusable, model-agnostic AI instructions for visual styles.
- `models/` — model-specific instructions and source notes.
- `docs/` — architecture, research method, operating guide, and human-facing group documentation.
- `bot/` — Telegram bot application and publishing workflow.

## 6. Evidence and lifecycle

Keep official documentation, research-backed claims, experiments, hypotheses, and validated patterns distinguishable. Record model version, mode, workflow, settings, and reference roles for model-specific tests.

A style instruction may contain well-supported photographic/artistic principles before cross-model validation is complete. Clearly state what is research-backed, what is a library synthesis, what has been observed in a specific model, and what remains unvalidated.

The exact card metadata schema and lifecycle remain subject to owner review. Do not treat provisional schema fields as a final approved contract.

## 7. Telegram boundary

Telegram is the human-facing library interface. A style card may be accompanied by unnumbered illustrative images so a person can see what the style looks like. These images are for human orientation only, not for submission to a generation model.

The AI STYLE INSTRUCTION link in the Telegram card points to the corresponding file in `style-instructions/`. When generating, the user supplies that file together with the exact model instruction from `models/`.

Telegram is not the canonical database. The bot may eventually publish reviewed material from GitHub and route it to the correct forum topic using configuration. Until this automation exists and is tested, publication is manual. Telegram IDs and credentials are configuration, not card content. Secrets must be stored in deployment environment variables, never in the repository or ordinary chat.

## 8. Implementation constraints

- Keep human-facing cards short and clear. Accompany them with unnumbered illustrative images that show the style to people; do not treat these images as model references.
- Keep AI style instructions detailed enough to teach the visual language but independent from specific generator syntax.
- Keep model-specific instructions self-contained and exact to model/version/task mode.
- Keep the system inexpensive and avoid requiring the user's computer to remain online.
- Do not claim that a planned component is implemented.
- Keep card content independent of a particular bot, hosting provider, or generation model.
