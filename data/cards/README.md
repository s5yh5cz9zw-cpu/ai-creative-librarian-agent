# Visual library cards

A card is a unit of researched visual knowledge. It should help a human understand an element and teach an AI assistant how to use that element correctly in a generation prompt.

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

The visual card's prompt-writing guidance is model-agnostic. Model-specific syntax, reference inputs, settings, and workflow belong in `models/`.

Do not make compatibility lists, compatibility ratings, or category relationship matrices a required part of a card.

## Research and review

The research method is defined in `docs/RESEARCH_TEMPLATE.md`.

**Important:** the current `data/schemas/visual-card.schema.json` is provisional. The project owner will review the actual card structure after the currently requested model instruction files are prepared. Do not treat the current set of schema fields as a final approved contract or use its compatibility/relationship fields as a settled requirement.

The file `visual-card.schema.yaml` is a deprecated pointer. The JSON file is the current draft reference only, pending the structure review.

## Current research drafts

- [VS-001 — PHOTOREALISM](drafts/VS-001-photorealism.md) — structured, model-agnostic style card draft; defines shared photographic principles and how to adapt them across image and video models. Ready for owner review; cross-model validation is pending.

Example IDs: `VS-001`, `CS-001`, `CP-001`, `LT-001`, `PO-001`, `MT-001`, `CC-001`, `TW-001`, `FS-001`, `DT-001`, `VR-001`.
