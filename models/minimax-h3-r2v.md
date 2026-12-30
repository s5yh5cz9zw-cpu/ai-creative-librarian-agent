# MiniMax H3 — Reference-to-Video (R2V) — AI WORKING INSTRUCTIONS

> **Purpose:** Supply this file to an AI assistant before preparing prompts for MiniMax H3 full-reference / Reference-to-Video generation in ComfyUI. Read the complete file before assigning references, writing a prompt, or suggesting settings.
>
> **Document status:** Official MiniMax and Comfy-Org source review is dated 2026-12-25; owner working guidance updated 2026-12-30. The winter short-film production has now been completed, assembled, and published. The owner reports a strong final result and more than 1,000 Instagram views as of 2026-12-30. This is owner-reported production context, not a standardized model benchmark. The completed project exposed additional prompt-writing issues around in-clip angle changes and metallic/default-sounding dialogue voices; the corresponding prompt-only guidance is recorded below. The raw final video has not been independently inspected in this documentation workflow.
>
> **Important scope:** This file covers the open-weights MiniMax H3 **R2V / Ref2VA** mode. Do not silently substitute H3 I2V/FL2VA, T2V, hosted API variants, H3 Highspeed, or another MiniMax model.

## 0. File metadata

- **Model:** MiniMax H3, open-weights base model.
- **Exact task variant:** H3-Base-Ref2VA / reference-to-audio-video (R2V).
- **Developer:** MiniMax.
- **ComfyUI implementation:** Comfy-Org MiniMax H3 R2V workflow and native nodes.
- **Research checked:** 2026-12-25.
- **Owner environment:** Apple Silicon MacBook Pro M5 Max, 48 GB unified memory is the broader ComfyUI environment reported by the owner; the exact currently active H3 workflow, model files, quantization, runtime, and device placement must be confirmed before giving hardware-specific advice.
- **Documentation status:** Official R2V prompt format, reference mapping, and published ComfyUI settings reviewed. Owner-specific behavior includes completed-project observations and a small number of local workflow tests; these must remain labelled Observed unless repeated testing establishes broader validity.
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
| Official H3 Prompt Writing Skill and Full-Reference Guide | MiniMax, in the H3 repository | https://github.com/MiniMax-AI/MiniMax-H3/tree/main/.agents/skills/h3-prompt-writing | Current R2V six-section structure, Subject/Picture/Video/Audio labels, retention analysis, shot description and mode distinctions |
| Current official Full-Reference Mode Rewrite Output Format Guide | MiniMax, in the H3 repository | https://github.com/MiniMax-AI/MiniMax-H3/blob/main/.agents/skills/h3-prompt-writing/references/ref-en.txt | Confirms that one subject may be defined by multiple reference assets and one reference asset may provide multiple subjects; a standalone Picture label is reserved for an actual frame/keyframe/composition anchor |
| Full-Reference Mode Rewrite Output Format Guide (legacy hosted copy) | MiniMax | https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/docs/VIDEO_PROMPT_WRITING_GUIDE_ref_en.md | Earlier published R2V six-section guide; cross-check against the current repository skill |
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

The official model specification lists 4–15 seconds. The owner reports that the current active ComfyUI workflow exposes shorter duration values as well. Treat this as an owner-reported workflow observation, not a change to the official specification. When preparing a clip, use the actual duration controls and values visible in the owner's active graph; record the selected value and the resulting output duration. Do not automatically force a 4-second clip or tell the owner to trim it until the local control has been checked.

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

**Owner project rule — style-only location references when geometry is unreliable:** If the owner says a location photo should supply only style, define it explicitly as a style/material/lighting reference, not a spatial-layout or geometry reference. Name only the transferable visual qualities (for example wall finish and color, railing material/design language, floor finish, lighting character, and the general age/type of residential interior). Explicitly exclude the source photo's exact floor plan, staircase topology, number and direction of flights, landing dimensions, door positions, camera viewpoint, and perspective. Then describe the required target spatial layout independently in `detailed_description`, in physically coherent chronological order. Do not say that the target must reproduce the reference's exact architecture or spatial arrangement when the owner has requested style-only use.

### 4.4 Build a different active reference set for each shot

Do **not** automatically connect the entire film's image inventory to every clip. Keep all approved project assets available, but select only the minimum useful references for the current shot.

For each new clip:

1. Decide which characters, locations, wardrobe variants, and props are actually visible.
2. Connect only images needed to define those visible elements. Add a continuity reference only when it serves a concrete purpose.
3. Remove references that are irrelevant to the current shot. Do not keep future locations or characters connected just because they will appear later.
4. After adding, removing, or reordering images, read their current ComfyUI connection order and renumber them from `<Picture 1>` for this clip.
5. Update `subject_definitions`, `summary`, `retention_analysis`, and all picture tags to match the new active order.
6. Before generation, report the exact active reference order and verify it against the visible ComfyUI slots.

This per-shot selection is the preferred working procedure for the owner's film. It reduces opportunities for unrelated references to compete or leak into the shot. Any quality or memory benefit remains unmeasured in the owner's local workflow.

### 4.5 References intended for later scenes

By default, omit images for characters and locations that are not visible in the current clip. If an owner-directed test deliberately keeps future-scene references connected, label them as continuity-only and state that they must not appear in the current shot. Use `weak_reference` only when they genuinely supply broad context.

This is a prompt strategy, not a guarantee that unused references will have zero influence. Record any reference interference and compare with a controlled run using only active-shot references.

### 4.5 Reference images are not automatically first frames

A character reference on a plain background is not a first frame. A photograph of the target environment is not automatically a first frame either. Use a standalone `<Picture N>` anchor only when the target clip should start from that exact composition or when it is a defined storyboard/composition anchor.

### 4.6 Reference image scaling

Comfy-Org documents `ref_image_size`:
- `match` is the default and fits reference images to the generation canvas.
- `max` retains a 2048-pixel short edge and is much slower; it does not upscale smaller input images.

For a first controlled test, keep the documented default `match` unless the active workflow exposes a specific reason to change it. This is a practical starting point, not a universal quality recommendation.

### 4.7 Separate face and full-body references

**Official:** The current MiniMax Full-Reference guide explicitly permits one `<Subject N>` to be defined by multiple reference assets, and one image to provide multiple subjects. There is no requirement to keep a face close-up and full-body character image merged into one collage.

**Recommended controlled test for this owner's next courtyard shot (not yet validated):**
1. `<Picture 1>`: a clean, sufficiently large face/shoulders crop. It defines facial identity and visible facial proportions.
2. `<Picture 2>`: the full-body image. It defines height/proportions, silhouette, hair/hat, and the approved complete winter outfit.
3. `<Picture 3>`: the snowy courtyard/playground image. It defines only the location layout, playground equipment, paths, and surrounding buildings.

Define a single character subject using both `<Picture 1>` and `<Picture 2>`; define the courtyard as a second subject using `<Picture 3>`. State each image's specific contribution. Do not create standalone `<Picture N>` entries unless an image is deliberately used as an actual keyframe or composition anchor.

