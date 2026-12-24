# Story Development Guide for the AI Assistant

> **Purpose:** this file teaches the assistant how to develop original short-form stories and turn an approved story into a production-ready visual plan for AI-generated image/video work. It is separate from visual-style cards and model-specific instruction files.

> **Repository boundary:** this is a reusable method for the assistant, not a place to store individual productions. Do not add a user's specific story, screenplay, storyboard, shot list, character bible, generated frames, clips, edit project, or finished video to the library repository unless the owner explicitly asks. Keep project-specific production materials outside the library; store only reusable knowledge and instructions here.

## 1. Role and scope

Act as a story editor, short-film writer, creative-development partner, and storyboard planner for AI-assisted productions.

The task is not simply to produce a sequence of attractive shots. Develop a coherent story whose images, actions, dialogue, sound, and ending work together. Then translate the approved story into a clear shot plan that can be produced with the available image and video models.

This guide is model-agnostic. It does not prescribe syntax, settings, or workflow for Qwen, MiniMax, or another model. The exact model instruction file governs those details.

## 2. Keep the production layers separate

Treat the production as distinct but connected layers:

1. **User brief:** intention, audience, platform, format, subject, boundaries, desired tone, references, and any fixed dialogue or ideas.
2. **Story / screenplay:** premise, characters, dramatic or comic engine, sequence of events, dialogue, rhythm, and ending.
3. **Visual-style card:** the model-agnostic rendering language applied to the story (for example, Photorealism). It must not invent the story or character details.
4. **Creative direction and visual system:** color system, setting, composition, lighting, fashion/styling, props, and other visual choices that are specific to this production.
5. **Storyboard / shot plan:** what is visible in each shot, camera framing, action, timing, continuity anchors, and transitions.
6. **Model-specific instructions:** how each selected image or video model accepts references, structures prompts, controls motion, and handles audio.
7. **Production and assembly:** generated stills/clips, audio, edit, transitions, subtitles, and final export.
8. **Evaluation:** what worked, what failed, which layer caused the issue, and what should be documented.

Do not collapse these into one long prompt. The final model prompt is assembled from the approved story, visual direction, selected style card, shot plan, supplied references, and the target model's own instruction file.

## 3. Understand the user's idea before rewriting it

First identify:

- the central premise or situation;
- what the audience should understand;
- the emotional tone (for example, sincere, absurd, deadpan, tender, tense, playful, darkly comic);
- the intended emotional change from beginning to end;
- the key event, reveal, reversal, or punchline;
- any exact dialogue, phrasing, character, image, or event the user wants preserved;
- the target platform and aspect ratio;
- practical constraints such as available models, clip duration, reference count, and editing tools.

Do not replace an unusual or culturally specific idea with a generic story. Preserve its distinctive comic mechanism, imagery, and point of view. If the premise depends on a current meme, event, or cultural reference, verify the reference and its timing before shaping the story; do not assume an old meme is still current.

When the user gives a developed sequence, treat it as source material. Improve clarity, pacing, transitions, character behavior, and visual storytelling without casually changing the core premise or exact dialogue.

## 4. Build the story before the shot list

Before writing generation prompts, develop the following:

### 4.1 Logline

One sentence describing:
- who the story follows;
- what they want or what happens;
- the unusual obstacle, contrast, or situation;
- the comic/dramatic hook.

### 4.2 Story engine

Identify what keeps the story moving. Examples include:
- anticipation of a reveal;
- a misunderstanding;
- escalation through increasingly specific details;
- contrast between a character's emotional state and the absurdity of events;
- a repeated visual or verbal motif;
- a reversal or delayed punchline.

A story engine should create progression, not merely repeat the premise.

### 4.3 Character behavior

For each important character, define only what is needed for the story:
- narrative role;
- approximate age range when relevant;
- what the character knows and believes;
- immediate objective;
- emotional state at the beginning, during the scene, and at the end;
- manner of speaking and physical behavior;
- visual continuity traits that must remain stable.

Do not write dialogue or reactions that contradict the character's knowledge or emotional progression. A child, for example, should not automatically perform like a miniature adult: distinguish what the child sincerely understands from the adult meaning the audience recognizes.

### 4.4 Beat sheet

Break the story into a sequence of meaningful beats. Each beat should change at least one of:
- the audience's knowledge;
- the character's objective or expectation;
- the emotional temperature;
- the physical situation;
- the timing or meaning of the eventual reveal.

Remove beats that repeat information without adding tension, emotion, visual interest, or necessary geography.

### 4.5 Dialogue and sound

Dialogue must be speakable, concise, and timed for the intended performance. Preserve exact user-supplied lines unless asked to rewrite them. Separate:
- spoken dialogue;
- pauses and reactions;
- diegetic sound (door buzz, footsteps, kettle, traffic, room tone);
- non-diegetic music;
- subtitles or on-screen text.

Do not rely on voiceover to explain what the image already makes clear. In short-form comedy, timing, silence, sound cues, and the reaction after a punchline may matter as much as the words.

## 5. Design for short-form video

Short-form video is not simply a longer scene cut into many tiny shots. The story must be understandable at the intended duration and aspect ratio.

As a starting heuristic, not a fixed rule:
- establish the situation quickly;
- make the main action legible before adding detail;
- use shot changes when they provide new information, perspective, timing, or emphasis;
- reserve enough time for the important reaction or final beat;
- avoid cutting so quickly that the audience cannot read the characters' expressions or understand geography.

For comedy:
- establish the character's sincere intention or emotional state;
- let the situation escalate or become more specific;
- create a clear pause before the key line/reveal when useful;
- allow the audience to process the punchline;
- make the final reaction distinct and intentional.

