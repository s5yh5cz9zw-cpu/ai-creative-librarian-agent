# VS-001 — PHOTOREALISM

> **Status:** Research handoff / first card draft. Not yet approved as the final library card.  
> **Category:** Visual Styles (VS)  
> **Intended media:** Still image and video  
> **Research checked:** 2026-12-24

## 1. Scope and working definition

For AI Creative Library, **Photorealism** means a visual rendering approach in which the result is perceived as a plausible photograph or live-action camera capture of the requested subject and scene.

The effect does not come from detail density alone. It comes from the coherence of several photographic systems working together: spatial perspective, lens and focus behavior, lighting and exposure, material response, color, and the amount and placement of visible detail. A photograph can be soft, grainy, imperfect, brightly lit, low-contrast, or highly controlled and still be photorealistic if those properties make sense for the depicted capture.

**Terminology boundary:** in art history, *Photorealism* also names a late-1960s/1970s movement in painting and sculpture that used photographs as source material. That historical movement is not the scope of this AI visual-style entry. This card uses the term for photographic-looking image/video rendering. If the library later needs the art-historical movement, it should receive a separate entry or a clearly distinguished sub-entry.

Photorealism does **not** prescribe a default subject, person, age, body, skin or hair color, clothing, object, location, time of day, palette, composition, camera angle, or story. Those come from the user's brief and references.

## 2. What makes the style recognizable

### 2.1 Camera-plausible space and perspective

- Objects and people occupy a coherent three-dimensional space.
- Relative size, distance, overlap, horizon, verticals, and perspective remain plausible for the stated viewpoint.
- Lens perspective and focal-length character should support the requested camera distance and framing. A wide-angle view can emphasize spatial depth; a longer focal length can compress the apparent distance between foreground and background. Do not use lens language as decoration or specify a focal length unless it helps clarify the image.
- Avoid inconsistent scale, warped geometry, or perspective that changes without a reason.

**Prompt implication:** describe the shot size, viewpoint, camera distance, and perspective when they materially affect the result. Add lens character only when it helps establish the intended photographic viewpoint.

**Evidence:** Canon's lens guide explains how focal length changes the appearance of perspective and the foreground/background relationship. Research-backed.

### 2.2 Focus and depth of field

- Sharpness is organized around a plausible focus plane rather than applied equally to every surface.
- Focus falls off gradually with distance; transitions from sharp to soft are not necessarily abrupt.
- Background blur and bokeh are optional photographic choices, not mandatory signs of realism.
- Depth of field depends on several linked conditions, including aperture, focal length, focus distance, shooting distance, and the distance between subject and background.

**Prompt implication:** specify what should be in focus and whether the scene needs shallow or deep depth of field. Use shallow focus only when appropriate to the shot and subject-background separation. Do not ask for maximum blur in every image.

**Evidence:** Canon and Cambridge in Colour explain the factors that determine depth of field; Nikon describes shallow and deep depth of field as deliberate choices in video. Research-backed.

### 2.3 Lighting, exposure, and tonal structure

- Light has a coherent direction, size/softness, intensity, and falloff across the scene.
- Highlights, midtones, and shadows respond to the same lighting environment.
- Cast shadows, contact shadows, reflections, and translucent effects should agree with the position and character of the light.
- Exposure preserves useful detail in important bright and dark areas unless clipping or silhouette is part of the brief.
- White balance and color temperature should be plausible for the described light sources; the style itself does not impose a warm, cool, neutral, or desaturated palette.

**Prompt implication:** describe the existing or intended light by its observable behavior. Keep the same light logic across related shots. Do not add a dramatic rim light, glossy highlight, or colored reflection unless the scene supports it.

**Evidence:** specialist photography and editing guidance identifies exposure, contrast, highlights, shadows, and white balance as foundational adjustments; over-processing can remove detail and make skin or other surfaces look artificial. Research-backed.

### 2.4 Material and surface response

When a material is present, it should read as that material through its visible surface and light response:

- fabric: weave or knit scale where visible, thickness, folds, tension, and sheen appropriate to the fabric;
- skin: natural tonal and surface variation without uniform smoothing or exaggerated pore emphasis;
- hair/fur: coherent strand or clump structure, direction, volume, and response to light;
- metal: reflections and highlights consistent with its finish and surrounding environment;
- glass/liquid: plausible transparency, refraction, reflections, edge highlights, and interaction with the background;
- wood, stone, paper, plastic, and other surfaces: distinct texture scale and reflectance rather than one generic glossy surface.

