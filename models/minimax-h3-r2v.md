# MiniMax H3 — Reference-to-Video (R2V) — AI WORKING INSTRUCTIONS

> **Purpose:** Supply this file to an AI assistant before preparing prompts for MiniMax H3 full-reference / Reference-to-Video generation in ComfyUI. Read the complete file before assigning references, writing a prompt, or suggesting settings.
>
> **Document status:** Reviewed research draft based on MiniMax's official H3 repository and prompt-writing guides plus current Comfy-Org ComfyUI documentation. The owner's exact local workflow, checkpoint selections, and first project run still need confirmation. No owner-run R2V result is yet recorded in this file.
>
> **Important scope:** This file covers the open-weights MiniMax H3 **R2V / Ref2VA** mode. Do not silently substitute H3 I2V/FL2VA, T2V, hosted API variants, H3 Highspeed, or another MiniMax model.

## 0. File metadata

- **Model:** MiniMax H3, open-weights base model.
- **Exact task variant:** H3-Base-Ref2VA / reference-to-audio-video (R2V).
- **Developer:** MiniMax.
- **ComfyUI implementation:** Comfy-Org MiniMax H3 R2V workflow and native nodes.
- **Research checked:** 2026-12-24.
- **Owner environment:** Apple Silicon MacBook Pro M5 Max, 48 GB unified memory is the broader ComfyUI environment reported by the owner; the exact currently active H3 workflow, model files, quantization, runtime, and device placement must be confirmed before giving hardware-specific advice.
- **Documentation status:** Official R2V prompt format, reference mapping, and published ComfyUI settings reviewed. Owner-specific R2V behavior remains untested.
- **Separate modes:** MiniMax H3 T2VA / I2VA / FL2VA use the FL2VA checkpoint family and different prompt rules. They require separate mode-specific guidance.
- **Do not assume:** A reference image is an exact first frame. In R2V, an image normally guides identity, location, clothing, style, composition, or another visual attribute; it is a concrete frame anchor only when the prompt explicitly assigns it that role.

## 1. What this mode is for

MiniMax H3 R2V generates a video with synchronized audio from a text description and multimodal reference inputs. It is intended for reference-driven generation in which images, videos, or audio can guide such things as character identity, scene/environment, appearance, motion, camera, or voice.

Use R2V when the task benefits from one or more reference assets and the desired result is a newly generated video guided by those assets.

The official H3 model supports:
- up to 9 reference images;
- up to 3 reference videos, each 2–15 seconds, with a combined reference-video duration up to 15 seconds;
- up to 3 standalone/reference audio clips, each 2–15 seconds, with a combined reference-audio duration up to 15 seconds;
- no more than 12 reference files across all input types.

The generated result includes video and stereo audio. Official model specifications list 4–15 seconds, 24 FPS, and 32 kHz stereo output. Supported aspect ratios include 9:16.

**Do not confuse R2V with first-frame-to-video.** If the user supplies a specific image that must be the exact opening frame, choose the corresponding first-frame I2V/FL2VA workflow or explicitly designate the image as a concrete keyframe where the selected workflow supports it. A character sheet or location reference alone is not an exact opening frame.

## 2. Official sources

All sources below were checked on 2026-12-24.

| Source | Publisher | Direct URL | What it supports |
|---|---|---|---|
| MiniMax H3 model repository / README | MiniMax | https://github.com/MiniMax-AI/MiniMax-H3 | Model variants, input limits, output duration, aspect ratios, FPS, audio, architecture, open-weight workflow |
| Full-Reference Mode Rewrite Output Format Guide | MiniMax, in the H3 repository | https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/docs/VIDEO_PROMPT_WRITING_GUIDE_ref_en.md | R2V six-section structure, Subject/Picture labels, retention analysis, shot description |
| Base Video Prompt Writing Guide | MiniMax, in the H3 repository | https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/docs/VIDEO_PROMPT_WRITING_GUIDE_base_en.md | Shared shot, camera, sound, dialogue, and timing conventions |
| MiniMax H3 in ComfyUI — native workflows | Comfy-Org | https://docs.comfy.org/tutorials/video/minimax/minimax-h3-native | ComfyUI R2V workflow, reference input ordering, limits, model files, ref_image_size, Turbo notes |
| MiniMax H3 Prompt Guide in ComfyUI | Comfy-Org | https://docs.comfy.org/tutorials/video/minimax/minimax-h3-prompt-guide | Workflow-specific prompt rules, field lengths, audio fields, shot timing, resolution, R2V reminders |
| MiniMax H3 overview in ComfyUI | Comfy-Org | https://docs.comfy.org/tutorials/partner-nodes/minimax/minimax-h3 | Workflow overview and available H3 modes |

