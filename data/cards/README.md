# Visual library cards

A Telegram card is a concise, human-facing introduction to a visual style or other library element. It helps people understand the element, view illustrative visual examples, and open the detailed AI instruction file.

## What a human-facing style card contains

- Style ID and name, e.g. `VS-001 — PHOTOREALISM`.
- A short, accessible definition of the style.
- A few characteristic visible traits.
- When the style is useful.
- Illustrative images accompanying the Telegram post to help people see and recognize the style. Do not number them or treat them as model-input references.
- A clearly visible `AI STYLE INSTRUCTION` link to the matching detailed file in `style-instructions/`.

Keep Telegram cards quick to scan. Do not put long research, prompt-writing methodology, technical settings, or model-specific syntax in them.

## Keep the three knowledge layers separate

1. **User brief and project references** — what should appear: subject, identity, action, objects, setting, story, and project-specific art direction.
2. **AI style-instruction file** — what the selected visual style means and how an AI assistant should communicate it in a prompt. This file is detailed and model-agnostic.
3. **Model instruction file** — how to format and execute the prompt for the exact model/version/task mode, including supported references, syntax, controls, settings, and workflow.

For generation, provide the AI assistant with both the selected style-instruction file and the exact model/task-mode instruction file. The Telegram card itself is not a generation manual.

A style entry must not prescribe a default person, face, hair/eye/skin colour, age, outfit, pose, prop, location, or story. Those are supplied by the user's brief or references unless the researched element itself specifically concerns that property.

Do not make compatibility lists, compatibility ratings, or category relationship matrices a required part of a card.

## Research and review

The research method is defined in `docs/RESEARCH_TEMPLATE.md`.

**Important:** the current `data/schemas/visual-card.schema.json` is provisional. The project owner will review the actual card structure after the current model-instruction files are prepared. Do not treat the current set of schema fields as a final approved contract or use its compatibility/relationship fields as a settled requirement.

The file `visual-card.schema.yaml` is a deprecated pointer. The JSON file is the current draft reference only, pending the structure review.

## Current research drafts

- [VS-001 — PHOTOREALISM](drafts/VS-001-photorealism.md) — human-facing Telegram card with three selected illustrative images stored in examples/VS-001-photorealism/. The images are for human orientation only and are not model-input references by default.
- **AI STYLE INSTRUCTION:** [VS-001 — PHOTOREALISM](../../style-instructions/VS-001-photorealism.md) — detailed, model-agnostic file for an AI assistant; cross-model validation is pending.
- [MiniMax H3 — R2V](drafts/MINIMAX-H3-R2V.md) — concise human-facing model card.
- **AI INSTRUCTION:** [MiniMax H3 — R2V](../../models/minimax-h3-r2v.md) — detailed model-specific prompt and workflow guide.

Example IDs: `VS-001`, `CS-001`, `CP-001`, `LT-001`, `PO-001`, `MT-001`, `CC-001`, `TW-001`, `FS-001`, `DT-001`, `VR-001`.
