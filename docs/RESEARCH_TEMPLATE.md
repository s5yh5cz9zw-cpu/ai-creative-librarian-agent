# Visual Knowledge Research Template

**Status:** working standard v1.0  
**Applies to:** research of any AI Creative Library entry  
**Outputs:** (1) a detailed, model-agnostic AI style-instruction file and (2) a concise human-facing Telegram card with illustrative, unnumbered examples and a link to that file

This template tells a research assistant **what to investigate and how to report it**. It is not a form the library owner must manually fill in, and empty research questions are not library content. The researcher investigates the relevant questions, writes findings in concrete language, and marks uncertainty honestly.

For visual styles, research produces two separate artifacts: the detailed model-agnostic AI style instruction in `style-instructions/`, and the concise human-facing Telegram card in `data/cards/`. The Telegram card describes the style, includes illustrative, unnumbered example images for people, and links to the AI style instruction. It does not replace that file. The AI style instruction is supplied to an AI assistant together with the target model's separate instruction from `models/`.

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

1. A concise operational definition of the visual element.
2. The visual logic that makes it recognizable.
3. Which properties are essential to the element and which are variable.
4. What belongs inside its scope and what must remain separate.
5. Common naming overlaps or ambiguities.

Keep the library's conceptual boundaries intact:

- A visual style describes **how content is rendered**, not what the content must depict.
- Subject identity, appearance, clothing, pose, objects, setting, and story come from the user's brief or references unless the researched element itself specifically concerns one of those things.
- A style card must not prescribe an arbitrary example subject, face, hair colour, clothing, or prop as though it were part of the style.
- A creative concept is an idea or visual device, not a rendering style.
- A theme/world describes the setting or imagined world.
- Color, composition, lighting, posing, motion, fashion, and detail techniques remain distinct visual dimensions.

For a style entry, investigate the style's rendering principles and the language needed to communicate those principles in a prompt. Do not turn one reference image or one example into a fixed recipe for all future images.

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
- **Meaning:** what this parameter means within the researched element.
- **Observable signals:** what a person can actually see.
- **Role in the style/element:** why it matters and whether it is defining, supporting, optional, or task-dependent.
- **Variation:** how it may change with the subject, scene, medium, or creative brief.
- **Prompt-writing implication:** what the AI should communicate in a prompt when this property is relevant, and how to express it clearly.
- **Evidence status/confidence:** official, research-backed, observed, validated, hypothesis, or unknown; plus high/medium/low confidence where useful.
- **Sources:** IDs of sources supporting the finding.
- **Limitations:** conditions where the description may not apply.

**Critical distinction: research the visual principle; do not fill in a subject-specific value.**

For example, a Photorealism card may explain that skin rendering should preserve plausible surface variation, fine-scale texture, and physically coherent light response. It must not tell the AI that every subject should have a particular skin tone, pore size, redness, makeup, age, or facial feature. Those values depend on the person/reference and the task.

Likewise, a style card may explain how fabric should be rendered when fabric is present, but must not require a particular garment or material in every prompt.

Prefer descriptions such as “describe material response consistently with the material shown in the brief or reference” over instructions that invent a specific material. Avoid vague labels such as “beautiful texture,” “natural,” or “high quality.” Do not turn aesthetic preferences into objective facts.

Do not fill fields just to make a card look complete. Use an explicit unknown or research-gap note when evidence is missing.

## 6. Create the detailed AI style-instruction file

This is the detailed AI-facing artifact stored in `style-instructions/`. It must teach another AI assistant **what the visual element means and how to write a prompt that communicates it correctly**, while adapting that guidance to the user's actual task. It is not the short Telegram card.

For a visual-style card, the guidance must explain:

1. **What the style is:** its rendering logic, defining visual principles, and how it differs from nearby styles.
2. **What to pay attention to:** the observable parameters that make the style recognizable.
3. **How to translate it into prompt language:** which properties should be described, how specifically, and how they relate to one another.
4. **How to adapt it to different content:** how the same style guidance applies to a portrait, product, landscape, fashion image, character, or other subject without changing the requested content.
5. **What not to invent:** subject identity, physical appearance, hair/eye/skin colour, age, clothing, pose, objects, location, composition, or story must come from the user's brief or references, not from an arbitrary example in the style card.

The AI guidance should be **instructional, not prescriptive about image content**. It teaches the assistant how to formulate the style part of a prompt; it does not supply a fixed scene or one universal finished prompt.

Use conditional language where needed: “when a person is present, describe skin and facial rendering in relation to the supplied reference”; “when a reflective surface is present, describe its highlight and reflection behaviour.” Do not turn these conditional dimensions into required content for every prompt.