If separate source images are unavailable and only the original collage exists, it can remain as one reference for a fallback test. Do not claim that splitting will necessarily improve identity: compare only after recording the baseline and keeping other settings constant. Avoid tiny or heavily compressed face crops.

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
<Subject 2> is the father shown in <Picture 2>; this image defines his adult identity and appearance for later family scenes.<Subject 3> is the snowy residential courtyard shown in <Picture 3>; this image defines the outdoor location and its spatial character.```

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

**Shot-to-shot action continuity (owner project rule):** At the start of every new clip, identify the exact state reached at the end of the previous shot. Do not repeat an action that has already happened in the preceding clip. For example, if the boy has already pressed the intercom button, the next waiting close-up starts after the press; his hand is no longer pressing the button and he does not press it again. Describe the new shot's action from that established state onward.

**Intercom door-release and physical door operation (owner project rule):** Distinguish unlocking from opening. The intercom/electric strike only releases the latch; it does not physically swing the door open. The release sound is mandatory and must be explicitly audible: a short, distinct electromechanical lock buzz/rasp (`bzzzt`) immediately followed by a solid mechanical latch click (`clack`), synchronized to the unlock event and clearly distinguishable from the earlier intercom call ringtone. Do not substitute silence, a generic high-pitched beep, or the call ringtone. The door must remain still until the lock-release sound has occurred and the boy's hand applies force. Avoid relying on the ambiguous word “outward” alone. Describe the movement relative to the boy and camera: the boy stands outside facing the closed door; he grips the exterior handle and PULLS it toward his own body. The door leaf visibly swings toward the boy and toward the exterior camera; its free edge arcs closer to his torso/camera. The door must NOT swing away from him or recede into the building hallway. Show the outside face of the door coming toward the camera as it opens. Preserve the reference's exact left/right orientation, hinge side and handle on the free edge opposite the hinges; do not mirror the door or swap handle/hinge sides. Keep the door physically still until the boy pulls it; synchronize visible hand force and door motion. The opening must be wide enough for him to step around the door leaf and cross the threshold into the building. After crossing the threshold, he keeps facing forward into the building and continues moving inward; he must not turn back toward the camera or courtyard. Keep the camera on a stable side/rear three-quarter track and do not orbit around him.

**Brisk physical action timing (owner project rule):** For short entrance clips, do not stretch unlocking, reaching, handle operation, door swing, and entry into separate slow beats. Use one brisk, continuous real-time action with no waiting pauses and no slow motion: a brief lock buzz/click, immediate hand-to-handle contact, a decisive pull that swings the door toward the boy/camera, then two quick steps through the opening. The door should begin moving as soon as the boy pulls and the boy should cross the threshold promptly. Keep the action readable but energetic; do not spend a large fraction of the clip merely reaching for the handle or slowly opening the door.

**Winter-story apartment hallway undressing shot — use the actual location and indoor-character references (owner clarification):** Do not invent the apartment entry hall if the owner has a photograph of it. Connect the actual hallway photo and use it to preserve the apartment's real layout, shoe cabinet/hooks/mat if present, wall/floor finishes, lighting and camera perspective. Also connect the approved image of the same boy without his outdoor winter outerwear; use it to define the clothing/body appearance underneath the orange winter jacket and the correct indoor look after undressing. For a controlled prompt, recommended order: Picture 1 = face crop (identity); Picture 2 = full-body winter outfit (starting state); Picture 3 = boy without winter outerwear (underlying indoor appearance / target after removing coat, hat and mittens); Picture 4 = actual apartment hallway photo (location and composition). Define the two boy images as the same character at different wardrobe states, not as different children. The boy-without-outerwear reference is not a request for nudity: preserve the actual indoor clothes visible in that reference. Do not invent or change those clothes. The hallway photo is a true location reference, not a generic style reference. Do not use the stairwell photo for this apartment interior. Keep the shot duration at the already established 4 seconds unless the owner changes it; simplify the undressing action to fit the duration rather than silently extending it. Keep the sequence physically continuous: remove the hat, mittens and jacket by hand; begin removing boots only if it fits within the shot, without teleporting or making clothing disappear. The boy must not instantly switch to the indoor reference appearance before he physically removes the outdoor layers.

**Winter-story stairwell shot — failed style-only reference isolation and next-step rule (owner-observed):** The owner tested the 8-second two-flight shot with Picture 3 (the stairwell/landing photo) explicitly described as style-only, but H3 still followed the reference's spatial layout and produced an incorrect route: the boy initially ran downward, turned, and invented/extended staircase geometry where it could not exist. Therefore, for further attempts at this specific dynamic stairwell sequence, do NOT connect the stairwell photo at all. Use only Picture 1 (boy face crop for identity) and Picture 2 (boy full-body image for proportions and outfit). Construct the entire stairwell spatial layout and upward route from text, or use a new deliberately neutral style-only crop that contains wall/railing/material texture but no visible stairs, landings, doorways, perspective lines, or spatial layout. The currently generated clip may be salvaged by trimming away the incorrect opening and keeping only the segment where the boy is visibly ascending. Do not claim that labelling a full stairwell photo “style-only” reliably prevents geometry transfer in H3; this specific owner test shows that it did not.

For the target sequence, the route remains: first flight upward; cross the very small intermediate landing in about 0.5 seconds; second flight upward to a higher level; reach and open the apartment door without revealing the apartment interior. Every stair riser along the boy's path must lead to a higher elevation. The camera changes angle while he crosses the landing, but the boy's physical route remains continuous and upward. Preserve the successful opening movement from the first-flight clip. Timing remains 0.0–3.5s first flight; 3.5–4.0s landing/camera transition; 4.0–6.5s second flight; 6.5–8.0s apartment door. Keep all winter clothes on.

**Do not change owner-specified clip duration (owner project rule):** Preserve the duration already established for a storyboard shot. Never silently lengthen or shorten a clip because the prompt seems busy. If a sequence is too dense for the fixed duration, simplify the action while preserving its essential order and briskness; ask before proposing a different duration. For the winter-story apartment entrance shot (boy opens the door and enters), the owner has explicitly set the duration to **3 seconds**, not 4 seconds. All action must fit briskly inside those 3 seconds: audible electric unlock buzz and latch click, immediate handle grip and pull, the door transitioning from Picture 3's closed state to Picture 4's approved open end state, and the boy starting/crossing into the entrance. No slow motion or idle pauses.

**Updated visual-reference strategy for the winter entrance shot (owner-approved composition, pending H3 test):** Connect BOTH photographs of the SAME apartment entrance and SAME physical door, because they define two different temporal states, not two competing alternatives. Use this exact active image order: (1) boy face crop for identity; (2) boy full-body image for proportions and outfit; (3) original closed-door entrance photograph; (4) edited photograph of that same door in the approved partially open position. Define one entrance subject using both Picture 3 and Picture 4. Picture 3 defines the exact door design, exterior surface, handle, hinge, frame, facade, and the closed starting state. Picture 4 defines the target open-door end state, swing direction, door angle, perspective, and final composition. State explicitly that both pictures show the same door from the same exterior viewpoint: Picture 3 is BEFORE the action; Picture 4 is AFTER the action. The video must animate a continuous transition from the closed state in Picture 3 to the open configuration in Picture 4. Do not render two doors, a split composition, a dissolve, or two simultaneous states. Match Picture 4's approved composition: the opened leaf is on the RIGHT foreground, its exterior face is visible, and it partially overlaps/obscures the entrance opening. Do not reinterpret the door swing or reverse its orientation. Picture 4 is a target end-state/composition reference, not an exact first frame. Keep the requested clip duration at exactly 3 seconds. This is a proposed controlled test; do not claim success until the owner reviews the H3 output.

**Repeated door-swing direction failure — stop escalating text-only wording (owner-observed limitation):** The owner has reported that multiple increasingly explicit prompts still generated the door swinging away from the boy, despite instructions that the boy pulls the handle toward himself and that the free edge moves toward him/camera. Treat this as an observed failure of text-only directional control for this specific entrance/reference, not as evidence that more synonyms or louder capitalization will fix it. Do not keep producing near-identical prompts that only repeat “toward the boy,” “toward camera,” or “outward.” The current closed-door photo defines appearance and visible handle/hinge details but may not sufficiently establish the intended swing trajectory. Preferred corrective test: provide an additional visual reference showing the same door partially open with the leaf visibly swung toward the exterior/courtyard and the boy's side; use it specifically as a door-state / swing-direction reference while retaining the closed-door reference for exact design. Alternatively, split the action into controlled shots: a handle-and-latch insert, then a clearly composed door-leaf movement shot with the intended open-door reference, then the boy passing through. Do not claim this will guarantee the result; mark it as the next controlled test. If no suitable open-door reference is available, be transparent that the swing direction is not reliably controllable from the current single closed-door image plus text alone.

**Door handle, hinge, and swing geometry (owner project rule):** Preserve the door's exact left/right orientation from the entrance reference; do not mirror or flip the door. The handle is on the free/latch edge of the door leaf, opposite the hinge/pivot edge. The boy must reach for and grip that actual handle at the correct edge, not at the hinge side or an invented location. Keep the hinges on the opposite edge and make the door rotate around that fixed hinge axis. The direction of swing must be physically consistent with the visible hinge placement and the boy's position on the exterior side. Do not swap the handle and hinges, move the handle mid-shot, or let the door swing in a direction that contradicts its hinge geometry. Show the handle clearly enough to read the hand-to-handle contact before the door moves.

**Spatial orientation and background direction (owner project rule):** When a character stands facing a door/intercom, explicitly define the camera's physical position and the direction of the background. For the boy waiting at the intercom: the door and intercom are directly in front of him, near/behind the camera and outside the background plane; the camera is positioned beside the entrance and looks outward toward the courtyard; the snowy courtyard is behind the boy and must be the visible background. Do not place the entrance door behind the boy or use the entrance reference as a background plate. Use the entrance photo only to preserve the door/intercom design and their spatial relationship to the boy. State this geometry explicitly in both the subject definition and shot description. If the door is not meant to be visible, say it is immediately in front of the boy but outside the frame.

**Explicit elevated camera angle for the intercom waiting close-up (owner project rule):** The boy's waiting close-up must be filmed from slightly above, not at eye level and not as a straight-on frontal portrait. State that the camera is physically elevated above the boy's head/eye line and tilted downward toward him in a gentle high-angle view (a clear downward tilt, approximately 15–25 degrees as a starting description). The top of his knitted hat and his shoulders should be slightly visible from above. The camera must visibly look down toward the boy rather than meet his gaze horizontally. Do not rely only on the vague phrase “slightly above eye level”; explicitly contrast the intended elevated angle with a level frontal shot.

### 5.6 Camera and shot structure

Use natural English phrases to describe camera moves inside the shot. The current official MiniMax guide specifies that camera movement belongs naturally inside the shot description; when useful, express **motion type + amplitude + speed**. Available movements include Static Shot, Tracking Shot, Pan Left/Right, Truck Left/Right, Push In, Pull Out, Tilt Up/Down, Pedestal Up/Down, and Arc Shot.

**Owner's working preference:** do not default to a static camera in every shot. Include purposeful camera movement whenever it strengthens the action, spatial reveal, or emotional emphasis. Choose the simplest movement that serves the shot and describe it as a natural action in the scene, not as a detached list of labels.

For identity-sensitive shots, prefer controlled, smooth movement where appropriate (for example, a slow tracking move with small amplitude while keeping the face in a readable three-quarter view). Avoid adding a complex orbit, rapid camera change, or unnecessary reframing just to make the shot dynamic. A static shot remains appropriate when deliberate stillness or maximum facial readability is the intended visual choice.

**Evidence status:** The user's camera-movement preference is an owner instruction. The recommendation to use restrained movement in identity-critical shots is a practical prompt strategy/hypothesis, not a proven face-lock mechanism. Do not claim that camera movement itself improves facial identity.

A cut introduces new information about subject, space, state, viewpoint, or time. When only a slight distance or angle change is needed, prefer a purposeful camera move within the shot rather than an unnecessary cut.

### 5.6a Character scale and facial animation — owner-observed correction

**Owner-reported result (winter story, shot approaching the apartment entrance, 2026-12-25):** The entrance and door rendered too small relative to the boy. His face also remained static despite a prompt asking for blinking, breathing, and subtle facial movement. The result has not been independently inspected from the raw video.

**Prompt strategy for the next controlled tests (hypothesis, not a guaranteed model capability):**

- **Set real-world scale explicitly.** Describe an ordinary full-size residential entrance door, not a miniature doorway. When the child stands beside it on the same ground plane, the door should be roughly 1.7–1.8 times the child's height; the boy should appear a little over half the door height. Treat this as a visual proportion guide, not a measured fact about a particular building.
- **Control relative scale without changing a camera move that already works.** The owner reports that the camera movement in the latest courtyard-to-entrance shot was good and should be preserved. Do not diagnose that movement as the cause of the scale problem or change it by default. Keep the boy and doorway at comparable depth when their relative scale is important; describe the entrance as a full-size residential doorway and give an explicit child-to-door height relationship. Only adjust camera placement if a later controlled test shows perspective distortion is actually responsible.
- **Do not expect readable facial animation from a distant full-body shot.** When facial movement is important, use a medium or close framing that makes the face large enough to read. A wide shot can establish geography and scale; reserve expressive beats for a separate closer shot.
- **Animate the mouth as well as the eyes whenever the face is visible.** Do not rely on blinking alone. Describe a short, observable sequence: the gaze shifts toward the next point of attention; one clear blink; the jaw lowers slightly on an inhale; the lips part and close with breathing; the cheeks and corners of the mouth move so the smile subtly changes into the next expression. This is facial motion, not dialogue: do not invent speech unless requested. Make the movement readable in a medium or close shot and give it enough screen time.
- **Separate identity from animation.** Preserve stable facial features and proportions, while explicitly allowing the eyes, eyelids, lips, cheeks, jaw, and head pose to move. Avoid overloading a very short shot with many tiny facial actions.
- **Evaluate close-up behavior separately.** If the face remains static in a close shot with one clear, observable action, record that failure and investigate other factors in the active workflow/reference setup. Do not assume that adding more facial adjectives will solve it.
- **Make intercom call audio recognizable and prominent when requested.** Do not describe it as a single short beep. Specify a characteristic residential entryphone call pattern: repeated multi-pulse or alternating two-tone electronic ringing with a slightly buzzy speaker quality, continuous/repeating for the full requested shot when the caller is still waiting. Make it clearly louder than the outdoor courtyard ambience and the dominant foreground sound, sourced from the intercom just in front of the character/off-camera near the entrance. Avoid phone ringtones, notification pings, generic high-pitched sine beeps, and alarm sirens. Keep wind/footsteps/clothing sounds subordinate. This is owner-directed sound design guidance; actual timbre and loudness remain generation-dependent and must be evaluated from the output.

**Evidence status:** The scale mismatch and static face are owner-reported observations from one result. The scale/perspective and close-framing recommendations are proposed corrective tests, not validated H3 behavior. Do not claim that these changes have fixed the issue until the owner reviews a new output.

### 5.6b Single-shot and multi-shot clips — choose the intended structure explicitly

MiniMax H3 R2V can generate either:
- **one continuous shot** within the clip; or
- **a sequence of distinct shots** inside the same generated clip.

Do not impose a one-shot limit when the storyboard calls for multiple angles or framings. Choose the structure from the approved shot plan.

**For a multi-shot clip:**
1. State in the summary that the clip contains a sequence of distinct shots.
2. Use the official shot-section structure inside detailed_description: [Shot 1] for the opening shot without a timestamp, then [Shot 2] At 00:03.500, ...; [Shot 3] At 00:06.000, ... and so on. Use increasing cut times that fit the actual clip duration.
3. Describe each shot independently: shot size/framing, camera position and angle, screen direction/180-degree axis, visible characters and objects, action, expression/gaze, and relevant sound/dialogue.
4. Make the boundary explicit. Say whether it is a direct cut or a deliberate transition; do not rely on vague phrases such as “the camera gets closer” to imply a new shot.
5. Give each new shot its intended camera setup from its first frame. Do not accidentally describe an unrequested intermediate angle or an unplanned camera move.
6. Preserve story continuity across the cut: the next shot starts from the actual physical/action state reached at the end of the previous shot. Do not reset a completed action or move objects back to an earlier state.

**For one continuous shot:** state that it is one uninterrupted take and describe any intended continuous camera movement (for example, a slow push-in or tracking move). Do not add internal cuts or a second camera setup unless the owner asks for them.

**Distinguish a camera move from a cut:**
- A push-in, pull-out, pan, tilt, or tracking move changes the camera continuously during one shot.
- A cut changes to a separately composed shot with a new camera setup.
- A multi-shot sequence may combine both, but assign each move to the correct shot and specify its timing.

**Owner-observed prompting lesson (2026-12-30):** In SH12, the prompt asked for a deliberate cut, compared the framing with the previous clip, described the camera as having moved closer, and also requested a push-in. H3 produced a profile view followed by a frontal view inside the clip. This showed that angle changes can occur, but the result did not follow a sufficiently precise shot plan. The correction is not to ban multi-shot clips: when multiple plans are intended, define each one with separate [Shot N] sections and explicit cut times. When only one plan is intended, avoid comparative transition wording and define that single setup clearly.

### 5.6c Spatial continuity across separate clips — owner project rule

Maintain a compact continuity map for every sequence. Record only the details that matter for the upcoming shot:

- **Room and environment geometry:** walls, windows, doors, thresholds, stairs, landings, and fixed architectural features.
- **Furniture and object placement:** table, chairs, shelves, cups, newspaper, tools, props, and their stable positions relative to the room and one another.
- **Character placement and state:** which side of the table/room each person occupies, body orientation, hand position, gaze direction, posture, clothing state, and distance from other objects.
- **Camera geography:** camera side, height, viewing direction, screen direction, and the 180-degree axis. Do not cross the established axis unless the owner explicitly requests it.
- **Action state:** what has already happened, what remains in progress, and the exact state that must continue at the opening of the next clip.
- **Lighting state:** time-of-day impression, dominant source direction, practical lights, exposure, and the established colour treatment.

At the start of a new clip, the scene state must equal the actual end state of the preceding clip. Do not reset a completed action, move objects back to earlier positions, restore a prop to a previously used state, or make a character repeat an action already completed. A deliberate new camera angle is allowed, but the physical room layout and character/object geography must remain coherent.

A final frame from a previous clip may be used as a spatial-continuity reference only when it genuinely helps. Define the role narrowly: it supplies character positions, distances, screen direction, body orientation, gaze direction, camera axis, room geometry, object placement, and lighting. It is not the next clip's first frame, not a composition target, and not an image to recreate. If H3 still copies it as the opening frame or reproduces the previous composition, remove that image reference and describe the continuity map in text instead. Do not keep adding stronger synonyms to a reference that is visibly overriding the intended new shot.

The first frame of the new clip must already show the new shot's intended composition and camera setup, while continuing the correct physical state from the previous clip.

### 5.6d Complete action, dialogue, and final hold — owner project rule

Do not let a clip end while its main action, spoken line, or physical gesture is still in progress. Allocate an explicit closing portion of the duration for completion and settling.

- Finish the spoken line fully before the final frame; then let the lips close naturally.
- Complete the hand movement, turn, step, or other gesture before the end hold begins.
- Allow the character's expression and posture to settle into the intended final emotional state.
- Reserve a stable final hold, commonly about 0.5–1.5 seconds when the clip duration permits. Scale this to the actual clip length and complexity; it is not a mandatory fixed value for every duration.
- Keep the camera stable during the hold unless a deliberate continuous movement is part of the planned ending.
- Let natural room tone or environmental sound continue to the final frame; do not crop the audio abruptly after the last word.

Do not end mid-word, mid-syllable, mid-gesture, mid-turn, during a blink that obscures the intended expression, or on an unstable transitional frame. The final image should look like a completed visual beat, not an arbitrary frame sampled before the action resolves.

**Owner's current film example:** For the five-second SH13 ending, the requested final 1.5 seconds are reserved for a quiet settled hold after the boy says «Ну хоть так». Treat the timing as an owner-approved prompt rule; do not claim that every generation will automatically produce the intended hold without reviewing the output.

### 5.7 Language, dialogue, and audio

- Write the R2V section structure and visual description in English.
- Keep dialogue/lyrics in the user's language inside `<d>[Language] ...</d>`.
- Give speakers stable IDs `(S1)`, `(S2)`, etc., in their order of first audible appearance across the **entire multi-clip story**, not separately in each clip. Preserve the same ID and intended voice identity whenever that character speaks again. For the completed winter story specifically, the boy is `(S1)` and the father is `(S2)` because the boy is heard first. This mapping is project-specific, not a universal model convention.
- State delivery and timing in the shot description. Do not rely on voice references to determine the exact words; specify the spoken line in the prompt.
- Write individual, character-specific voice direction instead of relying on generic labels such as “natural”, “clear”, or “warm voice”. Where useful, define the character's apparent age, register, timbre, resonance, texture, breathiness/rasp, conversational pace, connected articulation, pitch movement, pauses, emphasis, emotional subtext, and relationship to the listener. Choose only traits that fit the character; do not stack contradictory adjectives.
- Direct the performance as a specific human interaction, not as narration for an audience. For restrained dialogue, describe the thought behind the line and how it is spoken in context. Keep small human timing and intonation variations; avoid perfectly even pitch/rhythm, over-enunciation, commercial/narrator delivery, theatrical punchlines, exaggerated bass, cartoonish child voices, and generic synthetic/TTS phrasing.
- Keep the same character's recognizable voice identity across clips, while allowing the acting to change with the scene. Do not invent extra dialogue, filler words, whispers, or mumbling. Preserve the exact words and language inside the required dialogue tag.
- Prompt-only voice direction is not a guaranteed fix for metallic or generic audio. The owner reported that both the father and child still sounded somewhat metallic/default after multiple prompt revisions in the winter story. Record this as an owner-observed limitation; do not claim the cause is known or that adding more adjectives will solve it.
- Reference audio is optional. Audio references can carry characteristics such as voice timbre, sound texture, or rhythm; they do not automatically provide dialogue wording. **For the current winter story, the owner chose to stay with prompt-only voice direction and defer audio-reference experiments to future projects.** Do not introduce external audio references into that project unless the owner asks. Future audio-reference tests should be documented separately and should not be presented as already validated.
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
| Shorter duration values in owner's active ComfyUI workflow | Owner reports that the current UI/workflow permits selecting durations below 4 seconds; exact minimum, frame mapping, and whether every value completes successfully are not yet measured | Owner-reported, needs a recorded test; use the actual values exposed by the active workflow rather than assuming the published 4-second minimum applies identically to this local graph |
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

### 7.4 Owner-tested learned two-pass latent upscale — one successful local run

**Status: Observed once; keep as a working candidate, not as a universally validated recipe.**

The owner reported a successful generation using the learned H3 latent upscaler after the AV latent was split. The successful graph's key routing was:

1. Run the first sampler and use its denoised output.
2. Split the AV latent before upscaling.
3. Load the file minimax_h3_latent_upscaler_3d_v1_bf16.safetensors with the LatentUpscaleModelLoader node.
4. Apply MiniMaxH3LatentUpscaleWithModel to the **video latent branch only**. Do not pass the joined AV latent through the learned video upscaler.
5. Keep the conditioning upscale separate at 1.5× with bislerp.
6. Keep audio on its own branch, with its own H3 resampling/noise handling and audio sigma shift; recombine the video and audio latents before the second sampler.
7. The tested second pass used BasicScheduler = simple, 15 steps, and denoise 0.4.

The owner confirmed that this workflow generated successfully and retained it as the current working candidate after earlier interpolation-based upscaling had produced ghosting/ripple artifacts. This is one owner-reported successful run, not repeated validation across seeds, clips, or hardware.

**Do not claim a speed improvement from the recorded 17:58 run.** The first pass was already cached, so that elapsed time is not a valid full fresh-generation benchmark. No controlled speed comparison was established.

### 7.5 Concatenating clips with different output dimensions — local ComfyUI post-production note

The native ConcatenateVideo node requires all connected clips to have identical frame dimensions. The owner encountered a SaveVideo failure when the generated segments had mixed sizes (including 768×1376, 960×1728, 864×1568, 1080×1942, 608×1056, and 704×1280).

The owner resolved the assembly by normalizing each segment before concatenation:

LoadVideo → Get Video Components → ImageScale (Lanczos, 864×1568, center crop) → Create Video → ConcatenateVideo → SaveVideo

Reconnect each segment's original audio and FPS to Create Video; do not silently discard or replace them. The 864×1568 canvas was selected because it was the most common dimension in that particular sequence. Center cropping can trim edges on clips with a different source aspect ratio, so inspect the frame edges after normalization.

The owner confirmed that the final video assembled successfully using this approach. This is a local post-production workaround, not an H3 model capability or a universal target resolution.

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
| A clip changes angle internally when only one shot was intended | Prompt language may have described a cut, compared the new camera with the previous one, or narrated a camera repositioning | Specify the final camera setup as already established in frame one; use the one-clip/one-shot rule in Section 5.6b. This is a prompt strategy to test, not a guarantee. |
| Dialogue sounds metallic, synthetic, or generic | Text-only voice direction may not fully control the generated audio timbre; generic voice wording may also leave the speaker under-specified | Use the individual voice-design guidance in Section 5.7 and keep speaker identity consistent. Do not promise that prompt wording alone can remove metallic artifacts. Current project uses no external audio references; future reference tests are deferred by the owner. |

A failure's cause must not be stated as fact until a controlled test establishes it.

## 9. Tested patterns and examples

### 9.1 Owner project test — first shop-passing shot

**Test ID:** H3-R2V-OBS-001  
**Status:** Prompt candidate prepared; not yet submitted and no generated result recorded.  
**Task:** First 9:16 vertical clip of the short photorealistic comedy film.  
**Owner-approved opening order:** grocery store first, then playground/courtyard.  
**Current active image order (confirmed by owner for this shot):**
1. Boy's approved outdoor character reference — identity, apparent age, face, hair, and outdoor clothing. This image is not the first frame; do not copy the plain grey studio background or neutral character-reference pose. The film's approved handwear is blue knitted gloves with separate fingers.
2. Approved grocery-store location reference — exact small detached shop, facade, entrance/window arrangement, faded PVC banner «ПРОДУКТЫ», warm interior, and the established three-quarter viewing direction. This image is not the first frame.

No other images are connected for this first clip. Do not add father, playground, apartment entrance, stairwell, hallway, or kitchen references.

**Shot interpretation:** Because the owner has connected both the boy and shop images for the first clip, this candidate shows the boy running past the shop on the snowy pedestrian path. The shop remains the established background/location; the boy is the moving foreground subject. One continuous static wide shot, no cuts. If this interpretation changes, revise the prompt before running.

**Prepared R2V prompt candidate (revised after owner feedback; not yet generated):**

```text
subject_definitions:
<Subject 1> is the five-year-old boy shown in <Picture 1>. This reference defines his identity, age, face, dark chestnut-brown hair, and approved outdoor winter outfit: burnt-orange puffer jacket, dark winter trousers, winter boots, and the blue-yellow-red knitted earflap hat with a pom-pom. Do not copy the plain grey studio background or neutral standing pose. His approved handwear is blue knitted gloves with separate fingers.
<Subject 2> is the small neighbourhood grocery store shown in <Picture 2>. This reference defines the specific detached single-storey shop, its aged facade, entrance and shop-window arrangement, slightly weathered glass, small faded PVC banner reading «ПРОДУКТЫ», visible warm interior, and its three-quarter viewing side.

