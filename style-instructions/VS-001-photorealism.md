# VS-001 — PHOTOREALISM
## AI STYLE INSTRUCTION

> **Purpose:** Attach this file to an AI assistant when applying the Photorealism style. Use it together with the target model's separate model-specific instruction file.  
> **Status:** Working AI style instruction — ready for owner review and practical validation.  
> **Category:** Visual Styles (VS)  
> **Intended media:** Still image and video  
> **Scope:** Model-agnostic visual language and prompt-writing guidance for AI image and video generation  
> **Research checked:** 2026-12-24  
> **Validation status:** Core principles are research-backed; cross-model performance has not yet been validated.



## How to use this file

This file defines **the style**, not the target generator. When preparing a generation:

1. Read the user's brief and any project references.
2. Read this VS-001 style instruction and extract only the Photorealism principles relevant to the requested shot.
3. Read the exact target model/version/task-mode instruction file (for example, Qwen Image 2.1 Text-to-Image or MiniMax H3 I2VA).
4. Preserve the same photographic intent while translating it into the target model's own syntax, reference roles, controls, and prompt format.
5. Evaluate the result using the criteria in this file. Keep model-specific limitations in the model instruction file.

**For generation, provide this style instruction together with the separate instruction for the exact target model and task mode.** The illustrative images shown in the Telegram style card are for human orientation only; they are not model input references and must not be added to a generation workflow by default. Only use an image as a model reference when the user explicitly selects it for the current project.

## 1. Style definition for the AI assistant

**Photorealism** is a visual rendering approach in which an image or moving sequence looks like a plausible photograph or live-action camera capture of the requested subject and scene.

The effect is created by the coherence of the whole picture: believable space and perspective, plausible camera and focus behaviour, consistent light and exposure, material-specific surface response, appropriate detail, and coherent colour. High detail alone does not create realism.

Photorealism can be clean, polished, colourful, bright, soft, grainy, documentary-like, or carefully staged. These are possible photographic treatments, not fixed requirements of the style.

When the user selects this style, apply its photographic rendering principles to the actual subject, scene, and action they requested. Do not select or invent the story, person, identity, age, appearance, clothing, location, palette, composition, mood, or camera angle. Those come from the user's brief and references.

## 2. Scope and boundaries

This entry uses *Photorealism* in the practical AI-creation sense: photographic-looking rendering for still images and video. It does not cover the historical Photorealism movement in painting and sculpture.

Keep three layers separate:

1. **User brief and references — content:** who or what appears, what happens, where it happens, and any required design or story details.
2. **VS-001 — visual rendering:** what makes the result look like a plausible camera capture and how to communicate those properties.
3. **Target-model instruction — execution:** the exact prompt format, reference roles, controls, settings, and workflow supported by the selected model/version.

Photorealism is not a guarantee that depicted events are real or documentary evidence. It describes the visual treatment, not the truth of the content.

## 3. Defining visual principles

The principles below are the style's shared visual target. They are not a mandatory checklist for every image. Apply only the dimensions relevant to the requested subject, shot, and medium.

### 3.1 Spatial coherence and camera viewpoint

- People, objects, and environments occupy a coherent three-dimensional space.
- Scale, distance, overlap, horizon, verticals, and contact with the ground or other surfaces make sense from the chosen viewpoint.
- Camera height, position, distance, and orientation support the requested framing.
- Lens distortion, if visible, is plausible for the chosen optical character; it should not appear as arbitrary warping.

**Important optical distinction:** geometric perspective is determined primarily by camera position relative to the scene. Focal length controls angle of view and framing. The familiar impression of perspective compression usually appears when the camera moves farther away to keep the subject similarly sized in frame while using a longer focal length. Do not treat a lens number as a magic realism setting.

**Prompt implication:** describe camera position, height, distance, framing, and spatial relationships when they matter. Mention a lens or focal length only when it clarifies the intended field of view or optical character.

### 3.2 Focus and optical behaviour

- Focus is organized around a plausible focal plane or subject rather than making every surface equally sharp.
- Depth of field suits the shot size, subject distance, and desired environmental context.
- Defocused areas transition plausibly; bokeh is an optical characteristic, not an automatic decoration.
- Motion blur, when present, corresponds to the movement and capture conditions.