### Source interpretation

- **MiniMax** sources define model-level input/output capabilities and the official R2V rewrite structure.
- **Comfy-Org** sources define the published ComfyUI workflow, node conventions, exposed controls, and template-specific behavior.
- ComfyUI recommendations are not automatically universal settings for every H3 interface.
- Do not infer the owner's local graph or model files from a generic template. Confirm the active workflow when giving node or performance instructions.

## 3. Task modes and capabilities

### 3.1 Reference-to-Video / Ref2VA (this file)

**Status: Official.**

The model receives a text prompt plus ordered image, video, and/or audio references and generates a new synchronized video/audio result.

The ComfyUI R2V template uses the Ref2VA checkpoint family. The R2V node interprets image references as `<Picture 1>`, `<Picture 2>`, etc.; video references as `<Video 1>`, etc.; and audio references as `<Audio 1>`, etc.

R2V is appropriate when references define the subject, environment, wardrobe, style, camera behavior, motion, or voice, while the target action and shot are described in text.

### 3.2 First-frame / image-to-video (not the same mode)

**Status: Official, separate workflow.**

MiniMax H3 FL2VA supports text-to-video with no image, first-frame-to-video with one image, last-frame-to-video with one image, or first-and-last-frame-to-video with two images. This is not R2V. The relevant FL2VA workflow has its own image-alignment and prompt rules.

Do not put a character identity reference into an R2V prompt and then claim it is the exact first frame. Only call an image the first frame if it is intentionally supplied and assigned as that frame.

### 3.3 Output and limits

**Status: Official model specifications.**

- Output duration: 4–15 seconds.
- Frame rate: 24 FPS.
- Aspect ratios include 9:16, 3:4, 1:1, 4:3, 16:9, and 21:9.
- Default shorter output side: 768 pixels; official H3 2K regeneration is a separate workflow/module.
- Output audio: 32 kHz stereo.
- R2V inputs: up to 9 images, 3 video clips, and 3 audio clips, with video/audio durations and total mixed-file limits defined in Section 1.

A planned story beat shorter than four seconds should be produced as a supported clip and trimmed during editing if the chosen ComfyUI length setting cannot represent the exact beat duration.

## 4. Input and reference handling

### 4.1 Reference order in ComfyUI

The current Comfy-Org R2V documentation maps the first image input (`ref_image_0`) to `<Picture 1>`, the second to `<Picture 2>`, and so on. Images are numbered in their order of connection. Videos and audio are numbered in their own categories; the documented node order is images, then videos, then audio.

Never reorder, add, remove, or replace a reference without updating every corresponding tag and role definition in the prompt.

The ComfyUI R2V workflow supports up to 9 image references. Stay within that limit unless the active workflow and current documentation establish otherwise.

### 4.2 Content references versus concrete frame anchors

The official MiniMax guide distinguishes:

- **`<Subject N>`:** reusable visible content abstracted from a reference asset, such as a person, animal, object, environment, clothing, style, or pose.
- **`<Picture N>`:** a specific image used as a concrete first frame, keyframe, last frame, edited keyframe, or shot-planning anchor.
- **`<Video N>`:** a source video used for editing, continuation, or temporal/camera structure.
- **`<Audio N>`:** an audio signal that is copied or referenced.

If a picture only defines a character, location, costume, or style, cite it inside the corresponding `<Subject N>` definition. Do not add a separate standalone `<Picture N>` definition unless the image itself is also a concrete frame or shot-planning anchor.

