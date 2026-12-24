# Model instruction files

This directory contains self-contained operating guides for the generation models used in AI Creative Library projects.

Each model gets its own file. A file should be useful when copied or attached to a separate AI assistant that has no access to the rest of the repository.

## Purpose

The instruction file teaches the assistant how to work with one exact model/version. It is not just a list of links or a generic prompt template.

It should explain:
- what the model and version can do;
- which task modes and inputs are supported;
- how prompts must be structured for the relevant mode;
- what information each prompt section should contain;
- how reference images are interpreted and how their roles/order should be specified;
- which settings and parameters are available, what they control, and which values are documented;
- workflow requirements, dependencies, and known constraints;
- limitations and recurring failure modes;
- complete examples and patterns actually tested.

## Evidence standard

Every important statement must be identifiable as one of:

- **Official** — explicitly documented by the model developer.
- **Observed** — found in a real experiment; include the test context.
- **Validated** — repeatedly confirmed in tests within a stated scope.
- **Unknown / unverified** — not confirmed; do not invent an answer.

Keep personal observations separate from official capabilities. Record the model/version and research date. Re-check the file when the developer changes documentation or releases a materially different version.

## File naming

Use a predictable name, for example:

- `qwen-image-<version>.md`
- `flux-<model-or-version>.md`
- `minimax-h3-<version>.md`
- `wan-<version>.md`

Choose exact names only after confirming the model/version the owner actually uses.

## Template

Use [MODEL_INSTRUCTION_TEMPLATE.md](MODEL_INSTRUCTION_TEMPLATE.md) when creating a model guide. Do not create model-specific files by copying assumptions from another model.
