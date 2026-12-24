# Visual library cards

A Telegram card is a concise, human-facing introduction to a visual style or other library element. It helps people understand the element, inspect its numbered visual references, and open the detailed AI instruction file.

## Central rule for AI-facing cards

A card explains:

- what the style/visual element means;
- which visual principles define it;
- which observable parameters matter;
- how to express those principles in prompt language;
- how to adapt the guidance to the user's actual subject, scene, and references.

A card does **not** prescribe a default person, face, hair/eye/skin colour, age, outfit, pose, prop, location, or story. Those are supplied by the user's brief or references unless the researched element itself specifically concerns that property.

Keep these three sources separate:

1. User brief and references — what should appear.
2. Visual card — how the selected style/element should be represented and described in a prompt.
3. Model instruction file — how to format and parameterize that prompt for the chosen model/version.

Detailed model-agnostic visual-style guidance is stored separately in `style-instructions/`. Model-specific syntax, reference inputs, settings, and workflow belong in `models/`. For generation, supply the AI assistant with both the selected style-instruction file and the exact model/task-mode instruction file.

Do not make compatibility lists, compatibility ratings, or category relationship matrices a required part of a card.

## Research and review

The research method is defined in `docs/RESEARCH_TEMPLATE.md`.

**Important:** the current `data/schemas/visual-card.schema.json` is provisional. The project owner will review the actual card structure after the currently requested model instruction files are prepared. Do not treat the current set of schema fields as a final approved contract or use its compatibility/relationship fields as a settled requirement.

The file `visual-card.schema.yaml` is a deprecated pointer. The JSON file is the current draft reference only, pending the structure review.

## Current research drafts

- [VS-001 — PHOTOREALISM](drafts/VS-001-photorealism.md) — human-facing Telegram card draft. The numbered visual-reference set is still to be selected and added.
- **AI STYLE INSTRUCTION:** [VS-001 — PHOTOREALISM](../../style-instructions/VS-001-photorealism.md) — detailed, model-agnostic instruction for an AI assistant; cross-model validation is pending.

Example IDs: `VS-001`, `CS-001`, `CP-001`, `LT-001`, `PO-001`, `MT-001`, `CC-001`, `TW-001`, `FS-001`, `DT-001`, `VR-001`.