Example:
```text
<Subject 1> is the boy shown in <Picture 1>. Use <Picture 1> only for his identity, age, hair, and approved clothing; do not copy its studio background or neutral standing pose.
<Subject 2> is the snowy residential courtyard shown in <Picture 2>. Use it as the environment reference for the target shot.
```

### 4.3 Assign each image one clear job

For each supplied image, state:
- what it contributes (identity, clothing, environment, prop, composition, style, pose, or concrete frame);
- which features should be retained;
- which features must not be copied (for example, a studio background or neutral pose from a character sheet);
- where it appears in the target clip.

A reference image may supply several aspects, but name the intended priority. Do not assume the model has native identity/pose/environment slots beyond the ordered reference inputs and textual instructions.

### 4.4 References intended for later scenes

An image can describe a character or location that is part of the wider film but does not appear in the current clip. If such images are included in an R2V request, explicitly say they are continuity references for later shots and must not appear in the current shot. Mark their current-shot relationship as `weak_reference` only when they genuinely provide broad continuity context. This is a prompt strategy to test, not a documented guarantee that unused references will have zero influence.

For clean controlled tests, prefer only references that materially serve the current shot. If the owner elects to include a full project reference set, record that choice as an experiment and evaluate reference interference.

### 4.5 Reference images are not automatically first frames

A character reference on a plain background is not a first frame. A photograph of the target environment is not automatically a first frame either. Use a standalone `<Picture N>` anchor only when the target clip should start from that exact composition or when it is a defined storyboard/composition anchor.

### 4.6 Reference image scaling

Comfy-Org documents `ref_image_size`:
- `match` is the default and fits reference images to the generation canvas.
- `max` retains a 2048-pixel short edge and is much slower; it does not upscale smaller input images.

For a first controlled test, keep the documented default `match` unless the active workflow exposes a specific reason to change it. This is a practical starting point, not a universal quality recommendation.

## 5. Prompt construction — most important section

### 5.1 Official R2V output structure

The official full-reference rewrite format has six sections, in this exact order:

1. `subject_definitions`
2. `summary`
3. `retention_analysis`
4. `detailed_description`
5. `overall_soundscape`
6. `non_diegetic_music`

Write all six sections in English. Preserve the user's original language for spoken dialogue and lyrics inside `<d>` tags, and preserve visible in-scene text verbatim in its original script.

Do not replace this R2V structure with the T2VA/I2VA field `integrated_multimodal_description`.

### 5.2 subject_definitions

Define each referenced content unit on its own line. Each definition must state what the label represents and which reference asset supplies it. Keep label meanings stable through all following sections.

Example:
```text
subject_definitions:
<Subject 1> is the five-year-old boy shown in <Picture 1>; this image defines his identity, face, age, dark chestnut hair, and approved winter outfit, not his pose or studio background.
<Subject 2> is the father shown in <Picture 2>; this image defines his adult identity and appearance for later family scenes.
<Subject 3> is the snowy residential courtyard shown in <Picture 3>; this image defines the outdoor location and its spatial character.
```

Do not create a `<Subject N>` simply to label a source file. Create it for visible content that the target video will use or whose continuity must be tracked.

### 5.3 summary

Use one short English paragraph beginning with the task-type prefix `[reference generation]` when generating a new video from references. Summarize:
- what clip is being generated;
- its aspect ratio and shot structure;
- the main reference relationships;
- which supplied references are relevant to this clip.

Do not introduce a reference label here that has not already been defined in `subject_definitions`.

### 5.4 retention_analysis

Use one line for each referenced subject/picture/video and describe how the defined content is used. The official visible-content relationship markers are:
- `fully_preserved` — the defined role is fully preserved;
- `partially_preserved` — the content remains but some defined attributes are changed or only partly retained;
- `attribute_transfer` — a characteristic is transferred to a different identifiable target subject;
- `weak_reference` — only broad similarity in style, category, composition, or atmosphere is retained.

Use the marker only within the role already defined for that reference. Do not treat newly added action or story elements as a loss of reference fidelity. Do not put dialogue or lyrics in this section.

