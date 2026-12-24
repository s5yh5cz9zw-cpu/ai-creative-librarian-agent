# Visual library cards

Each card is a reusable unit of researched visual knowledge. It must help a human understand and select an element and help an AI system interpret it without guessing.

## Canonical structure

- Schema: `data/schemas/visual-card.schema.json`
- Research method: `docs/RESEARCH_TEMPLATE.md`
- Card lifecycle and project sequence: `docs/ROADMAP.md`

The JSON Schema is the canonical machine-readable contract. The legacy `visual-card.schema.yaml` file is retained only as a pointer to the JSON Schema and must not be used to validate new cards.

## Lifecycle

1. Define the entry's category and scope.
2. Research relevant dimensions and sources.
3. Prepare the research handoff.
4. Convert curated findings into a card.
5. Validate the card against the JSON Schema.
6. Review its content, evidence, and human/AI usability.
7. Test only the parts that require generation-model validation.
8. Approve and publish the reviewed entry.

Suggested storage:

- `drafts/` — entries being researched or reviewed.
- `approved/` — reviewed entries ready for use.
- `archived/` — superseded entries retained for history.

A card marked `validated` must include test context that justifies that status.

## Card design rules

- Keep general visual knowledge separate from model-specific prompt syntax and settings.
- Use small, reusable semantic blocks rather than one universal finished prompt.
- Keep subject identity separate from style.
- Record sources and uncertainty.
- Do not describe a card as tested or validated unless the relevant tests were actually performed.

Example IDs: `VS-001`, `CS-001`, `CP-001`, `LT-001`, `PO-001`, `MT-001`, `CC-001`, `TW-001`, `FS-001`, `DT-001`, `VR-001`.