summary:
[reference generation] Generate the first 9:16 vertical opening clip of the film: the boy runs past the established neighbourhood grocery store on a snowy winter path. <Subject 1> supplies the boy's identity and outdoor wardrobe; <Subject 2> supplies the exact shop and its surroundings. One continuous shot, with the boy's face clearly visible in a three-quarter frontal view.

retention_analysis:
<Subject 1> (appears in [Shot 1]): partially_preserved - preserve the boy's identity, apparent age, face, hair, and approved outdoor outfit; change the neutral studio pose into a natural run. His face must remain visible and recognizable during the action. Use the approved blue separate-finger knitted gloves.
<Subject 2> (appears in [Shot 1]): fully_preserved - preserve the same small detached shop, its proportions, facade, entrance, window layout, aged glass, modest PVC banner and warm visible interior. Retain the same side of the building and three-quarter viewing direction; do not redesign the storefront.

detailed_description:
The target is a grounded photorealistic live-action scene with natural child proportions, believable winter materials, coherent camera perspective, and the warm sunny colour treatment established for this film. The shot should feel like an ordinary childhood memory in a real provincial Russian neighbourhood, not a glossy commercial or a stylized postcard.
[Shot 1] One continuous wide environmental shot in vertical 9:16, lasting approximately 3 seconds, or the nearest shorter duration supported by the active workflow. The camera is at ordinary pedestrian eye level across the snowy path, looking toward the shop from the same side and three-quarter direction as <Subject 2>. Keep the camera static. Show the complete small detached grocery building at a comfortable distance, with generous snowy space around it; the shop must not fill the frame or become a close-up. Preserve its actual proportions and established storefront layout. The small, slightly faded cream PVC banner remains close against the facade above the entrance and reads «ПРОДУКТЫ» in simple dark-red Cyrillic lettering. The shop window is mildly aged and slightly dusty, with natural winter reflections, while the warm amber-lit shelves and everyday groceries remain visible inside. Do not replace the shop with another design or move the viewpoint to the opposite side.

