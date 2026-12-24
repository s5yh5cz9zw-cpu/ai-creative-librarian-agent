# Project Roadmap

This is the agreed working sequence for turning AI Creative Library from a repository foundation into a usable Telegram library and a tested visual-workflow tool.

## Step 1 — Establish the documentation and data foundation

**Goal:** make the rules and structure clear before creating entries.

- [x] Read the existing repository documentation and inspect the current structure.
- [ ] Define the research method and evidence labels.
- [ ] Define the human-facing and AI-facing card structure.
- [ ] Add a machine-readable card schema.
- [ ] Align the README, architecture, and AI operating guide with the agreed process.

**Exit condition:** a researcher can follow one documented method, and a card can be checked against one explicit schema.

## Step 2 — Write the Telegram group's main-page description

**Goal:** make the group understandable to a new member.

Prepare a clear Russian-language introduction explaining:

- what AI Creative Library is and what it is not;
- what each topic/category contains;
- how to browse and choose a visual element;
- how to combine several elements for one project;
- how to use model instruction files;
- how to interpret draft, approved, and tested material;
- how to suggest corrections or request a new entry.

The text should be useful on its own and should not promise bot features that are not implemented.

## Step 3 — Prepare model-specific instruction files

**Goal:** create self-contained files that can be given to an AI assistant before working with a particular generation model.

Create one file per model actually used in the user's workflows. Each file should explain, as far as current reliable documentation allows:

- exact model name/version and task modes;
- official documentation and source links;
- prompt structure and what each part should contain;
- supported inputs and reference-image roles;
- controls, parameters, and settings;
- workflow requirements and dependencies;
- limitations and common failure modes;
- examples and prompt patterns;
- separate sections for official facts, personal observations, and validated practices.

Research official model documentation at the time each file is created. Do not assume that two versions behave identically. Do not invent parameter ranges, syntax, or capabilities. Include unknowns and version/date context. The file must be self-contained enough to be supplied to another AI model as working context.

## Step 4 — Publish the foundation to the Telegram group

**Goal:** make the group usable and aligned with the repository.

- Publish/pin the main-page description.
- Establish or verify the category topics.
- Publish the relevant model instruction files in a clear, findable location.
- Keep the GitHub repository as the canonical source and Telegram as the convenient interface.
- Verify navigation and topic mapping manually.

Do not claim automatic synchronization until it exists and has been tested.

## Step 5 — Create the first visual-style card

**First test entry:** `VS-001 — PHOTOREALISM`.

- Follow the research template.
- Research observable visual dimensions and collect sources.
- Separate findings from assumptions.
- Build the human-facing explanation and AI semantic blocks.
- Check the result against the card schema.
- Keep model-specific prompt wording in the appropriate model profiles.

## Step 6 — Test the card and complete the first project

**Goal:** find out whether the card is useful in actual creative work.

- Select a clearly defined project brief and target model.
- Combine the Photorealism card with the relevant model instruction file.
- Compose a model-appropriate prompt and settings from the documented knowledge.
- Generate and assess results against explicit visual criteria.
- Record model/version, workflow, settings, references, and observations.
- Update the card only where tests justify it.
- Document the first end-to-end project as the library's initial practical case.

## Working rules

- Complete and review one stage before treating the next as finished.
- Preserve the user's creative decisions and previously recorded project context.
- Ask only for information that is genuinely missing.
- If official model documentation or experimental evidence is unavailable, state the limitation rather than guessing.
- Keep all changes versioned in GitHub; do not publish drafts as approved knowledge.