### Keep three sources of instruction separate

- **User brief and references:** what or who should appear, the requested action, setting, objects, composition preferences, and any required content.
- **Library card:** what the selected style or visual element means and how to express its visual logic in the prompt.
- **Model instruction file:** the target model's own syntax, prompt format, supported reference roles, settings, and workflow requirements.

The final prompt is assembled from these sources. The card itself remains model-agnostic: it does not prescribe model-specific syntax or settings.

Reusable semantic blocks may be used to organize the guidance, but they must teach how to describe the style, not hard-code a particular subject or scene.

## 7. Record limitations and common misinterpretations

For the researched element, record:

- visual properties that are often confused with the element but are not defining;
- common prompt-writing mistakes that weaken or distort the element;
- details an AI may incorrectly invent when it treats an example as a fixed template;
- visible failure modes and their symptoms;
- plausible causes, clearly marked as hypotheses where not established;
- mitigations supported by evidence or tests.

Do not create a required compatibility matrix or compatibility rating between library categories. The user may choose and combine elements for a project, but compatibility analysis is not a required part of an individual card.

## 8. Create the human-facing Telegram card

After the research has been distilled into the AI style-instruction file, create a separate compact Telegram card for people browsing the library. It should include:

- the style ID and name;
- a plain-language definition of the style;
- a short set of characteristic visible traits;
- when a person might choose the style;
- illustrative visual examples accompanying the Telegram post, selected to help people recognize the style; do not assign reference numbers or IDs;
- a clearly visible link labelled `AI STYLE INSTRUCTION` to the corresponding detailed file in `style-instructions/`.

Keep this Telegram card brief and easy to scan. Do not copy the full research, prompt-writing method, source history, or model settings into it. The linked AI style-instruction file is provided to an AI assistant with the relevant project brief. The images displayed with the Telegram card are examples for human orientation only; they are not model input references unless the user explicitly selects one for the current project.

## 9. Human usability check

A person opening the card should be able to answer:

- What is this element?
- What does it look like in observable terms?
- What does it change in a project?
- When would I choose it?
- What can I combine it with?
- What should I watch out for?
- Which statements are established and which are uncertain?

Use accessible language first. Keep specialist terminology where it adds precision, and explain it.

## 10. AI usability check

An AI system reading the detailed AI style-instruction file should be able to:

- explain what the selected style or element means without relying only on its name;
- identify its defining visual principles and relevant parameters;
- understand how to express those principles clearly in a prompt;
- adapt the style guidance to different subjects and project briefs;
- preserve content, identity, appearance, and scene details supplied by the user;
- avoid inventing fixed hair, eye, or skin colour, age, clothing, pose, objects, or setting;
- distinguish conditional parameters (relevant only when a certain object/material/subject is present) from universal principles;
- combine the style instruction's model-agnostic guidance with the separate instruction file for the target model;
- recognize evidence gaps and uncertainty.

If the AI style-instruction file causes the AI to reproduce one example's subject details instead of applying the visual language to the user's requested content, it is not ready.

## 11. Research handoff format

Before preparing the two deliverables, provide a compact research handoff:

1. **Scope and definition**
2. **Key findings**, grouped by parameter
3. **Evidence table**, mapping findings to sources and evidence labels
4. **Uncertainties and open questions**
5. **AI prompt-writing guidance** for the detailed style-instruction file
6. **Common misinterpretations and failure modes**
7. **Suggested validation tests**
8. **Human-facing summary** for the Telegram card
9. **Proposed illustrative examples** — identify the kinds of images that would help a person understand the style; do not number them or treat them as generation inputs
10. **Readiness recommendation** for each artifact

The handoff is a research result, not automatically an approved Telegram card or AI style instruction. The card schema remains subject to review with the project owner.

## 12. Quality gate

Do not treat an entry as ready for review until the applicable checks pass:

- scope and category are correct;
- the definition distinguishes the element from adjacent concepts;
- claims are traceable to sources or explicitly marked as observations/hypotheses;
- descriptions are concrete and observable;
- the detailed AI style instruction explains how to write prompts that communicate the element's visual logic;
- the Telegram card is short, human-readable, includes illustrative unnumbered style examples, and contains one link to the correct AI style instruction;
- guidance adapts to different subjects and briefs rather than prescribing example-specific content;
- subject identity and project-specific details remain separate from style;
- model-specific syntax/settings are left to the target model instruction file;
- the AI style instruction and the human-facing Telegram card are separate artifacts;
- limitations and meaningful failure modes are recorded;
- human and AI usability checks pass.

Do not make compatibility analysis a mandatory part of research or of a card. When evidence is missing, record the gap instead of guessing.