These are conditional dimensions. Include only the materials actually present in the user's subject or references. Do not require skin, cloth, glass, or any other material in every prompt.

**Prompt implication:** name the material and describe only the surface properties that distinguish it in the current scene. Avoid relying on generic words such as “realistic,” “premium,” or “natural” to create material detail.

**Evidence status:** practical prompt-writing synthesis based on photographic surface observation; requires further example-based validation in the library's image/video tests.

### 2.5 Detail and texture

- Detail is selective and appropriate to subject scale, lens, focus, lighting, and output framing.
- Fine texture should be visible where the image has enough resolution and focus to show it; it should not be uniformly stamped over the whole image.
- Microtexture should not become random noise, sharpening halos, artificial skin pores, or repetitive surface patterns.
- A clean digital photograph does not need visible grain, dust, scratches, chromatic aberration, or lens flare.

**Prompt implication:** state which surfaces need readable detail and how it should behave. Do not use “8K,” “ultra-detailed,” or “sharp everywhere” as substitutes for photographic logic.

**Evidence status:** partly supported by photography optics and specialist retouching guidance; the specific AI failure patterns remain hypotheses until tested systematically.

### 2.6 Color and image processing

- Color should remain plausible for the light sources, materials, camera exposure, and scene.
- Saturation, contrast, and white balance may be restrained or stylized according to the brief; Photorealism does not require one fixed grade.
- Skin, neutrals, and materials should not shift arbitrarily from shot to shot.
- Retouching or grading should not erase the surface information needed to recognize the material.

**Prompt implication:** specify a color grade only when the brief calls for one. Otherwise, describe the desired color relationships in relation to the scene and light. Avoid aggressive saturation, crushed shadows, clipped whites, and global smoothing unless explicitly requested.

**Evidence:** Adobe's photo-editing guidance recommends restraint and notes that excessive saturation, contrast that removes highlight/shadow detail, and plastic-looking skin can make edits appear processed. Research-backed, specialist guidance.

### 2.7 Photographic artifacts and imperfections

Noise, grain, motion blur, lens flare, distortion, vignetting, dust, scratches, and chromatic aberration are **conditional capture characteristics**, not mandatory ingredients.

Use them only when the requested camera, capture conditions, medium, or creative direction supports them. Do not add a vintage-film treatment just because the user asked for Photorealism.

**Prompt implication:** specify an artifact only when it has a clear role. Prefer a clean, plausible capture over a checklist of “imperfections.”

**Evidence status:** prompt-writing guidance synthesized from photographic principles; exact AI response should be tested.

## 3. What Photorealism is not

- **Not “maximum detail.”** High-frequency detail without coherent optics, light, and materials can make an image look synthetic.
- **Not mandatory shallow depth of field.** Real photographs may use deep focus.
- **Not automatically cinematic.** Cinematic framing, dramatic lighting, lens flares, teal-orange grading, and film grain are optional creative treatments, not the definition of Photorealism.
- **Not automatically hyperrealism.** Hyperreal appearance may intentionally exaggerate detail or presence beyond ordinary photographic plausibility.
- **Not a fixed color palette or lighting setup.** The style adapts to the user's subject, environment, and direction.
- **Not the historical Photorealism painting movement.** That is a separate art-historical use of the term.

## 4. AI guidance: how to write prompts in this visual language

The assistant must first preserve the user's actual brief. The style card changes **how the requested content is rendered**, not what the image depicts.

### 4.1 Prompt-building sequence

1. **Start with the user's subject and scene.** Do not invent a person, product, outfit, setting, prop, or action.
2. **Choose the relevant photographic viewpoint.** Define framing, camera height/distance, perspective, and lens character only as needed.
3. **Set focus behavior.** Identify the focal subject or plane and choose shallow or deep depth of field only when it suits the shot.
4. **Describe coherent light.** Specify the source/direction/softness or observable light behavior, then ensure shadows, reflections, and exposure agree.
5. **Describe material-specific surfaces.** Include only the materials present and the properties that matter in this image.
6. **Control color and detail.** Preserve plausible tonal relationships; avoid blanket sharpness, excessive smoothing, or decorative artifacts.
7. **For a sequence or video, maintain continuity.** Keep subject appearance, material response, light direction, color treatment, and photographic logic consistent across related shots unless the story intentionally changes them.