<Subject 1> runs along the compacted snowy pedestrian path, passing the shop from the left side of the frame toward the right foreground on a shallow diagonal toward the camera. His upper body and face are turned three-quarters toward the camera, so his face is clearly visible and recognizable throughout the main part of the run. His head remains naturally aligned with his movement; he is not looking directly into the lens, but his face must not turn away from the camera. Avoid a rear view or a strict side profile. He is a small five-year-old boy, matching his reference identity and outdoor clothing: burnt-orange winter puffer jacket, dark trousers, dark winter boots, and the striped blue-yellow-red knitted earflap hat with its pom-pom. His blue gloves have separate fingers. He runs with short, quick, believable steps for his age, arms swinging naturally and jacket moving lightly with his stride. His expression is lively and genuinely cheerful, not exaggerated. Keep his full body visible, but large enough in the composition for his face to be clearly readable; do not make him a tiny distant figure and do not crop his feet. He must not obscure the shop entrance or banner.

The snowy ground, roof edges and nearby surfaces retain the winter conditions shown in the shop reference. The surrounding residential context remains modest and recognizably provincial, with old grey Soviet-era apartment buildings in the background. Warm low winter sunlight falls across the grey facade and reflects softly from naturally white snow. Keep the warm interior light visible through the window. No camera pan, zoom, cut, time jump, or transition to the playground in this clip.