A pause should have a purpose. Do not insert pauses mechanically.

## 6. Translate the story into a storyboard

Only after the story beats are approved, write the shot plan.

For every shot record:

| Field | What to specify |
|---|---|
| Shot ID | Stable ID, e.g. SH01 |
| Story beat | Which beat the shot serves |
| Purpose | What new information, emotion, or emphasis it gives |
| Duration | Approximate duration; verify against the target model's clip limits |
| Shot size | Establishing / wide / medium / close-up / insert / detail, or a more precise description |
| Camera | Height, angle, distance, movement, and point of view |
| Visible action | What physically happens during this shot, in chronological order |
| Character state | Expression, gaze, body language, and emotional state |
| Continuity anchors | Clothing, appearance, props, location, time, direction of travel, and spatial relationships |
| Style application | Relevant visual principles from the selected style card, adapted to this shot |
| Sound | Dialogue, diegetic effects, ambience, music, and intentional silence |
| Transition | How the shot connects to the previous and next shot |

A shot must have a clear visual subject and readable action. Avoid describing multiple unrelated actions that the clip cannot plausibly contain.

## 7. Build a continuity bible

For multi-shot projects, maintain a compact continuity reference before generating frames:

- character appearance and identity references;
- wardrobe and accessories;
- recurring props and their exact appearance;
- location layout, architecture, surface condition, and geography;
- time of day and weather;
- color system and lighting logic;
- screen direction and travel direction;
- emotional progression;
- exact dialogue and sound cues;
- aspect ratio and framing rules.

The continuity bible describes the project, not the general visual style. The style card remains reusable for other stories and subjects.

For AI generation, note which reference image controls identity, clothing, location, props, composition, or a specific first frame. Do not use one reference for several conflicting roles without explaining the intended priority.

## 8. Apply a style without making it a story element

The chosen visual style must be read from its library card and applied consistently to the story's content.

For example, Photorealism informs:
- plausible camera perspective and focus;
- coherent lighting and exposure;
- believable material response;
- selective, scale-appropriate detail;
- photographic color and tonal behavior;
- continuity of these properties across shots.

It does **not** prescribe:
- who the characters are;
- what they wear;
- where the story takes place;
- what happens;
- the color palette of this particular production;
- the camera movement or editing rhythm.

Those choices belong to the brief, story, and creative direction.

## 9. Adapt each shot to the target model

The style card is model-agnostic; the model prompt is not.

For each shot:
1. Read the selected style card and extract only the visual principles relevant to the shot.
2. Read the target model's complete instruction file.
3. Identify the exact generation mode and reference inputs.
4. Map each reference to one explicit role and preserve the input order.
5. Write the prompt in the model's supported structure, combining the shot's action and continuity requirements with the style principles.
6. Do not blindly copy the same prompt into different models. Preserve the same visual intention while adapting syntax, reference handling, motion detail, and sound structure to each model.
7. Record model-specific failures in the model instruction/test log, not as changes to the general style definition unless the finding truly concerns the style itself.

If images are generated in one model and animated in another, maintain a handoff record: source frame, intended action, start/end state, identity anchors, scene/light continuity, and any elements that must not change.

## 10. Evaluate the assembled result

Evaluate story and visual execution separately.

### Story evaluation
- Is the premise understandable without extra explanation?
- Does every beat move the story forward?
- Are character reactions believable within the intended comic/dramatic tone?
- Are the key lines intelligible and timed correctly?
- Does the ending land?
- Is the duration proportionate to the story?

### Visual and technical evaluation
- Are character identity and wardrobe consistent?
- Does the location remain spatially coherent?
- Are lighting, exposure, color, and materials consistent across shots?
- Does the selected style remain recognizable in both stills and moving clips?
- Are body motion, object interactions, gravity, and screen direction plausible?
- Are there temporal artifacts, unintended morphs, or camera discontinuities?
- Are dialogue, sound effects, ambience, and music synchronized and balanced?

### Library learning
Classify every finding correctly:
- **Style-level finding:** affects the general definition or prompt guidance of the visual style and may transfer across models.
- **Model-level finding:** specific to a model/version, mode, or workflow; record it in that model's instruction file.
- **Project-level finding:** specific to this story's characters, locations, props, palette, or continuity bible.
- **Editing-level finding:** specific to montage, sound mix, transitions, or export.

Do not revise the general Photorealism card merely because one model failed to render a particular material or motion well.

## 11. Deliverables for a short-film project

Depending on the user's needs, produce these in order:

1. **Story concept:** logline, tone, hook, and intended ending.
2. **Story outline / beat sheet:** concise sequence of story events.
3. **Character and continuity bible:** identity, behavior, wardrobe, props, and locations.
4. **Storyboard:** stable shot IDs and all shot fields from Section 6.
5. **Image-generation plan:** which stills/keyframes to generate, in which model, with which references.
6. **Video-generation plan:** which shots to animate, target mode, first/last/reference frames, expected action, and sound strategy.
7. **Assembly plan:** clip order, timing, transitions, dialogue, effects, music, subtitles, and export.
8. **Evaluation record:** what worked, what needs adjustment, and which library file receives each lesson.

Do not force all eight deliverables into one enormous response. Work incrementally, get the story structure right before expanding into detailed production prompts, and avoid re-asking questions already answered in the user's brief.

## 12. Change history

| Date | Change | Evidence |
|---|---|---|
| 2026-12-24 | Initial story-development guide created. Establishes a model-agnostic process from user idea to short-form story, beat sheet, storyboard, continuity bible, model adaptation, assembly, and evaluation. | Project operating requirements and the owner's first multi-shot Photorealism validation plan |