**Prompt implication:** identify the important focus target and decide whether the scene needs shallow, moderate, or deep focus. Do not request extreme background blur for every portrait or shot.

### 3.3 Light, exposure, and tonal structure

- The direction, size/softness, intensity, and falloff of light remain coherent across the scene.
- Highlights, midtones, shadows, cast shadows, and contact shadows belong to the same lighting environment.
- Reflections, translucency, and reflected colour make sense in relation to nearby sources and surfaces.
- Exposure preserves useful detail in important highlight and shadow areas unless clipping, silhouette, or another deliberate capture effect is part of the brief.
- White balance and colour temperature respond plausibly to the light sources.

**Prompt implication:** describe the light by its visible behaviour: where it comes from, how soft it is, what it illuminates, and what falls into shadow. Do not add a rim light, glossy highlight, coloured reflection, or dramatic contrast unless the scene supports it.

### 3.4 Material and surface response

A surface should read as the material specified by the user or visible in the reference. Its texture, reflectance, thickness, transparency, and response to light should agree with that material.

Use these as conditional examples, not mandatory content:

- **Skin:** plausible tonal variation and surface texture at the scale supported by the framing; avoid uniform smoothing and exaggerated pore patterns.
- **Hair and fur:** coherent strand or clump structure, direction, volume, and light response.
- **Fabric:** weave or knit only where it can be seen; believable thickness, drape, seams, folds, stretch, and sheen for the actual textile and fit.
- **Metal:** highlights and reflections consistent with its finish and surrounding environment.
- **Glass and liquid:** plausible transparency, refraction, reflections, edge highlights, and interaction with the background.
- **Wood, stone, paper, plastic, concrete, and other surfaces:** material-specific texture scale and reflectance rather than one generic glossy or smooth treatment.

**Prompt implication:** name the actual material and describe the few surface properties that distinguish it in the current shot. Do not say only “realistic texture”; do not invent a material that the brief does not specify.

### 3.5 Form, anatomy, and physical interaction

When people, animals, or objects with complex form are present:

- anatomy and proportions should be plausible for the depicted subject;
- joints, weight distribution, balance, and posture should support the action;
- objects should have coherent volume, construction, and scale;
- contact, support, gravity, deformation, and interaction between objects should look physically possible.

These are conditional rendering requirements. They do not prescribe a particular body, face, pose, species, or object. Identity and appearance must come from the user's brief or references. Exact identity-preservation methods belong to the target-model instruction.

### 3.6 Detail, texture, and resolution

- Detail is selective and appropriate to subject scale, framing, focus, lighting, and output resolution.
- Fine texture appears where the image has enough resolution and focus to show it.
- Detail should describe the actual surface, not become random noise, sharpening halos, artificial pores, or repetitive patterns.
- A clean digital photograph does not need visible grain, dust, scratches, chromatic aberration, lens flare, or vignetting.

**Prompt implication:** specify which surface or feature needs readable detail and why. Do not use “8K,” “ultra-detailed,” or “sharp everywhere” as substitutes for photographic logic.

### 3.7 Colour and image processing

- Colour relationships remain plausible for the scene, materials, illumination, exposure, and requested grade.
- Photorealism has no mandatory palette, saturation level, white balance, or contrast curve.
- Strong, warm, cool, pastel, or highly saturated colours can all remain photorealistic when their interaction with light and materials is coherent.
- Grading should not erase important surface detail or produce arbitrary shifts between related shots.

**Prompt implication:** use the colour direction supplied by the brief. If none is supplied, do not invent a signature palette. Avoid crushed shadows, clipped highlights, excessive saturation, global smoothing, and heavy filters unless requested.

### 3.8 Temporal consistency for video

Across a moving shot or sequence:

- identity, anatomy, clothing, objects, and environment remain coherent unless the action changes them;
- lighting direction, exposure, white balance, contrast, and material response stay stable within the same scene;
- camera movement and subject movement have plausible speed, acceleration, inertia, and spatial continuity;
- motion blur follows the movement and capture character;
- shadows, reflections, and contact relationships update coherently as things move.