For a character reference, preserve only the attributes the user approved. If the source image contains a detail the user has corrected (for example, mittens in an image when the final design requires separate-finger gloves), state that correction explicitly and use `partially_preserved` for the clothing reference.

### 5.5 detailed_description

This is the main shot-by-shot visual and audio description. For generation tasks, the official guide normally expects approximately 350–500 English words, with the amount of information distributed according to shot complexity. A short single-shot prompt should still make the visible composition, character appearance, environment, action, camera, light, and sound explicit, but do not add irrelevant detail just to hit a word count.

Full-reference mode establishes the overall visual treatment in one or two English sentences before `[Shot 1]`. Use `[Shot 1]` for the opening shot without a timestamp. Later shots use increasing cut times in the form `[Shot 2] At 00:03.500, ...`.

For each shot specify:
- framing and current composition;
- which referenced subjects appear and their position;
- physical action in chronological order;
- expression, gaze, posture, and direction of movement when relevant;
- environment and light;
- camera position and movement, including amplitude/speed only when needed;
- relevant sound and dialogue.

A shot should contain a legible action sequence that can plausibly happen within the available duration. Do not pack unrelated actions, scene changes, or several cuts into a very short clip.

### 5.6 Camera and shot structure

Use natural English phrases to describe camera moves inside the shot. Comfy-Org's prompt guide lists camera terms such as Static Shot, Tracking Shot, Pan Left/Right, Push In, Pull Out, Tilt Up/Down, and others. For movement that needs explicit scale and pace, describe the type first, then amplitude and speed (for example, "the camera tracks right with small amplitude at slow speed"). Use camera movement only when it serves the shot.

A cut introduces new information about subject, space, state, viewpoint, or time. When the shot needs only a slight change in distance or angle, a camera move within the shot may be more appropriate than a cut.

### 5.7 Language, dialogue, and audio

- Write the R2V section structure and visual description in English.
- Keep dialogue/lyrics in the user's language inside `<d>[Language] ...</d>`.
- Give speakers stable IDs `(S1)`, `(S2)`, etc., in their order of first audible appearance across the target video.
- State delivery and timing in the shot description. Do not rely on voice references to determine the exact words; specify the spoken line in the prompt.
- Reference audio is optional. Audio references carry characteristics such as voice timbre, sound texture, or rhythm; they do not automatically provide dialogue wording.
- `overall_soundscape` describes ambience and physical/non-verbal sounds, usually 1–4 sentences. Use `N/A` only if the clip is truly silent.
- `non_diegetic_music` describes score/background music heard by the audience, usually 1–3 sentences. Use `N/A` if there is no non-diegetic score.
- Dialogue and diegetic music belong in the shot description, not in `retention_analysis`.

### 5.8 Negative prompts and exclusions

The published ComfyUI H3 guidance states that the BasicGuider runs at CFG 1 without a negative branch. Do not assume a conventional negative prompt will control R2V output. State the intended visible result positively and use the R2V retention fields to clarify what should remain consistent.

### 5.9 Prompt assembly checklist

Before returning an R2V prompt, verify:
- [ ] Correct checkpoint/mode: H3-Base-Ref2VA, not FL2VA.
- [ ] All connected image references are counted in their actual ComfyUI order.
- [ ] Every used reference has an explicit, stable role.
- [ ] Character references do not accidentally transfer studio backgrounds or neutral poses.
- [ ] Environment references do not accidentally replace a character's identity or clothing.
- [ ] Unused future-scene references are either omitted or explicitly declared continuity-only and not visible in the current clip.
- [ ] A source image is called a first frame only when it is actually intended to anchor the opening frame.
- [ ] `subject_definitions`, `summary`, `retention_analysis`, `detailed_description`, `overall_soundscape`, and `non_diegetic_music` appear in the correct order.
- [ ] Detailed description is in English; dialogue is verbatim in its original language inside `<d>` tags.
- [ ] Camera, movement, timing, action, light, and sound are plausible for the clip duration.
- [ ] The output aspect ratio and length match the production brief and active workflow.

## 6. Settings and parameters