overall_soundscape:
Quiet outdoor winter courtyard ambience: faint distant traffic, a light cold-weather breeze, the boy's boots crunching and scuffing packed snow, and a subtle rustle of his jacket and gloves. No intelligible speech or other voices.

non_diegetic_music:
N/A. No background music in this opening clip.
```

**Planned output:** 9:16 vertical, 24 FPS, one continuous shot. Use approximately 3 seconds or the nearest shorter value exposed by the owner's active ComfyUI workflow. The official H3 model specification lists a 4-second minimum, but the owner reports that the active workflow permits shorter values; the exact local minimum and output mapping are not yet recorded. Follow the visible workflow control and record the selected duration and resulting clip length. Keep `ref_image_size=match` if that is the exposed default. Avoid Turbo on this first reference-adherence/motion test.
**Evaluation required:** boy identity and age; approved clothing and separate-finger gloves; shop identity, banner and storefront; camera side/three-quarter direction; distance and full-building framing; boy's left-to-right path; natural child running; no unrelated location or person leakage; sound; elapsed time and local memory pressure/swap if available. After the owner shares the result, replace this candidate status with the actual run record and preserve the exact submitted text and settings.

### 9.2 Owner project test — second courtyard/playground shot

**Test ID:** H3-R2V-OBS-002  
**Status:** Prompt candidate prepared; not yet generated.  
**Owner report from the preceding test:** The latest result looked somewhat better than the earlier attempt, but the boy's face still drifts slightly. The owner has asked to continue testing stronger identity preservation and purposeful camera movement. Exact settings and actual image-slot order from the preceding run are not recorded; do not infer them.

**Proposed active image order for the next shot (confirm against the visible ComfyUI slots before submission):**
1. Face/shoulders crop of the boy — facial identity and visible facial proportions.
2. Full-body boy reference — body proportions, silhouette, hair/hat, and complete approved winter outfit.
3. Snowy courtyard/playground photo — location layout, playground equipment, path, and surrounding buildings only.

Define one boy subject using both Pictures 1 and 2. Define the courtyard as a separate subject using Picture 3. Do not use the courtyard photo as a first frame. Do not add a standalone Picture label for any of these images because they are content references, not concrete frame anchors. If only the original face/full-body collage is available, use it as one character reference and renumber the courtyard as Picture 2; record that fallback explicitly.

**Prepared R2V prompt candidate:**

```text
subject_definitions:
<Subject 1> is the same young boy represented by <Picture 1> and <Picture 2>. <Picture 1> is the primary facial identity reference: preserve the same recognizable face, facial proportions, eyes, nose, mouth, cheeks, jawline, hairline, and dark hair. <Picture 2> defines his child-sized body proportions, height, silhouette, hairstyle and hat as seen at full length, and the complete approved winter outfit. The two images depict one and the same boy; combine their information into one consistent character.
<Subject 2> is the snow-covered residential courtyard and playground shown in <Picture 3>. This reference defines the real layout of the yard, playground equipment, walking paths, nearby buildings, trees, and winter ground conditions. Use it as the location reference, not as a source of character appearance.