A photorealistic still frame does not automatically produce photorealistic motion. Temporal stability and believable movement must be evaluated separately.

## 4. What Photorealism is — and is not

| It is | It is not |
|---|---|
| A plausible photographic or live-action rendering of the requested content | A fixed scene, subject, mood, or colour palette |
| Coherent camera viewpoint, space, focus, light, and materials | Maximum sharpness or maximum detail everywhere |
| Material-specific surface and light response | A generic glossy, smooth, or “premium” finish |
| A flexible photographic treatment | Mandatory shallow depth of field or bokeh |
| Compatible with clean commercial, documentary, editorial, or cinematic photography | Automatically cinematic, vintage, gritty, desaturated, or dramatic |
| A visual style that can be requested from different models | A model-specific look or a guarantee that every model can render it equally well |

**Distinguish nearby terms:**
- **Cinematic realism** adds choices about dramatic framing, lighting, colour grade, pacing, and mood. It can be photorealistic, but those choices are not part of Photorealism by default.
- **Hyperrealism** often pushes perceived detail or clarity beyond ordinary photographic plausibility.
- **Photorealism** aims for a believable photographic capture; it does not require exaggeration.

## 5. AI assistant instructions: how to use this style

The assistant must translate the user's requested content into photographic visual logic. Do not simply append “photorealistic, ultra-realistic, 8K” to a prompt.

### 5.1 Prompt-building procedure

1. **Preserve the brief.** Extract the requested subject, identity, action, setting, objects, composition, and references. Do not invent replacements.
2. **Choose the camera viewpoint.** For the specific shot, determine framing, camera height, camera-to-subject distance, and the spatial relationships that need to read clearly.
3. **Choose focus behaviour.** Decide what should be sharp and how much of the environment must remain legible. Do not default to shallow depth of field.
4. **Describe coherent light.** Specify the source or direction, softness, falloff, and visible effect on the subject and environment. Keep shadows and reflections consistent.
5. **Describe only relevant materials.** Use the actual material from the brief/reference and specify the surface response that makes it recognizable.
6. **Protect form and interaction.** When relevant, make anatomy, object geometry, balance, contact, and gravity coherent.
7. **Set colour and detail restraint.** Preserve the requested palette or grade; make detail appropriate to framing and resolution.
8. **For video, add temporal logic.** Preserve identity, light, materials, and scene continuity while describing physically plausible motion.
9. **Remove irrelevant instructions.** Do not mention pores in a wide street shot, bokeh in every scene, or fabric texture when no textile is visible.

This is a reasoning sequence, not a fixed prompt syntax. A simple image may need only a few of these dimensions. A complex scene may need more.

### 5.2 Model-agnostic semantic anchor

When useful, the assistant may use the following as a compact semantic starting point, then expand only the relevant dimensions:

> Render the requested content as a plausible photographic capture. Keep the camera viewpoint and spatial geometry coherent; use focus behaviour appropriate to the shot; make lighting, exposure, shadows, and reflections consistent across the scene; give each visible material its own believable surface and light response; keep detail and colour treatment appropriate to the framing and capture conditions. Do not add decorative camera artifacts or a cinematic grade unless requested.

This is **not** a universal finished prompt and must not be copied blindly. It expresses the shared style intent. The assistant must adapt it to the actual subject, shot, and target model.

### 5.3 Wording principles

- Prefer visible consequences over vague labels. Describe what the light does, how a fabric folds, where focus falls, or how the camera sees the space.
- Use only details that the shot can plausibly show. Do not request microscopic texture in a distant wide shot.
- Use concise wording when extra detail adds no useful constraint. More words do not automatically mean more realism.
- Avoid contradictory directions, such as a flat even light together with deep hard-edged shadows, or a full-body frame with extreme face-only depth of field.
- Do not add generic “imperfections” automatically. Grain, pores, wrinkles, sweat, dust, lens flare, blur, and distortion are conditional.
- Do not over-describe unchanged parts of a referenced subject. The target model's own instruction file determines how to handle identity and references.

## 6. Adapting the style to different content