The table below distinguishes MiniMax model specifications from the current published Comfy-Org R2V template guidance. Confirm the actual node values in the owner's active workflow before recommending a change.

| Parameter / control | Documented behavior | Evidence / notes |
|---|---|---|
| Output duration | 4–15 seconds | Official MiniMax H3 model specification |
| Output frame rate | 24 FPS | Official MiniMax H3 model specification |
| Aspect ratio | Includes 9:16 | Official MiniMax H3 model specification |
| Output resolution | Default shorter side 768 px; 2K via separate H3-Regenerate-2K path | Official MiniMax model README |
| ComfyUI length | Frame count at 24 FPS; default 124 frames (about 5 seconds); values snap to 17k+5 | Comfy-Org H3 prompt guide; do not assume arbitrary exact second values |
| R2V reference-image limit | Up to 9 images | Official model and Comfy-Org workflow documentation |
| Reference videos | Up to 3 clips, each 2–15 seconds; total up to 15 seconds | Official model specification |
| Reference audio | Up to 3 clips, each 2–15 seconds; total up to 15 seconds | Official model specification |
| Total mixed reference files | Up to 12 | Official model specification |
| `ref_image_size` | `match` default; `max` keeps a 2048-pixel short edge, is much slower, and does not upscale small files | Comfy-Org R2V documentation |
| Sampling steps | Comfy-Org advises 20–25 when references must hold | Comfy-Org practical guidance; check active workflow |
| Turbo R2V | Optional 4-step Lightning LoRA; faster but weaker reference/audio adherence | Comfy-Org practical guidance; not the first choice for identity-critical tests |
| Style LoRA strength | Comfy-Org notes style LoRAs compete with references and suggests low strength (around 0.5) when adherence matters | Comfy-Org practical guidance; only when a style LoRA is actually used |
| Negative conditioning | Published BasicGuider path uses CFG 1 without a negative branch | Comfy-Org documentation; do not assume negative prompt works |

Do not invent seed behavior, reference weights, motion sliders, face-lock strength, CFG adjustments, or other controls unless they exist in the active workflow and are documented.

## 7. Workflow and environment

### 7.1 Published ComfyUI R2V model components

The current Comfy-Org R2V documentation lists this example model layout:

- Diffusion model: `minimax_h3_ref2va_pruned_int8_convrot.safetensors`
- Text encoder: `qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors`
- Video VAE: `minimax_h3_video_vae_int8_convrot.safetensors`
- Audio VAE: `minimax_h3_audio_vae_fp32.safetensors`
- Optional R2V Turbo LoRA: `minimax_h3_ref2v_turbo_4step_v0.1_comfyui_bf16.safetensors`

These are the files shown by the published Comfy-Org template/documentation at the research date. They are not confirmation that the owner has these exact files installed.

### 7.2 Workflow requirements

- Use the **MiniMax H3 R2V** template or a workflow that actually routes references through the R2V sampler path.
- A Reference-to-Video node placed on a T2V/I2V canvas but not connected to the active sampler may be ignored without an error. Verify the graph rather than assuming references are active.
- Use the Ref2VA diffusion checkpoint for R2V; do not substitute the FL2VA checkpoint used by T2V/I2V/first-last-frame workflows.
- Keep image references in the intended order and verify each slot visually before generation.
- Choose the output ratio before tuning prompt details. For this project, use 9:16.
- Keep the first test configuration conservative and avoid adding optional Turbo/style LoRA changes at the same time as testing reference roles.

### 7.3 Hardware and memory

H3 includes a large multimodal model and can be memory-intensive. The exact peak memory and speed depend on checkpoint precision, workflow, attention backend, resolution, duration, number/size of references, device placement, and optional acceleration components.

No reliable owner-specific H3 R2V memory or runtime benchmark is recorded yet. Do not promise that eight references will fit or run efficiently on the owner's Mac without checking the active workflow and observing a real run. Record peak memory pressure and swap during the first test if local execution is used.

## 8. Limitations and failure modes

