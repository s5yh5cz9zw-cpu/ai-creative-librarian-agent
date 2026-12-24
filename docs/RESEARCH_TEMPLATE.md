# Visual Knowledge Research Template

**Status:** working standard v1.0  
**Applies to:** research of any AI Creative Library entry  
**Output:** evidence-backed findings that can be curated into a library card

This template tells a research assistant **what to investigate and how to report it**. It is not a form the library owner must manually fill in, and empty research questions are not library content. The researcher investigates the relevant questions, writes findings in concrete language, and marks uncertainty honestly.

## 1. Research assignment

Before researching, establish:

- **Entry name:** the concept or visual element being studied.
- **Category:** use an existing category from `config/categories.yaml`.
- **Research scope:** what the entry covers and what it does not cover.
- **Intended use:** image, video, or both; broad creative use or a defined application.
- **Target audience:** what a person browsing the library needs to understand.
- **AI use:** what an AI system should be able to recognize, reason about, or translate into generation instructions.

Do not begin with a prompt. Begin by defining the visual phenomenon or practical visual choice being researched.

## 2. Define the concept and its boundaries

Write:

1. A concise operational definition.
2. The observable features that make the element recognizable.
3. What belongs inside its scope.
4. Related concepts that must remain separate.
5. Common naming overlaps or ambiguities.

Keep the library's conceptual boundaries intact:

- Style describes rendering language, not subject identity.
- A subject's identity is provided by a separate reference or brief.
- A creative concept is an idea or visual device, not a rendering style.
- A theme/world describes the setting or imagined world.
- Color, composition, lighting, posing, motion, fashion, and detail techniques remain independent dimensions.

Do not force a finding into the wrong category merely because two elements are often used together.

## 3. Build the research question set

Choose questions that are relevant to the category. A question is an instruction to investigate; it is not a pre-filled answer.

For every relevant parameter, ask:

- What can actually be seen or measured?
- Which features are characteristic, and which are optional variations?
- How does the parameter affect the final image or video?
- What changes when the parameter is stronger, weaker, absent, or combined with another parameter?
- Which parts are under a creator's or model's control?
- Which details are commonly confused with other visual phenomena?
- What evidence supports the description?
- What is unknown, disputed, or dependent on context?

### Example research dimensions by category

Use these as a question bank, not as mandatory fields for every entry.

| Category | Possible research dimensions |
|---|---|
| Visual styles | rendering logic, geometry/anatomy treatment, surface detail, material response, color rendering, tonal range, optical cues, consistency, characteristic deviations |
| Color systems | hue relationships, value structure, saturation distribution, temperature, dominant/support/accent roles, background interaction, contrast and accessibility |
| Composition | shot scale, camera angle, perspective, subject placement, negative space, depth layers, visual hierarchy, balance, cropping |
| Lighting | source size, direction, distance, softness, contrast, falloff, fill, practical sources, shadows, highlights, color temperature |
| Posing | body orientation, weight distribution, joint angles, gesture, balance, hand/head placement, silhouette, interaction with objects |
| Motion | action phases, direction, speed, acceleration, continuity, camera movement, subject movement, temporal transitions, physical plausibility |
| Creative concepts | central idea, visual device, metaphor, transformation, contradiction, narrative logic, variations, what makes the concept legible |
| Themes & worlds | setting, time, environment, spatial logic, atmosphere, world rules, props, recurring motifs |
| Fashion & styling | silhouette, fit, garment construction, fabric, layering, styling logic, accessories, movement and material response |
| Detail techniques | physical or digital mechanism, affected surface/region, scale, optical/material cause, visible signature, limitations |
| Complete visual recipes | component list, component roles, interaction logic, dependencies, repeatability, task and model context |

Adapt the question set to the actual subject. A photorealism study may need skin, anatomy, hair, materials, and optics; a motion study needs temporal and movement dimensions instead.

## 4. Gather and classify evidence

Prefer sources in this order, depending on the claim:

1. **Primary/official sources** for model features, supported inputs, syntax, settings, and documented limitations.
2. **Scientific and technical sources** for physical, perceptual, photographic, material, or computer-graphics explanations.
3. **Established specialist references** for domain terminology and practice.
4. **Visual references** for directly observable visual characteristics. Record what is visible; do not infer hidden production settings from an image.
5. **Controlled experiments** for behavior observed in a specific model, version, workflow, and settings.

Record for each source: source ID, title, publisher/author if available, URL or stable location, access date, evidence type, reliability, and which findings it supports.

Do not treat search-result snippets, unattributed social posts, or AI-generated summaries as primary evidence. They may help locate a source, but verify important claims against the source itself.