| Content | Relevant Photorealism concerns |
|---|---|
| Portrait or person | Identity from the reference; camera distance and facial perspective; plausible skin/hair rendering; focus and light suited to the framing |
| Fashion | Garment construction, fit, textile response, folds, tension, and how the actual light falls across the fabric |
| Product or still life | Product geometry and markings; material finish; reflections; contact points; cast shadows and scale |
| Architecture or interior | Camera position and verticals; believable scale; construction details; surface materials; window and practical-light behaviour |
| Street or environment | Spatial depth, environmental context, atmospheric perspective, mixed light sources, and coherent surfaces |
| Food, liquid, or organic subject | Plausible structure, moisture, translucency, specular response, and interaction with the surrounding light |
| Video/live action | Temporal consistency, camera movement, physical interaction, motion blur, and continuity of light and material response |

## 7. Cross-model portability — mandatory rule

**VS-001 defines one visual target for every supported image and video model.** It must never become “the Qwen look,” “the MiniMax look,” or a prompt recipe tied to one generator.

The assistant must:

1. Read this card and extract the Photorealism principles relevant to the user's shot.
2. Read the separate instruction file for the exact target model, version, and task mode.
3. Translate the same visual intention into that model's own prompt structure, reference syntax, controls, and constraints.
4. Keep the intended photographic result consistent when moving between image-generation and video-generation stages.
5. Evaluate the result against the same visual principles, regardless of which model produced it.
6. Record model-specific successes, limitations, and workarounds in the model's instruction file — not as a redefinition of Photorealism.

**What stays invariant:** photographic plausibility of space, camera viewpoint, focus, lighting, exposure, materials, form, detail, colour, and (for video) temporal continuity.

**What may change:** wording, prompt length, section order, reference notation, input arrangement, model controls, and which details the model can reliably follow.

Cross-model portability means preserving the same style intent, not expecting identical outputs or identical prompts. If a model cannot reproduce a particular property, record that limitation honestly. Do not weaken or redefine the style to fit one model's current capability.

## 8. Common failure modes and diagnostic direction

| Symptom | Likely visual problem | Prompt/review direction |
|---|---|---|
| Image looks “AI-generated” despite high detail | Details do not agree with the camera, light, material, or scene | Review the whole photographic logic; do not simply add more detail words |
| Plastic or airbrushed skin | Surface variation and tonal transitions are lost | Reduce smoothing/beautification; describe only texture visible at the chosen framing |
| Fabric looks rubbery, painted-on, or uniformly smooth | Material, construction, tension, and light response are underspecified or inconsistent | Identify the real textile and the visible behaviour of its folds and surface |
| Subject looks pasted onto the background | Light, perspective, scale, contact shadow, or reflected environment do not agree | Check the relationship between subject and environment |
| Flat or glowing white surfaces | Highlight detail and tonal separation are lost | Preserve highlight detail and describe believable light falloff |
| Everything is equally sharp | Focus and depth are not organized around the shot | Identify the focus target and the required environmental clarity |
| Background blur looks artificial | Blur is too strong or inconsistent with the scene | Reduce or remove it unless subject separation requires it |
| Colours look synthetic | Saturation, white balance, or grading dominates material appearance | Return to the brief's palette and plausible light/material relationships |
| Anatomy or object interaction looks impossible | Form, balance, contact, scale, or gravity is inconsistent | Clarify the action and physical relationships; use model-specific controls if available |
| Video changes appearance between frames | Identity, lighting, materials, or motion is not temporally stable | Separate the issue from still-image quality and inspect the video model's temporal controls |

These are diagnostic hypotheses, not guaranteed model failure mechanisms. Record an observed failure against the exact model/version, mode, reference inputs, and settings before treating it as model-specific evidence.

## 9. Evaluation checklist

Use the same checklist for outputs from every model. Mark each item **pass / partial / fail / not applicable**, and record the visible evidence rather than relying on a general impression.