| Symptom | Possible interpretation | Response / evidence |
|---|---|---|
| A character looks different from the reference | Reference role may be unclear, a reference may be too small after scaling, or several images may compete | Make identity's role explicit; use only relevant references for a controlled test; inspect `ref_image_size`. Hypothesis until tested locally. |
| A character adopts the pose/background of a studio reference | The prompt did not clearly limit that image to identity/wardrobe | State which features to take and which to ignore. Prompt strategy; not a guaranteed identity-lock control. |
| Unused locations or people appear in a shot | Future-scene images may have influenced the current reference context | Omit irrelevant refs in a controlled comparison, or mark them continuity-only and not visible. Hypothesis to test. |
| Camera or composition drifts from a location reference | The image was treated as loose environment guidance rather than a concrete frame anchor | If exact composition is required, designate a valid composition/keyframe anchor where the mode supports it; otherwise describe the target framing clearly. |
| Motion or details soften under Turbo | Short Turbo schedule may weaken reference/audio adherence and fast-motion detail | Compare the base schedule with the Turbo path only after a stable baseline. Comfy-Org guidance. |
| Prompt contains unwanted content despite a negative prompt | The documented ComfyUI BasicGuider path has no negative branch at CFG 1 | Express desired content positively; use R2V retention fields. Official Comfy-Org guidance. |
| Scene or audio differs between repeated generations | Randomness/seed behavior and run-to-run variance have not yet been measured in the owner's setup | Record seed and active parameters when exposed; do not infer repeatability from one output. Unknown locally. |

A failure's cause must not be stated as fact until a controlled test establishes it.

## 9. Tested patterns and examples

### 9.1 Owner project test — first courtyard shot

**Test ID:** H3-R2V-OBS-001  
**Status:** Prompt prepared for first run; no generated result yet.  
**Task:** opening shot of a short 9:16 photorealistic comedy film.  
**Planned clip:** one continuous establishing shot of the snowy residential courtyard; the five-year-old boy runs into/through the scene. The storyboard beat is about 3 seconds, but H3 output duration starts at 4 seconds; trim in editing if needed.  
**Planned reference order (one approved image per role):**

1. Boy character reference — identity, age, face, hair, and approved clothing. Do not copy the plain grey studio background or neutral standing pose. Correct the handwear to separate-finger blue knitted gloves if the image shows mittens.
2. Father character reference — future-scene identity continuity only; father must not appear in this opening shot.
3. Snowy courtyard reference — the active environment for this shot: old grey Khrushchev buildings, snow-covered paths, playground, warm winter sunlight.
4. Grocery store reference — future location continuity only; the shop is not a subject of this opening shot.
5. Apartment entrance reference — future location continuity only; not visible in this shot.
6. Stairwell reference — future location continuity only; not visible in this shot.
7. Apartment hallway reference — future location continuity only; not visible in this shot.
8. Kitchen reference — future location continuity only; not visible in this shot.

**Planned settings:** 9:16 vertical; 24 FPS; shortest supported clip duration that the active ComfyUI workflow accepts (verify its frame-count snapping); `ref_image_size=match` unless the workflow differs. Do not enable Turbo for the first identity/reference adherence test unless the owner explicitly chooses it.

**Prepared prompt candidate (not yet generated):** The following R2V prompt is the current first-run candidate. After generation, retain the exact submitted text and record the actual workflow settings and output assessment.