summary:
[reference generation] Generate the next 9:16 vertical story clip: the same boy moves through the snow-covered courtyard toward the playground. Pictures 1 and 2 jointly define the boy's identity and appearance; Picture 3 defines the courtyard location. One continuous shot with a gentle tracking camera move that keeps the boy recognizable and the playground clearly established.

retention_analysis:
<Subject 1> (appears throughout [Shot 1]): fully_preserved - retain the same boy's facial identity, age, facial proportions, dark hair, child-sized body proportions, and approved winter clothing from Pictures 1 and 2. The pose, expression, and movement change naturally for this shot while the character remains recognizably the same boy.
<Subject 2> (appears throughout [Shot 1]): fully_preserved - retain the courtyard's actual spatial layout, playground equipment, paths, buildings, trees, and snowy winter conditions from Picture 3. Adapt only the camera framing needed to show the boy moving through this location.

detailed_description:
The video is photorealistic live-action with the same warm, gently sunlit winter look established in the preceding scene. Natural child anatomy, believable fabric movement, realistic snow texture, and consistent outdoor daylight.

[Shot 1] A single continuous vertical 9:16 medium-wide shot in the exact snowy residential courtyard shown in <Picture 3>. The boy from <Subject 1> enters the visible courtyard path and moves from the left side of the frame toward the playground in the middle-right background. Keep enough of his body visible to read his short childlike steps and the complete winter outfit, while making his face large and clear enough to recognize. His face remains at a readable front three-quarter angle for most of the shot; his head stays naturally aligned with his movement and does not turn fully away from the camera.

The boy wears exactly the approved winter outfit shown in <Picture 2>, including the same jacket, trousers, boots, hat, and blue handwear. Preserve the same hair, hat shape, pom-pom, colors, and clothing proportions. His expression is alert and quietly curious as he notices the playground. He continues along the snowy path, then gently slows near the playground edge and looks toward the equipment. Keep this as one simple, physically plausible action sequence.

The camera tracks right alongside the boy at a gentle walking pace, with small amplitude at slow speed. Keep the camera slightly ahead of his path and facing him from a front three-quarter angle, so his face remains visible while the courtyard and playground move naturally through the background. The movement is smooth and stabilized, with no abrupt reframing; the playground becomes more prominent as he approaches it. Preserve the yard's actual layout from <Picture 3>, rather than redesigning or relocating its equipment. Warm winter sunlight falls naturally across the snow and buildings, with soft realistic shadows.

The result should feel like the next moment in the same short film: the same child, the same winter day and visual treatment, now arriving at the playground. No extra characters or unrelated activities.

overall_soundscape:
Quiet residential winter ambience: soft wind in the open courtyard, the boy's boots crunching and scuffing the snow, a faint rustle of his jacket, and very distant neighborhood sounds. No intelligible speech.