This is a flexible checklist, not a fixed prompt grammar. A simple image may need only two or three of these dimensions. A complex scene may need more.

### 4.2 Adaptation by subject

- **Portrait/person:** preserve the supplied identity and requested appearance; describe skin, hair, and clothing only as relevant; make focus and light believable for the chosen shot.
- **Fashion:** describe garment construction and material response as well as silhouette; keep the fabric's behavior consistent with its material, fit, and movement.
- **Product/still life:** protect product geometry and markings; describe finish, reflections, contact with the surface, and shadow behavior.
- **Architecture/interior:** prioritize perspective, scale, verticals, surface materials, windows/reflections, and coherent natural or artificial light.
- **Landscape/nature:** describe atmospheric depth, scale, focus, weather, and the way light interacts with surfaces; do not force portrait-style bokeh.
- **Video/live action:** retain the same photographic treatment over time; describe movement and camera behavior in a way that remains physically plausible. Temporal structure and motion controls belong to the separate video-model instruction.

### 4.3 Wording principles

Prefer observable wording over aesthetic labels. Instead of stacking “photorealistic, ultra-realistic, 8K, masterpiece,” explain the camera viewpoint, focus, light behavior, material, and tonal result that matter.

Do not turn camera metadata into a magic recipe. A lens or aperture specification should be coherent with the shot and should not conflict with the camera distance, focus, or framing.

Do not add generic “imperfections” automatically. Do not require pores, wrinkles, freckles, sweat, grain, dust, lens flare, or blur unless the subject and brief call for them.

Do not over-describe unchanged parts of a referenced subject. The target model's own instruction file governs its exact prompt syntax, reference handling, and parameter choices.

## 5. Video-specific application of the style

This section describes how the still-image style transfers to video; it does not prescribe a video model's prompt syntax.

- Establish a photographic capture character for the project and apply it consistently to all shots.
- Give every shot a reason for its shot size, viewpoint, focus behavior, and camera movement.
- Keep exposure, white balance, light direction, contrast, and material response coherent between shots in the same scene.
- Motion blur should correspond to the visible movement and capture character; do not blur every moving object indiscriminately.
- Subject movement, object interaction, gravity, contact, and reflections should remain physically plausible. These are temporal/physical-continuity requirements, not unique features of Photorealism.
- Allow deliberate changes in time, weather, location, or lighting only when the story motivates them. Show the transition rather than accidentally changing the scene.

For the first library video test, Photorealism will be applied to a multi-shot story. The style card remains independent from the story, characters, and locations; those belong to the creative brief and storyboard.

## 6. Common prompt errors and failure modes

| Error / symptom | Why it can weaken the result | Better direction |
|---|---|---|
| “Photorealistic, 8K, ultra-detailed” with no visual specifics | Gives no clear photographic setup or material behavior | Specify relevant viewpoint, light, focus, and material cues |
| Everything is equally sharp | Ignores focus plane and optical depth | State the important focus target and plausible depth of field |
| Strong bokeh in every shot | Adds a stylized look that may conflict with the scene | Use shallow focus only when motivated by shot and camera distance |
| Plastic or airbrushed skin | Surface treatment loses plausible texture and tonal variation | Keep detail subtle and consistent with the lighting and framing |
| Fabric looks like rubber or painted-on material | Material response and folds do not support the garment | Describe the actual textile and its construction/behavior when relevant |
| Highlights and shadows disagree | Lighting appears composited or synthetic | Keep one coherent light logic across subject, material, and setting |
| Random grain, flares, scratches, or lens distortion | Artifacts become decorative instead of capture-plausible | Add only when the requested capture medium supports them |
| Over-saturated color or crushed/clipped tones | Processing dominates the photographed subject | Keep tonal and color adjustments restrained unless requested |
| Arbitrary lens metadata | Technical labels can contradict composition or perspective | Specify camera behavior in visual terms; add lens values only when useful |

These are research-informed prompt cautions, not guaranteed model failure modes. Specific model effects must be recorded in the corresponding test log.

## 7. Research sources and evidence map

All sources checked on 2026-12-24.