```text
subject_definitions:
<Subject 1> is the five-year-old boy shown in <Picture 1>. Use this image for his identity, childlike facial appearance, dark chestnut-brown hair, orange winter puffer jacket, blue-yellow-red knitted earflap hat with pom-pom, dark trousers, and winter boots. Do not copy the plain grey studio background or his neutral standing pose. The approved handwear for the film is blue knitted gloves with separate fingers, not mittens.
<Subject 2> is the father shown in <Picture 2>. This image defines his adult identity and appearance for later family scenes; he is not visible in this opening courtyard shot.
<Subject 3> is the snow-covered residential courtyard shown in <Picture 3>. This is the active environment reference for the opening shot: old grey Khrushchev apartment blocks, playground, snow, courtyard paths, parked cars, and warm winter sunlight.
<Subject 4> is the small neighbourhood grocery store shown in <Picture 4>. It is a later location in the same film and is not visible in this opening shot.
<Subject 5> is the apartment building entrance shown in <Picture 5>. It is a later location in the same film and is not visible in this opening shot.
<Subject 6> is the worn interior stairwell shown in <Picture 6>. It is a later location in the same film and is not visible in this opening shot.
<Subject 7> is the apartment hallway shown in <Picture 7>. It is a later location in the same film and is not visible in this opening shot.
<Subject 8> is the family kitchen shown in <Picture 8>. It is a later location in the same film and is not visible in this opening shot.

summary:
[reference generation] Generate the opening shot of a photorealistic vertical 9:16 short film. Use <Subject 1> for the boy's identity and approved winter clothing, and <Subject 3> for the courtyard environment. The other supplied references define continuity for later scenes only; they must not introduce their people, rooms, or locations into this opening courtyard shot. One continuous shot, with no cuts.

retention_analysis:
<Subject 1> ([Shot 1]): partially_preserved - preserve the boy's identity, apparent age, face, dark hair, hat, jacket, trousers, and boots; adapt his pose to a natural run and use the approved blue separate-finger knitted gloves rather than mittens.
<Subject 2> (not visible in [Shot 1]): weak_reference - father identity is reserved for later kitchen scenes; do not show him now.
<Subject 3> ([Shot 1]): fully_preserved - use this courtyard as the setting and retain its old grey residential architecture, snow-covered ground, playground character, varied parked cars, and warm winter atmosphere.
<Subject 4> (not visible in [Shot 1]): weak_reference - grocery store is reserved for a later shot; do not show its storefront or sign now.
<Subject 5> (not visible in [Shot 1]): weak_reference - apartment entrance is reserved for a later shot; do not show it now.
<Subject 6> (not visible in [Shot 1]): weak_reference - interior stairwell is reserved for a later shot; do not show it now.
<Subject 7> (not visible in [Shot 1]): weak_reference - apartment hallway is reserved for a later shot; do not show it now.
<Subject 8> (not visible in [Shot 1]): weak_reference - kitchen is reserved for a later shot; do not show it now.

detailed_description:
The target is a grounded photorealistic live-action scene with natural child proportions, believable winter materials, and a warm, sunlit colour treatment. The image should feel like an ordinary childhood memory in a real provincial Russian courtyard, not a glossy commercial or a stylized postcard.

[Shot 1] A single continuous wide establishing shot in vertical 9:16. The camera is at ordinary human eye level from within the snowy courtyard, looking naturally across the space. The composition shows a broad area of snow-covered foreground, the old grey five-story Khrushchev apartment buildings, and the familiar playground in the middle distance. Preserve the spatial character and photographic atmosphere of <Subject 3>: weathered grey concrete-panel facades, modest balconies, old playground equipment with red, blue and yellow details, a few clearly different older parked cars, snow-covered benches and bare trees. Warm low winter sunlight falls across the facades and reflects softly from the white snow. The snow remains naturally white, not blue or grey; warm light comes from the sun and a few amber apartment windows rather than from an orange filter.

<Subject 1> is the only person in the courtyard. He is a small five-year-old boy, recognizably matching his character reference, wearing the same burnt-orange puffer jacket, dark winter trousers, dark boots, and the striped blue-yellow-red knitted earflap hat with its pom-pom. His blue knitted gloves have separate fingers. He is already moving with cheerful energy, running naturally along a compacted snowy footpath from the left side of the frame toward the right, continuing deeper across the courtyard. His short steps, lightly swinging arms, and small body movements look physically believable for a five-year-old child. His expression is lively and genuinely happy, not exaggerated or theatrical. Keep his full body visible as he runs and preserve his small scale within the large courtyard; he should not fill the frame or become a close-up portrait.

The camera remains in a stable static wide shot. Do not follow the boy with a pan or zoom. Let his movement create the action while the courtyard remains spatially clear and consistent. No cut, no time jump, and no change of location. The boy continues in the same left-to-right screen direction throughout the shot. The grocery store, entrance, stairwell, hallway, kitchen, and father references are not shown in this shot.

overall_soundscape:
Quiet outdoor winter courtyard ambience: soft distant traffic, a light cold-weather breeze, the boy's winter boots crunching and scuffing the packed snow, and a faint rustle of his jacket and gloves. No intelligible speech or other voices.

non_diegetic_music:
N/A. No background music in this opening shot.
```

