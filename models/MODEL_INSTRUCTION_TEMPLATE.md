# [MODEL NAME] — AI WORKING INSTRUCTIONS

> **Purpose:** this file is designed to be supplied to an AI assistant before it works with this exact generation model. Read the whole file before writing prompts, suggesting settings, or interpreting references. Do not transfer rules from other models unless this file explicitly confirms they apply.

## 0. File metadata

- Model:
- Exact version / release:
- Developer:
- Model family / variant:
- Supported environment(s):
- Research last checked:
- Documentation status: draft / reviewed
- Known version limitations:

## 1. What this model is for

Explain the model's intended capabilities and intended use in plain language. Distinguish official product claims from independently observed behavior.

## 2. Official sources

List the developer's current documentation, technical reports, release notes, API references, workflow guides, and other primary sources.

For each source include:
- title;
- publisher;
- direct URL;
- publication/update date when available;
- date checked;
- which sections or claims it supports.

Do not use a search-result snippet as proof. Open and inspect the underlying source.

## 3. Task modes and capabilities

Document each mode separately, for example:
- text-to-image;
- image-to-image;
- image/reference-to-video;
- video continuation or editing;
- inpainting/outpainting;
- other model-specific modes.

For every mode specify:
- whether it is officially supported;
- accepted input types;
- output type and limits;
- mode-specific requirements;
- controls and restrictions;
- important differences from other modes.

Do not list an inferred capability as official.

## 4. Input and reference handling

Explain every supported input/reference type and its exact role.

For image references, document where relevant:
- identity / character reference;
- appearance or styling reference;
- pose / body-position reference;
- composition / framing reference;
- environment / background reference;
- object / product reference;
- first-frame reference;
- style reference;
- other model-specific reference roles.

Explain:
- whether the model distinguishes these roles explicitly or only through prompt wording/workflow;
- how to assign each reference a role;
- how to specify reference order and identify images unambiguously;
- whether the first frame is treated as an exact starting frame or as a loose visual guide;
- supported reference counts, formats, and resolution limits, if officially documented;
- known conflicts and practical limitations.

If role behavior comes from experiments rather than official documentation, label it Observed or Validated and include the test context.

## 5. Prompt construction — most important section

Explain how a prompt for this model must be built.

### 5.1 Official prompt format

Record the official format or syntax exactly as documented, if one exists. If the developer does not specify a rigid format, say so. Do not invent mandatory section names.

### 5.2 Recommended prompt structure

Describe the most reliable structure for each relevant task mode. For every prompt section, explain:
- what information belongs there;
- what level of detail is useful;
- what should not be placed there;
- how it interacts with the other sections.

Possible information dimensions (include only what is useful for this model/task):
- subject and action;
- identity consistency and reference roles;
- scene/environment;
- composition, camera position, framing, and lens language;
- lighting;
- visual style and rendering characteristics;
- materials, textures, and fine detail;
- motion, camera movement, timing, and temporal continuity;
- audio, speech, or sound design for audio-capable modes;
- constraints and exclusions, where the model supports them.

### 5.3 Language and wording

Document language behavior, token/word sensitivity, natural-language versus structured syntax, weighting syntax, negative-prompt behavior, and special tokens only when confirmed.

### 5.4 Mode-specific differences

Do not assume the same prompt format works for image and video modes. Explain the changes required for each task mode.

### 5.5 Prompt assembly checklist

Provide a practical checklist an assistant should follow before returning a prompt for this model.

## 6. Settings and parameters

Create a separate table for each task mode as needed.

For each parameter record:
- exact UI/API name;
- purpose and effect;
- supported values or range;
- default value;
- recommended value only when documented or tested;
- interactions with other settings;
- whether the information is Official, Observed, or Validated;
- source or test ID.

Include relevant settings such as aspect ratio, resolution, duration, frame rate, seed, steps, guidance, strength, reference weight, motion controls, audio controls, or sampler only if the model/environment actually exposes them.

Never invent parameter names, ranges, defaults, or recommendations. Use **Unknown / not documented** when necessary.

## 7. Workflow and environment

Explain the complete workflow required to use the model:
- official interface, API, or supported local workflow;
- model/checkpoint/encoder dependencies;
- required or optional nodes and components;
- input preparation;
- memory/hardware notes where documented or measured;
- recommended order of operations;
- export/output handling;
- known incompatibilities.

Clearly distinguish vendor requirements from community workflows and the owner's own setup.

## 8. Limitations and failure modes

For each known issue record:
- visible symptom;
- conditions under which it occurs;
- likely cause, if known;
- suggested mitigation;
- evidence class;
- source or test ID.

Do not claim a cause when only the symptom has been observed.

## 9. Tested patterns and examples

Store complete examples, not just isolated prompt fragments.

Each example should include:
- test ID;
- exact model/version;
- task mode;
- full prompt;
- reference list and the role/order of each reference;
- settings;
- workflow/environment;
- result summary;
- what worked and what did not;
- evidence status.

A successful single run is an observation, not automatically a validated universal pattern.

## 10. Instructions to the AI assistant using this file

When this file is provided:

1. Read the complete file before proposing a prompt or settings.
2. Identify the exact task mode and confirm the model/version being used.
3. Use only the prompt structure and parameters documented for this model.
4. Keep each reference's role and order explicit; never silently change reference numbering.
5. Separate official facts from experimental advice.
6. Do not invent undocumented controls or claim unsupported capabilities.
7. Ask only for essential missing task information; do not ask for details already present in the brief or references.
8. Produce a model-specific prompt and settings, not a generic prompt that could be used unchanged in any model.
9. When a behavior is uncertain, state the uncertainty and propose a test rather than presenting a guess as fact.

## 11. Open questions and items to verify

List unresolved points, contradictory documentation, undocumented settings, and behaviors that need experiments.

## 12. Change history

| Date | Model/version | Change | Evidence/source |
|---|---|---|---|
| YYYY-MM-DD | | Initial file | |