| ID | Source | Evidence type / reliability | Supports |
|---|---|---|---|
| S1 | National Galleries of Scotland, “Photorealism” — https://www.nationalgalleries.org/art-and-artists/glossary-terms/photorealism | Institutional art-history reference / High | Historical movement distinction and photograph-based source practice |
| S2 | Sotheby's, “Photorealism” — https://www.sothebys.com/en/photorealism | Specialist art-history reference / High | Movement context and camera-like visual fidelity |
| S3 | Canon RF Lens World, “Depth of field” — https://files.canon-europe.com/files/webcontent/rf-lens-world/knowledge/depth-of-field/index.html | Manufacturer technical reference / High | Depth of field dependencies and gradual focus logic |
| S4 | Canon RF Lens World, “Perspective” — https://files.canon-europe.com/files/webcontent/rf-lens-world/knowledge/perspective/index.html | Manufacturer technical reference / High | Focal-length-dependent perspective appearance |
| S5 | Canon RF Lens World, “Aperture and shutter speed” — https://files.canon-europe.com/files/webcontent/rf-lens-world/knowledge/shutter/index.html | Manufacturer technical reference / High | Depth of field and motion portrayal |
| S6 | Nikon USA, “How to Use Aperture and ND Filters to Control the Depth-of-Field in Movies” — https://www.nikonusa.com/learn-and-explore/c/tips-and-techniques/how-to-use-aperture-and-nd-filters-to-control-the-depth-of-field-in-movies | Manufacturer cinematography reference / High | Shallow/deep focus as deliberate video choices |
| S7 | Adobe Express, “Editing tips for photos: How to enhance images without overediting” — https://www.adobe.com/express/learn/blog/photo-editing-tips | Specialist editing guidance / Medium | Exposure, contrast, highlights/shadows, white balance, restraint, avoiding plastic/overprocessed surfaces |

## 8. Uncertainties and open questions

1. The visual card's final structure has not yet been approved; this file is a research handoff, not a final JSON card.
2. The operational term “Photorealism” may be confused with the historical art movement. Confirm whether the library keeps this name with the scope note or later prefers “Photographic Realism.”
3. Material-specific prompt guidance is a practical synthesis and requires controlled image examples across skin, textiles, metal, glass, and organic surfaces.
4. The threshold between believable natural texture and AI-looking over-detail depends on subject, framing, resolution, and model; no universal numeric threshold is established here.
5. A photorealistic still may not remain photorealistic during animation; temporal consistency and believable motion must be tested separately with the video model.
6. Model-specific outcomes are not part of this style card. Qwen's T2I instruction governs still generation; MiniMax H3's instruction will govern video generation.

## 9. Suggested first validation project

**Purpose:** test whether the card's model-agnostic guidance can be applied across a coherent story and multiple shot sizes, then test whether the selected video model preserves the photographic language over time.

Proposed workflow:
1. Approve the style definition and boundaries.
2. Write a separate creative brief and short story; do not let the Photorealism card invent the story.
3. Build a storyboard with shot IDs, shot purpose, framing, visible action, continuity anchors, and keyframe descriptions.
4. Generate the required still frames in Qwen Image 2.1 T2I, applying VS-001 and the separate Qwen T2I instruction. Keep the same subject/scene references and visual anchors where needed.
5. Animate the selected frames as short clips in MiniMax H3. Choose between first-frame I2VA, first-and-last-frame FL2VA, or full-reference Ref2VA according to the actual input roles and shot design; do not mix the mode-specific prompt formats.
6. Assemble the clips, audio, and transitions in the editing application.
7. Evaluate still and video results separately: photographic plausibility, identity consistency, lighting/material continuity, motion coherence, temporal artifacts, and sound continuity.
8. Update the style card only with findings that are genuinely about Photorealism. Record model-specific behavior in the MiniMax H3 or Qwen model instruction files instead.

**Readiness recommendation:** Ready for owner review as the first working research draft. Not yet validated as a complete style card.

## 10. Change history

| Date | Change | Evidence |
|---|---|---|
| 2026-12-24 | Initial research handoff created for VS-001 Photorealism. Defined scope for AI photographic rendering, distinguished it from the historical art movement, mapped core photographic cues to specialist sources, and prepared a first multi-shot image/video validation workflow. | S1–S7 in Section 7 |
