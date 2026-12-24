# Project Roadmap

This is the working sequence agreed with the project owner. Keep these five steps in this order.

## Step 1 — Complete the project documentation and standards

**Goal:** establish a reliable foundation before creating the first visual-style entry.

- [ ] Document the library's purpose, principles, architecture, and working process.
- [ ] Define how AI research is conducted and how sources/evidence are classified.
- [ ] Define the human-facing and AI-facing structure of a library card.
- [ ] Add and review a machine-readable card schema.
- [ ] Define the standard structure for self-contained model instruction files.

**Exit condition:** the repository explains how the library works, how research becomes a card, how a card is structured, and how model-specific guidance will be documented.

## Step 2 — Prepare the group's main-page description and model instruction files

**Goal:** prepare the material people and AI assistants will use.

### A. Main-page description for the Telegram group

Prepare a clear Russian-language guide for a new member. It should explain:

- what AI Creative Library is and what it is not;
- what each group topic/category contains;
- where to find styles, color systems, composition, lighting, posing, motion, concepts, themes, fashion, detail techniques, and complete recipes;
- how to browse and choose an element;
- how to combine several elements for one project;
- how to use model instruction files;
- how to understand draft, approved, and tested statuses;
- how to suggest corrections or request a new entry.

### B. Individual instruction files for the generation models currently used by the project owner

Create a separate, self-contained file for each relevant model and version. The owner should be able to give the file to another AI assistant so that it can work with that particular model correctly.

Each file should cover, where supported and documented:

- exact model/version and task modes;
- official documentation and source links;
- supported inputs and reference-image roles;
- how a prompt must be structured for that model and what each part should contain;
- syntax, constraints, and task-specific prompt differences;
- available settings and parameters, their effects, and valid ranges/defaults when documented;
- workflow requirements, dependencies, and practical constraints;
- limitations and common failure modes;
- complete examples and tested patterns;
- a clear separation between official facts, personal observations, and validated practices.

Research the current official documentation when each file is created. Do not copy assumptions from one model/version to another, invent parameter ranges, or present an experiment as an official capability. Record unknowns and the date/version of the research.

**Exit condition:** the group introduction is ready, and each selected model has a practical, self-contained instruction file.

## Step 3 — Publish the prepared materials in the Telegram group

**Goal:** make the library understandable and usable in its home interface.

- Publish and pin the main-page description.
- Publish the model instruction files in a clearly named and findable location.
- Verify that category topics exist and correspond to the repository taxonomy.
- Explain where each type of material belongs.
- Check that navigation is clear for a new member.

GitHub remains the canonical source of truth; Telegram is the human-facing browsing and sharing interface. Do not claim automatic synchronization unless it has been implemented and tested.

**Exit condition:** a new member can understand how to use the group and find the model instructions.

## Step 4 — Create the first visual-style card

**First test entry:** `VS-001 — PHOTOREALISM`.

- Follow `docs/RESEARCH_TEMPLATE.md`.
- Research the relevant visual dimensions and collect reliable sources.
- Separate supported findings from interpretation, uncertainty, and hypotheses.
- Prepare the human-facing explanation and AI semantic blocks.
- Check the card against `data/schemas/visual-card.schema.json`.
- Keep model-specific prompt syntax and settings in the corresponding model instruction files.
- Review the card before publishing it.

**Exit condition:** the first Photorealism card is complete, structured, and ready for practical testing.

## Step 5 — Test the card and create the first project

**Goal:** verify that the library works in a real creative workflow.

- Choose a concrete project brief and target generation model.
- Read the Photorealism card together with the target model's instruction file.
- Compose a model-appropriate prompt and settings from the documented knowledge.
- Generate and assess results against explicit visual criteria.
- Record model/version, mode, workflow, settings, references, and observations.
- Identify what worked, what failed, and what needs revision.
- Update the card only when the tests justify the change.
- Document the first end-to-end project as the library's initial practical case.

**Exit condition:** one real project has been completed and evaluated using the library, and the card reflects what the test actually established.

## Working rules

- Keep the five steps in this order.
- Complete and review the current step before treating the next one as finished.
- Do not turn planned features into claims about existing functionality.
- Ask only for information that is genuinely missing; do not make the owner repeat decisions already recorded.
- Do not invent model capabilities, prompt syntax, settings, or test results.
- Keep source files versioned in GitHub and publish reviewed material to Telegram.