- [ ] Does the image read as a plausible camera capture?
- [ ] Are camera viewpoint, perspective, scale, and spatial relationships coherent?
- [ ] Is focus appropriate to the shot and its intended context?
- [ ] Do light direction, softness, exposure, shadows, and reflections agree?
- [ ] Do visible materials look like the materials requested?
- [ ] Are anatomy, form, balance, contact, and object interactions plausible where relevant?
- [ ] Is detail appropriate to framing and resolution rather than uniformly exaggerated?
- [ ] Does colour follow the brief without looking arbitrarily processed?
- [ ] For video: do identity, environment, light, materials, and physical motion remain coherent over time?
- [ ] Did the model preserve the user's requested content instead of inventing style-related details?

**Validation rule:** one successful example is an observation, not proof that the style is reproducible. Cross-model confidence requires multiple tasks and shot types, including both image and video where those modes are in scope.

## 10. Research sources and evidence map

Sources checked on 2026-12-24. These sources support photographic and optical principles; they do not prove that any specific AI model can reproduce them.

| ID | Source | Evidence type | Supports |
|---|---|---|---|
| S1 | Hasselblad, “Focal Length Explained: How It Affects Your Photos” — https://store-na.hasselblad.com/blogs/camera-basics/focal-length-explained | Research-backed technical reference from a camera manufacturer | Focal length, field of view, camera position, perspective, portrait working distance, depth-of-field considerations |
| S2 | Cambridge in Colour, “Understanding Depth of Field in Photography” — https://www.cambridgeincolour.com/tutorials/depth-of-field.htm | Specialist photographic reference | Focus distance, aperture, depth of field, and why background blur is not a universal setting |
| S3 | Canon RF Lens World, “Depth of Field” — https://files.canon-europe.com/files/webcontent/rf-lens-world/knowledge/depth-of-field/index.html | Camera manufacturer technical reference | Optical focus and depth-of-field behaviour |
| S4 | Nikon USA, “How to Use Aperture and ND Filters to Control the Depth-of-Field in Movies” — https://www.nikonusa.com/learn-and-explore/c/tips-and-techniques/how-to-use-aperture-and-nd-filters-to-control-the-depth-of-field-in-movies | Camera/cinematography technical reference | Depth of field as a deliberate choice in moving images |
| S5 | Adobe Express, “Editing tips for photos: How to enhance images without overediting” — https://www.adobe.com/express/learn/blog/photo-editing-tips | Specialist editing guidance | Restraint in exposure, contrast, highlights, shadows, white balance, saturation, and preservation of skin/fabric texture |
| S6 | National Galleries of Scotland, “Photorealism” — https://www.nationalgalleries.org/art-and-artists/glossary-terms/photorealism | Institutional art-history reference | Distinguishing the historical art movement from this library entry's AI photographic-rendering scope |

### Evidence boundaries

- **Research-backed:** the underlying photographic, optical, and editing principles listed above.
- **Library synthesis:** the translation of those principles into a model-agnostic prompt-writing method.
- **Observed:** only findings recorded from actual generation tests with their model/version, mode, workflow, and settings.
- **Validated:** a pattern confirmed by repeated, documented tests within a stated scope.
- **Not established yet:** that every model can reproduce every Photorealism property equally well, or that one prompt wording works unchanged across models.

## 11. Open questions and validation plan

1. Test the same style intention in more than one image model using different subject categories and shot sizes.
2. Test image-to-video transfer: whether the photographic treatment survives motion, camera movement, and longer sequences.
3. Separate style-level findings from model-level behaviour and from project-specific art direction.
4. Review whether the card needs a compact human-facing presentation in Telegram in addition to this full AI-facing library entry.
5. Refine the card only when tests reveal a reusable style principle, not merely a workaround for one model.

**Current readiness:** the definition, scope, prompt method, cross-model rules, and research references are assembled. The card is ready for owner review and practical use as a first working version; cross-model reproducibility remains to be demonstrated.

## 12. Change history

| Date | Change | Evidence |
|---|---|---|
| 2026-12-24 | Reworked the initial research handoff into a structured, model-agnostic Photorealism style card. Added the cross-model portability rule, a common evaluation checklist, conditional subject guidance, video continuity, and a concise semantic anchor. Corrected the perspective explanation to distinguish camera position from focal length. | S1–S6; research-backed photographic principles; cross-model validation pending |