### Evidence labels — keep them distinct

- **Official:** explicitly stated by the model developer or responsible primary source. Use only for claims that source actually makes.
- **Research-backed:** supported by an identified scientific, technical, or specialist source.
- **Observed:** seen in an actual experiment. Record model/version, mode, workflow, relevant settings, and test conditions where known.
- **Validated:** repeated or otherwise sufficiently confirmed in documented tests. State the validation scope; do not imply universal behavior.
- **Hypothesis:** a plausible interpretation that has not yet been confirmed.
- **Unknown:** evidence is unavailable, inaccessible, or insufficient.

An observed result is not automatically validated. A visually plausible explanation is not automatically a fact.

## 5. Describe findings concretely

For each researched parameter, produce a finding with:

- **Parameter:** a clear, stable name.
- **Description:** what the parameter means in this entry.
- **Observable signals:** what a human can actually see.
- **Variation:** meaningful forms or ranges, where relevant.
- **Effect:** how the parameter changes the visual result.
- **Generation implications:** what a creator or AI should account for when trying to reproduce it.
- **Evidence status/confidence:** official, research-backed, observed, validated, hypothesis, or unknown; plus high/medium/low confidence where useful.
- **Sources:** IDs of the sources supporting the finding.
- **Limitations:** conditions where the description may not apply.

Prefer descriptions such as “small, unevenly distributed specular highlights break across the raised surface” over vague labels such as “beautiful texture,” “natural,” or “high quality.” Avoid turning aesthetic preferences into objective facts.

Do not fill fields just to make a card look complete. Use an explicit gap or unknown note when the evidence is missing.

## 6. Derive modular AI knowledge blocks

After researching the phenomenon, turn useful findings into small, reusable, model-agnostic semantic blocks.

A block should explain one coherent visual intention or group of closely related parameters. It should include:

- a stable block ID;
- purpose;
- the instruction/description itself;
- when it is useful;
- constraints or dependencies, if any;
- the research findings that support it.

Do not create one giant universal prompt. Do not mix subject identity, scene content, style, and model-specific syntax into a single block.

The final generation prompt is composed later, for a specific task and target model. Model-specific wording, syntax, reference handling, and settings belong in that model's profile, not in the general style card.

## 7. Analyze relationships and failure modes

For the researched element, record:

- elements it commonly works with and why;
- combinations that require care;
- combinations that create a genuine conflict;
- typical failure modes and their visible symptoms;
- plausible causes, clearly marked as hypotheses where not established;
- mitigations supported by evidence or tests.

Do not label two elements incompatible merely because the combination is uncommon. Explain the actual conflict or condition.

## 8. Human usability check

A person opening the card should be able to answer:

- What is this element?
- What does it look like in observable terms?
- What does it change in a project?
- When would I choose it?
- What can I combine it with?
- What should I watch out for?
- Which statements are established and which are uncertain?

Use accessible language first. Keep specialist terminology where it adds precision, and explain it.

## 9. AI usability check

An AI system reading the card should be able to:

- distinguish the entry from adjacent concepts;
- extract the parameters that define it;
- understand which parameters are central versus optional;
- use modular semantic blocks without guessing their meaning;
- preserve subject identity as a separate input;
- identify evidence gaps and uncertainty;
- consult a separate target-model profile before composing model-specific instructions.

If the model has to guess what a field means, the card is not ready.

## 10. Research handoff format

Before converting research into a library card, provide a compact handoff:

1. **Scope and definition**
2. **Key findings**, grouped by parameter
3. **Evidence table**, mapping findings to sources and evidence labels
4. **Uncertainties and open questions**
5. **Proposed semantic blocks**
6. **Compatibility and conflict notes**
7. **Failure modes**
8. **Suggested validation tests**
9. **Human-facing summary**
10. **Readiness recommendation:** draft, needs more research, ready for review, or ready to test

The handoff is a research result, not automatically an approved card. The card must be checked against `data/schemas/visual-card.schema.json` and reviewed before approval.

## 11. Quality gate

Do not mark an entry approved or validated until the applicable checks pass:

- scope and category are correct;
- the definition is distinct from neighboring concepts;
- claims are traceable to sources or explicitly marked as observations/hypotheses;
- descriptions are concrete and observable;
- AI semantic blocks are modular and model-agnostic;
- identity, concept, style, scene content, and model syntax are not conflated;
- limitations and meaningful failure modes are recorded;
- human and AI usability checks pass;
- validation claims match the actual tests performed.

When a category requires specialist or model-specific knowledge that is not available, state the gap and stop short of unsupported conclusions.