**Evaluation required:** boy identity/age, handwear, outfit continuity, courtyard match, unwanted appearance of later locations/characters, action legibility, natural running biomechanics, camera stability, ambient sound, elapsed time, memory pressure/swap if local.

### 9.2 Evidence rule

Official prompt examples and Comfy-Org template suggestions are not owner tests. A successful single generation is **Observed**, not automatically **Validated**. Promote a pattern to Validated only after multiple controlled runs within a stated scope.

## 10. Instructions to the AI assistant using this file

When this file is supplied:

1. Read the full document before writing any MiniMax H3 R2V prompt.
2. Confirm that the active task is H3-Base-Ref2VA / R2V, not FL2VA/I2V/T2V.
3. Obtain the actual ordered list of connected references. Preserve numbering exactly.
4. Follow the six-section R2V structure in the documented order.
5. Separate reusable subjects (`<Subject N>`) from concrete frame anchors (`<Picture N>`).
6. Do not call a character or location reference an exact first frame unless it is explicitly used as that frame.
7. Assign each reference one clear role and specify which traits should transfer and which should not.
8. If future-scene references are included, state clearly that they are not visible in the current shot; otherwise recommend a cleaner test with only references relevant to the shot.
9. Keep the visual/action description model-specific, in English, and sufficiently explicit about composition, movement, camera, light, and sound.
10. Preserve exact Russian dialogue inside `<d>[Russian] ...</d>` if dialogue is required.
11. Do not rely on a negative prompt in the documented CFG 1 BasicGuider path.
12. Do not change Turbo, resolution, steps, reference scaling, and prompt structure simultaneously in a controlled test.
13. Distinguish official facts, Comfy-Org workflow guidance, owner observations, hypotheses, and unknowns.
14. Never report a prompt candidate as generated or successful until the owner runs it and provides the result.
15. After each owner test, update Section 9 with the exact prompt, actual reference order, settings, output assessment, and evidence status.

The goal is to preserve the same intended story and visual language while expressing each shot in the exact R2V structure and reference logic.

## 11. Open questions and items to verify

1. Confirm the owner's exact ComfyUI version and active MiniMax H3 R2V workflow JSON.
2. Confirm exact installed Ref2VA diffusion, text encoder, video VAE, audio VAE, and any LoRA files.
3. Confirm whether the owner is using base R2V or the optional Turbo path.
4. Measure local memory pressure, swap, and elapsed time with two relevant refs versus the full project set of eight refs.
5. Test whether explicitly marked future-scene references remain absent from the current shot.
6. Compare identity retention with `ref_image_size=match` and `max`, changing no other settings.
7. Test a separate-finger glove correction when the approved boy reference shows mittens.
8. Test 9:16 reference adherence and composition with the actual current workflow.
9. Compare a static wide establishing shot against a subtle tracking shot for motion stability.
10. Record the exact ComfyUI length values that produce the desired shortest supported clip and verify actual output duration.
11. Test spoken Russian dialogue and voice consistency in later dialogue-heavy clips; do not extrapolate from the opening silent shot.
12. Determine whether an official H3 Context-IR preprocessing step is present in the local ComfyUI workflow or whether the owner is using direct local prompting only.
13. Build a controlled baseline before testing Turbo, style LoRAs, or alternate reference scaling.

## 12. Change history

| Date | Model/version | Change | Evidence/source |
|---|---|---|---|
| 2026-12-24 | MiniMax H3 Base Ref2VA / R2V | Initial research draft created: official R2V six-section format, reference roles and ordering, supported input limits, output specs, ComfyUI workflow notes, parameter guidance, and planned owner test H3-R2V-OBS-001. No owner generation result recorded yet. | MiniMax H3 README and full-reference prompt guide; Comfy-Org MiniMax H3 native and prompt-guide documentation |