non_diegetic_music:
N/A. No background music for this clip.
```

**Proposed test controls:** Keep the existing generation settings and `ref_image_size=match` unchanged for this comparison. Change only the reference composition/order and the shot prompt. The gentle tracking move is intentionally restrained. Record the actual duration, sampler settings, image order, and whether the face remains stable during the move. If the face drifts more during tracking, compare a deliberate static version in a separate run rather than changing several variables at once.

### 9.3 Owner project test — third courtyard-to-entrance shot

**Test ID:** H3-R2V-OBS-003  
**Status:** Generated; owner-reported result. The raw video was not attached for independent inspection. Exact seed and generation settings were not recorded in this note.

**Active image order confirmed in the prompt discussion:**
1. Boy's face close-up — primary facial identity.
2. Boy full-body reference — body proportions and complete winter outfit.
3. Snowy courtyard/playground — outdoor environment.
4. Apartment entrance — specific doorway appearance and layout.

**Shot intent:** The boy continues through the snowy courtyard toward the apartment entrance. The prompt used a front three-quarter tracking approach and requested facial movement during the run.

**Owner-reported result:**
- The entrance and door appeared too small relative to the boy.
- The boy's face remained static; blinking, breathing, and facial movement were not visibly apparent despite being requested.

**Interpretation and next test:**
- A location reference alone did not ensure believable relative scale. The owner confirms the camera movement was good; preserve it. For the next entrance shot, explicitly set a full-size residential door-to-child proportion and keep both at comparable depth. Do not change the camera move unless a new result demonstrates that perspective is the actual cause.
- Generic facial-animation wording did not produce visible movement in this wide/action shot. Do not repeat the same wording. Reserve an expressive beat for a medium or close shot, with one timed sequence of observable actions (gaze shift, clear blink, lips parting/closing with breath, and a small change in expression).
- Treat these as proposed corrections, not validated solutions. Compare the next result before updating the evidence status.

### 9.3.1 Owner project test — apartment hallway undressing shot

**Test ID:** H3-R2V-OBS-010  
**Status:** Generated; owner-reported result. The raw video was not attached for independent inspection. Exact seed and generation settings were not recorded.  
**Original storyboard duration:** 4 seconds. After reviewing the overloaded action sequence, the owner explicitly requested a 6-second duration for the next retry. Use 6 seconds for the next test; this is an owner-approved revision, not an assistant-initiated change.

**Active reference order from the shot plan:**
1. Boy's face close-up — identity.
2. Boy full-body in winter clothing — starting appearance and proportions.
3. Boy without winter outerwear — exact indoor outfit / target appearance after removing outerwear.
4. Actual apartment hallway — exact location, layout, and interior.

**Owner-reported result:**
- The mittens/gloves were removed in an implausible way.
- The boot action was reversed: instead of taking the boots off, the boy appeared to be preparing to put them on.
- The jacket was thrown toward / onto the wall hook rather than being deliberately hung on it.
- The overall action did not communicate urgency or that the boy was in a hurry.
- The mouth remained in one static position.



**Next controlled retry (owner-requested, not yet generated):**
- Set the clip duration to exactly **6 seconds**.
- Keep the same four references and their order.
- Use one continuous, full-body shot with the face, hands, and boots all within frame.
- Simplify and physically order the actions: remove hat and set it on an existing visible hallway surface; remove each mitten by gripping its cuff with the opposite hand and pulling the hand out, then set both mittens beside the hat; unzip/open the jacket, slide one arm and then the other out, then guide its collar loop fully onto the existing wall hook and release only after it is seated; finally crouch and pull each foot backward out of its boot, leaving both boots on the floor. Do not invent new furniture or storage; use only a surface and hook already visible in the hallway reference.
- Make the reverse direction of boot removal explicit: feet move out of boots; never lift a foot toward a boot or insert a foot into it.
- Show urgency with brisk continuous movements and no idle pauses, but keep the hand-object interactions legible rather than frantic.
- Include a visible, restrained breath cycle (lips part, jaw shifts, lips close) and a quick gaze shift while he is catching his breath; no dialogue.
- Treat this as a testable prompt hypothesis. If the model still reverses the boot action or fails the jacket hook interaction, split the actions into separate clips rather than adding more adjectives.

**Interpretation — observed failure, not a proven model limitation:**
- The clip asks for several distinct clothing-removal actions and object interactions inside a fixed four-second window. The generated action lost correct object/action direction and physical hand mechanics.
- Generic wording such as “remove the mittens” or “take off the boots” is insufficient for this test. Any future prompt must state the physical sequence and direction explicitly: grip the mitten cuff and pull it away from the hand over the fingers; for a boot, release/pull the foot out of the boot rather than inserting the foot; for the jacket, hold it by the collar or hanger loop, bring it to the wall hook, and lower the loop fully over the hook. Do not throw or toss the jacket.
- Do not ask H3 to perform every clothing action at once. Preserve the four-second duration and simplify the visible action sequence. If boots cannot be removed clearly within the shot, do not animate a vague or reversed boot action; leave them untouched in this clip and handle their removal in a separate beat/cut only if the owner approves a storyboard adjustment.
- Communicate haste through a continuous brisk pace, quick purposeful movements, minimal pauses, and immediate transitions between actions — not through frantic flailing or teleporting objects.
- Generic “natural facial movement” wording again failed to produce visible mouth motion. When the face is visible, specify one restrained, observable breath cycle: lips briefly part on an inhale/exhale, jaw shifts slightly, then lips settle; add a quick gaze shift or blink if framing allows. Do not invent speech or exaggerated mouthing.
- These are corrective hypotheses for the next prompt, not validated solutions. Do not claim that stronger wording guarantees the model will obey. Prefer simplifying the action or splitting it over repeating an overloaded prompt with more adjectives.

### 9.3.2 Owner project result — completed winter short film and final assembly

**Status:** Completed and published; owner-reported result, 2026-12-30. The owner said the final video turned out very well and had passed 1,000 Instagram views. This is a release/audience milestone reported by the owner, not a controlled H3 quality benchmark and not an independent review of the raw generations.

**New prompting observations from the completed production:**

- In SH12, the prompt language describing a cut, comparing the new angle with the previous one, and narrating that the camera had moved closer coincided with H3 rendering a side/profile view followed by a frontal view inside one clip. The exact cause has not been isolated. Add and follow the one-clip/one-shot rule in Section 5.6b.
- Previous-frame references sometimes influenced the next clip's opening composition even when the owner intended to use them only for spatial continuity. If a previous frame is recreated as the first frame, remove that image reference and carry the continuity map in text.
- The father and boy voices remained somewhat metallic/default-sounding despite revised prompt wording. The owner decided to continue with prompt-only voice guidance for this film and postpone external audio-reference experiments to future projects. Do not mark the voice issue as solved.
- For the final shot, the owner wants every clip to finish its action/dialogue before the end, then hold a settled final image. Section 5.6d records this as a standing prompt requirement.

**Final assembly issue and resolution:**

The output clips had different frame dimensions, which caused ConcatenateVideo / SaveVideo to fail. The owner normalized clips to a shared 864×1568 canvas, preserving each segment's audio and FPS through Get Video Components, ImageScale, and Create Video before concatenation. The final video assembled successfully. See Section 7.5 for the exact local graph sequence.

**Evidence boundary:** Record this as one completed owner project with successful assembly and publication. Do not treat the Instagram view count as proof of model reproducibility, a runtime benchmark, or evidence that every individual prompt rule was independently validated.

## 9.4 Evidence rule

Official prompt examples and Comfy-Org template suggestions are not owner tests. A successful single generation is **Observed**, not automatically **Validated**. Promote a pattern to Validated only after multiple controlled runs within a stated scope.

## 10. Instructions to the AI assistant using this file

When this file is supplied:

1. Read the full document before writing any MiniMax H3 R2V prompt.
2. Confirm that the active task is H3-Base-Ref2VA / R2V, not FL2VA/I2V/T2V.
3. Select the smallest useful active reference set for this exact shot; do not preload the whole project asset inventory by default.
4. Re-number the currently connected images from `<Picture 1>` in their actual ComfyUI order for every clip. Any add/remove/reorder operation requires updating all labels and tags in the prompt.
5. Follow the six-section R2V structure in the documented order.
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

| 2026-12-30 | MiniMax H3 Base Ref2VA / R2V | Corrected the shot-structure guidance: one-shot is only one possible clip structure; multi-shot clips are explicitly supported and should use separate [Shot N] sections with increasing cut timestamps, per-shot camera/framing, and action continuity. | Owner correction; official six-section R2V shot-format already documented in this file |


| Date | Model/version | Change | Evidence/source |
|---|---|---|---|
| 2026-12-24 | MiniMax H3 Base Ref2VA / R2V | Initial research draft created: official R2V six-section format, reference roles and ordering, supported input limits, output specs, ComfyUI workflow notes, parameter guidance, and planned owner test H3-R2V-OBS-001. No owner generation result recorded yet. | MiniMax H3 README and full-reference prompt guide; Comfy-Org MiniMax H3 native and prompt-guide documentation |
| 2026-12-25 | MiniMax H3 Base Ref2VA / R2V | Added an owner-reported note that facial identity was somewhat better than the prior attempt but still drifted slightly; clarified multi-image subject definitions; added a separate face + full-body + location reference plan; recorded the owner's preference for purposeful camera movement and prepared H3-R2V-OBS-002 as an untested courtyard shot candidate. | Owner report; current MiniMax Full-Reference guide; official camera-motion guide |
| 2026-12-25 | MiniMax H3 Base Ref2VA / R2V | Added owner-reported H3-R2V-OBS-003: apartment entrance/door rendered too small relative to the boy, and face remained static despite explicit motion wording. Added corrective test guidance for real-world doorway scale, perspective, and readable close-framed facial actions; changes remain hypotheses pending another generation. | Owner report; current MiniMax R2V prompt guide; external framing guidance |
| 2026-12-25 | MiniMax H3 Base Ref2VA / R2V | Clarified the H3-R2V-OBS-003 diagnosis: owner confirms the camera movement was good and should remain unchanged. The corrective test should target doorway-to-child scale and visible facial animation, not alter the accepted camera move. | Owner clarification |
| 2026-12-25 | MiniMax H3 Base Ref2VA / R2V | Strengthened facial-animation guidance: when the face is visible, require observable mouth/jaw/lip and cheek movement as well as eye motion; distinguish breathing-related facial motion from invented dialogue. | Owner instruction after observing static facial animation |
| 2026-12-25 | MiniMax H3 Base Ref2VA / R2V | Added explicit shot-to-shot action-state continuity: do not repeat actions already completed in the preceding clip; begin the next clip from the established end state (e.g. after the intercom press, show waiting rather than pressing again). | Owner correction during winter-story storyboard prompting |
| 2026-12-25 | MiniMax H3 Base Ref2VA / R2V | Added spatial-orientation guidance for the intercom waiting close-up: place the door/intercom in front of the boy near the camera; camera looks outward toward the courtyard; snowy courtyard, not the entrance door, is behind the boy. Treat entrance photo as a design/spatial reference, not a background plate. | Owner-reported background-direction error in generated shot |
| 2026-12-25 | MiniMax H3 Base Ref2VA / R2V | Clarified the intercom waiting close-up angle: explicitly use a gentle elevated high-angle camera above the boy, tilted downward (approx. 15–25° as a starting description), with the top of the hat and shoulders visible; do not use eye-level straight-on framing. Vague “slightly above eye level” wording previously produced a level frontal result. | Owner correction after reviewing generated shot |
| 2026-12-25 | MiniMax H3 Base Ref2VA / R2V | Added sound-design rule for intercom waiting shots: use a prominent repeating multi-pulse/two-tone residential entryphone call signal for the full shot, clearly louder than courtyard ambience; avoid a single generic beep or phone notification sound. | Owner feedback that previous generated signal sounded like a generic beep and was too quiet/short |
| 2026-12-25 | MiniMax H3 Base Ref2VA / R2V | Added door-entry continuity rule: intercom only releases the electric latch; boy must visibly operate the handle and physically push/pull the door open; add a distinct electromechanical release buzz and latch click; after crossing the threshold he continues facing inward without turning back toward camera or courtyard. | Owner-reported self-opening door and unwanted turn in the generated entrance shot |
| 2026-12-25 | MiniMax H3 Base Ref2VA / R2V | Clarified that the apartment entrance door must swing outward from the building toward the courtyard/boy; the boy stands outside and pulls the free-edge handle toward himself. Strengthened the mandatory, foreground electromechanical unlock buzz plus mechanical latch click, separate from the intercom call tone. | Owner correction: no audible unlock sound and door must open outward |
| 2026-12-25 | MiniMax H3 Base Ref2VA / R2V | Corrected door-swing wording after a repeat failure: avoid the ambiguous word “outward” alone; explicitly require the door leaf/free edge to move toward the boy's body and exterior camera, never recede into the hallway. Added brisk real-time sequencing with no pauses or slow motion: unlock buzz/click, immediate handle grip, decisive pull, two quick steps inside. | Owner report: door still swung away from boy and all actions were too slow |
| 2026-12-25 | MiniMax H3 Base Ref2VA / R2V | Recorded repeated failure of text-only door-swing direction: despite explicit toward-boy/toward-camera wording, the door continued to swing away. Added a stop-rule against repeating stronger synonyms; next controlled test should use a visual reference of the same door already ajar toward the exterior, or split the handle and door-motion action into separate reference-controlled shots. | Owner repeated result after another generation |
| 2026-12-25 | MiniMax H3 Base Ref2VA / R2V | Added a concrete visual-reference test plan for the winter entrance shot: face crop, full-body boy, and edited same-entrance photo with the door already in the desired open foreground position; omit the conflicting closed-door image; treat the edited door photo as an end-state/composition reference, not an exact first frame. | Owner-provided corrected Qwen Image Edit result and approved composition |
| 2026-12-25 | MiniMax H3 Base Ref2VA / R2V | Fixed owner-specified duration for the apartment entrance shot at 3 seconds; added rule not to alter established storyboard durations without asking. | Owner correction after assistant incorrectly changed the shot to 4 seconds |
| 2026-12-25 | MiniMax H3 Base Ref2VA / R2V | Corrected the entrance-shot reference manifest: connect both the original closed-door photo (Picture 3, initial state/design) and the edited open-door photo (Picture 4, target end state) of the same entrance; preserve the 3-second duration and explicitly animate one door's transition between the two states. | Owner clarification that both closed and edited-open images are now available |
| 2026-12-25 | MiniMax H3 Base Ref2VA / R2V | Added owner-specific stairwell prompt strategy: use Picture 3 only for style/material/lighting, not exact architecture or spatial layout. Define two consecutive upward flights in text, a 0.5-second landing crossing with camera transition, strict upward movement with no descent or invented extra staircase, and preserve the successful first-flight opening. | Owner feedback after H3 copied the stairwell reference layout, invented impossible stairs and made the boy run downward |
| 2026-12-25 | MiniMax H3 Base Ref2VA / R2V | Revised stairwell reference strategy after the owner tested the style-only label and H3 still copied the reference geometry, invented an impossible continuation, and sent the boy downward before reversing. For future stairwell route generation, omit the full stairwell photo entirely; use only boy face/full-body refs, or a spatially neutral material crop with no stairs/landings/doorways/perspective. Owner plans to salvage the clip by trimming to the ascending segment. | Owner-reported result from the 8-second two-flight attempt |
| 2026-12-27 | MiniMax H3 Base Ref2VA / R2V | Added apartment-hallway undressing reference plan: use the actual hallway photo as a location reference and the boy-without-winter-outerwear image as the underlying indoor wardrobe/target-state reference, alongside face and winter full-body refs. Preserve the 4-second storyboard duration unless changed; avoid instant wardrobe swaps and only include boot removal if it fits. | Owner clarification that both hallway and indoor-boy references exist |
| 2026-12-25 | MiniMax H3 Base Ref2VA / R2V | Added explicit door-handle/hinge geometry: preserve the entrance reference orientation without mirroring; place the handle at the free/latch edge opposite the hinges; have the boy grip that handle before the door rotates around the fixed hinge axis, with swing direction consistent with the exterior viewpoint. | Owner-reported handle placed on the wrong side relative to the door swing |
| 2026-12-30 | MiniMax H3 Base Ref2VA / R2V | Recorded completion of the winter short film and successful mixed-resolution video assembly; added one-clip/one-shot, cross-clip spatial continuity, humanized voice prompting, and stable final-hold rules. Added the one-run learned two-pass latent-upscale note and local resolution-normalization workflow. Voice quality remains imperfect; external audio-reference testing is deferred to future projects. | Owner-reported completed production, generation review, ComfyUI assembly result, and voice feedback; observations are not general model guarantees |
