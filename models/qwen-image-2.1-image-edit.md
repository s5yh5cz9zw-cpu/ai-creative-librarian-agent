# Qwen Image 2.1 — AI Working Instructions: Image Editing

> **Document status:** Research draft for image editing in the owner's local ComfyUI workflow. Official model and ComfyUI documentation checked on 2026-12-24. Three owner-run local edit tests are recorded as Observed; no general prompt rule or performance result is yet Validated. A fourth prompt candidate has been approved for testing but has not yet been generated. Read the complete file before writing an edit prompt or recommending settings.

## 0. File metadata

- **Model:** Qwen-Image-2.1 base/original checkpoint.
- **Exact model identifier:** `Qwen/Qwen-Image-2.1`.
- **Developer:** Qwen Team / QwenLM.
- **Model family:** Qwen Image 2.1.
- **Task covered here:** instruction-based image editing (image-to-image), including localized edits and multi-image reference composition.
- **Not covered:** Text-to-Image prompt preparation (see `models/qwen-image-2.1.md`); video generation; Turbo or Pro variants.
- **Visual generation component:** 7B-parameter, 32-layer single-stream Diffusion Transformer.
- **Text encoder:** Qwen3-VL 8B.
- **VAE:** 64-channel RGBA VAE with 16× spatial compression.
- **Owner environment snapshot:** Apple Silicon MacBook Pro M5 Max, 48 GB unified memory. Previously reported ComfyUI v0.49.0-57-g28a70744d and PyTorch 2.17.0.dev20261223; confirm current versions before treating this as a live environment record.
- **Owner's installed model files (confirmed in Terminal on 2026-12-24):**
  - `models/diffusion_models/qwen_image_2.1_bf16.safetensors`
  - `models/text_encoders/qwen3vl_8b_bf16.safetensors`
  - `models/vae/qwen_image_2.1_vae_bf16.safetensors`
  - `models/text_encoders/qwen3.5_9b_qwen_image_2.1_pe_i2i.int8_convrot.safetensors` (optional Image Edit Prompt Enhancer)
- **Research last checked:** 2026-12-24.
- **Documentation status:** research draft with three owner-observed local edit runs; controlled validation and performance measurements remain incomplete.

## 1. What this mode is for

Qwen-Image-2.1 uses the same base image model for text-to-image generation and instruction-based editing. In Image Edit, the model receives an existing image plus a natural-language instruction describing the requested transformation.

Officially documented editing uses include:
- changing an object, attribute, garment, background, or other part of an existing image;
- preserving the rest of the source image while applying a localized change;
- using one or more additional images as content references;
- combining subjects or elements from multiple images;
- editing transparent layers and extracting subjects;
- specifying target regions through circles, painted annotations, or separate masks at the model-capability level.

These are model-level capabilities. The exact controls available depend on the workflow and runtime. Do not assume that every editing method is exposed by every ComfyUI graph.

## 2. Official sources

All sources checked on 2026-12-24.

| Source | Publisher | URL | Supports |
|---|---|---|---|
| Qwen-Image-2.1 README | QwenLM | https://github.com/QwenLM/Qwen-Image-2.1/blob/main/README.md | Model architecture, image editing, multi-reference examples, RGBA, resolution, base inference defaults |
| Qwen-Image-2.1 model card | Qwen / Hugging Face | https://huggingface.co/Qwen/Qwen-Image-2.1 | Model identity, editing quick start, capability summary |
| Qwen-Image-2.1 release article | Qwen | https://qwen.ai/blog?id=qwen-image-2.1 | Release capabilities, local editing via circles, painted annotations, masks |
| Qwen-Image-2.1 in ComfyUI | Comfy-Org docs | https://docs.comfy.org/tutorials/image/qwen/qwen-image-2-1 | Current ComfyUI edit workflow, image slots, resolution, sampler, cache, PE controls |
| Official ComfyUI Image Edit workflow | Comfy-Org | https://github.com/Comfy-Org/workflow_templates/blob/main/templates/image_qwen_image_2_1_image_edit.json | Actual graph, subgraph inputs, default UI values, nodes, model dependencies |
| Comfy-Org model files | Comfy-Org / Hugging Face | https://huggingface.co/Comfy-Org/Qwen-Image-2.1 | ComfyUI-compatible checkpoint filenames and storage locations |
| PE-I2I model card | Qwen / Hugging Face | https://huggingface.co/Qwen/Qwen-Image-2.1-PE-I2I | Optional edit-specific prompt rewriter, output format |
| PE-I2I system prompt | Qwen / Hugging Face | https://huggingface.co/Qwen/Qwen-Image-2.1-PE-I2I/blob/main/system_prompt.txt | Exact behavior rules for the separate Prompt Enhancer, not the base image model |
| Prompt-rewrite repository guide | QwenLM | https://github.com/QwenLM/Qwen-Image-2.1/tree/main/prompt_rewrite | Separate T2I and edit prompt-rewriter design and runtime |

### Source interpretation

- QwenLM sources define model-level capabilities and the Diffusers example.
- Comfy-Org documentation and workflow JSON define the actual ComfyUI graph and its exposed controls.
- PE-I2I is a separate fine-tuned Qwen3.5-VL 9B prompt-rewriting model. Its system prompt is not the base Qwen-Image-2.1 prompt specification.
- The ComfyUI guide currently documents up to 16 slots in its Text Encode node, while the official Qwen model README states up to 10 reference images and the published Image Edit template wires 10 slots. Treat **10 images as the conservative documented workflow limit** until a higher count is tested in the owner's setup.

## 3. Task modes and capabilities

### 3.1 Single-image instruction editing

**Status: Official.**

The base model accepts a source image and a natural-language edit instruction. The official Diffusers example passes `prompt` and `image` to `QwenImage21Pipeline`.

For a constrained edit, the instruction should make clear:
1. the exact operation or attribute to change;
2. the target object or region;
3. what must remain unchanged;
4. any exact replacement value (color, wording, material, shape, object, etc.).

Do not turn a narrow edit into a full re-description of the image. Over-describing untouched content may unintentionally invite regeneration or drift.

### 3.2 Multi-image editing and reference composition

**Status: Official capability.**

The QwenLM README documents up to 10 reference images for multi-subject composition. The ComfyUI Text Encode Qwen Image 2.1 node supports image slots. The current Comfy-Org Image Edit template wires `image_1` through `image_10`.

In the ComfyUI template:
- `image_1` is the canvas / image being edited;
- `image_2` and subsequent images are additional content references;
- reference order is significant;
- the prompt identifies images with tags such as `<image1>`, `<image2>`, etc.

Example pattern:
```text
Keep the person and pose in <image1> unchanged. Transfer the light-blue denim shirt from <image2> onto the person. Preserve the person's facial identity, hair, body shape, pose, and all unrelated elements of <image1>.
```

This is a documented ComfyUI prompt pattern. It does not guarantee perfect semantic separation. The model may blend details from references; validate important identity, garment, and product transfers.

Never reorder, remove, or renumber references without updating every corresponding tag in the prompt.

### 3.3 Localized / region-guided editing

**Status: Official model capability; workflow-specific implementation.**

Qwen's release materials describe three region specification approaches:
- colored circles;
- painted annotations;
- separate masks.

The current Comfy-Org Image Edit template documents a specific practical method using the Mask Editor on the `LoadImage` node that supplies `image_1`:
1. right-click the source `LoadImage` node and open Mask Editor;
2. use Paint Pen to mark the target region;
3. save the marked image;
4. refer to the mark's color in the prompt, e.g. "change the jacket in the red area".

Important implementation detail: in this ComfyUI workflow, Paint Pen strokes are drawn onto the image's RGB layer, not stored as a separate mask. Saving writes the marked image back to the node; the visible annotation itself becomes part of the conditioning image. Keep the mark inside the intended edit region. If the mark color could be reproduced in the result, explicitly state the desired final color.

Do not describe this template's Paint Pen workflow as a true mask input. Separate-mask editing is an official model capability, but its exact local node path must be inspected and tested separately.

### 3.4 Transparent-layer editing and subject extraction

**Status: Official model capability.**

Qwen-Image-2.1 uses a four-channel RGBA VAE and the release materials describe editing transparent layers and extracting subjects. Actual alpha preservation depends on the workflow's decode and save path. The current Image Edit template saves PNG through SaveImageAdvanced; verify the output alpha channel before claiming transparent-layer editing works end-to-end in the owner's setup.

## 4. Input and reference handling

### 4.1 The canvas image

The first image is the edit target. It defines the initial composition and the content that should survive unless the user explicitly asks to change it.

When editing in place, the output generally follows the first image's aspect ratio. In the PE-I2I output contract this can be represented as `ratio_follow: "<image1>"`; this field belongs to the separate prompt-enhancer pipeline, not the base diffusion model's native prompt syntax.

### 4.2 Additional reference images

Assign each supplied image an explicit role:
- source/canvas to edit;
- person or identity source;
- garment or accessory source;
- product/object source;
- pose or composition source;
- environment/background source;
- style or lighting reference.

These are explanatory roles in the prompt, not native named slots beyond the ordered image inputs. Say exactly what is taken from each reference and what is not. If the role is ambiguous, ask a focused clarification before composing the prompt.

### 4.3 Image tags

For multiple-image ComfyUI editing, use the exact ordered tags `<image1>` through `<image10>` as applicable. Tag numbers refer to input order, not file names or visual similarity.

For one source image, the PE-I2I system prompt says not to use numbered tags and to refer to it naturally. This is a rule of the optional PE-I2I rewriter. The ComfyUI base-model example uses tags when multiple references are present. Do not treat PE's single-image wording as a special token requirement for the base model.

### 4.4 Reference limits and image preprocessing

- QwenLM model README: up to 10 reference images — **Official**.
- ComfyUI Text Encode node: up to 16 slots — **Comfy-Org documentation**.
- Published ComfyUI Image Edit template: first 10 slots wired — **Official workflow implementation**.
- Exact maximum dimensions, formats, and preprocessing limits for every runtime: not fully specified here; inspect the active workflow and runtime.
- Extra reference images may have different dimensions/aspect ratios from the canvas in the ComfyUI template. The output canvas follows `image_1`.

## 5. Prompt construction — most important section

### 5.1 Official base-model prompt format

The base Qwen-Image-2.1 documentation uses ordinary natural-language edit instructions. It does not define a rigid grammar, mandatory headings, universal word count, or required special tokens for single-image editing.

The ComfyUI multi-reference workflow uses explicit `<imageN>` tags to identify ordered images. Use them when multiple references are connected.

### 5.2 Core editing principle

**Change exactly what the user requested; preserve everything else that matters.**

For every edit, distinguish two sets:

- **Change:** the target object/attribute/region and the desired end state.
- **Preserve:** identity, composition, pose, camera perspective, other objects, product construction, markings, text, background, lighting, or rendering medium that must remain stable.

Preservation instructions should be selective and purposeful. Do not write an exhaustive visual inventory of the entire image when a short preservation clause is enough. Over-describing untouched details may encourage unnecessary regeneration.

**Architectural swing-direction edits — owner-observed correction (winter-story entrance):** When editing a hinged door from a straight-on exterior photograph, define left/right from the viewer's viewpoint looking at the source image, not from the subject's or interior's viewpoint. For this specific entrance, the handle is on the LEFT edge of the door leaf; the RIGHT vertical edge is fixed to the right jamb/wall and is the hinge axis. The LEFT/free/handle edge is the moving edge and must swing outward toward the viewer/courtyard, moving left-to-right across the doorway as it opens. Do not mirror the door or reverse the handle and hinge sides. A prompt that only says "open outward" may be ambiguous and has already produced the wrong swing direction in an owner test. State explicitly which edge is fixed, which edge moves, where the handle is, and the intended viewer-relative trajectory. If text-only editing continues to reverse the swing, use a second visual reference showing the same door already open in the intended direction, or mark the intended door-leaf area and swing space; do not keep repeating synonyms for "outward." This is a task-specific owner observation, not a general guarantee of architectural-edit behavior.

### 5.3 Recommended prompt structure for a localized edit

Use only the parts relevant to the request:

1. **Operation first:** replace, recolor, remove, add, restore, reshape, extend, relight, etc.
2. **Target identification:** identify the exact object, person, garment, region, or area. Use spatial location or a colored annotation when useful.
3. **Desired result:** specify the new color, material, shape, wording, object, surface, or other visible state.
4. **Reference mapping:** if additional images are used, say which feature comes from each `<imageN>`.
5. **Preservation clause:** name the high-value elements that must remain unchanged.
6. **Physical coherence:** when removing or moving something exposes a new area, briefly describe what should appear there if needed.
7. **Output framing:** specify outpainting or a canvas/aspect change only when requested.

### 5.4 Recommended prompt structure for a new composition based on references

When the user wants more than a local change—e.g. placing a person in a new scene, creating a photo shoot, poster, or composite—build the new composition deliberately:
- state the intended output and composition;
- identify the source of each subject/object via image tags;
- specify scene, layout, camera, lighting, and visual treatment;
- preserve identity-defining features from the correct reference;
- avoid importing unrelated details from the other references.

Do not use the restrained local-edit structure for a brief that explicitly asks for a newly designed composition.

### 5.5 Identity and preservation

**Identity is a high-priority invariant, not a feature to be re-described.**

When the person must remain the same, anchor identity to the source image itself. Prefer a concise instruction such as "Preserve the person's identity and face exactly as shown in the source image; the face is not an edit target." Do not automatically enumerate eye shape, eyelids, eye spacing, nose, lips, jawline, and other facial details when those features are supposed to remain untouched.

Why this matters: the official Qwen Image 2.1 PE-I2I system prompt explicitly says to point to the identity reference instead of describing facial features verbally; it warns that verbal descriptions can make the downstream model regenerate the face and degrade likeness. It also recommends naming preserved content by type/role rather than repainting its appearance in words. This is documented guidance for the separate PE-I2I prompt rewriter, **not a proven guarantee or mandatory syntax for the base diffusion model**. Apply it as a strong prompt-writing hypothesis for the base model and validate with controlled tests.

For ComfyUI multi-image editing, if identity preservation remains weak and additional memory/runtime cost is acceptable, a close-up crop taken from the same original source may be tested as an extra identity reference (for example, `image_2`), while `image_1` remains the edit canvas. State explicitly that the extra image is identity reference only and that the edit canvas supplies the pose, body, clothes, and scene. This is a proposed test, not an officially documented identity-lock feature. It may also introduce reference blending or cost more memory/time; do not assume it will improve likeness.

Preserve personal accessories and distinctive product markings when they matter to recognition. Do not alter the source medium (photo, illustration, anime, sketch, 3D render, painting) unless the user requests a style or medium change.

### 5.6 Text in images

When text must remain or be changed:
- quote exact wording character-for-character;
- preserve the requested script, capitalization, punctuation, and line breaks when specified;
- identify which text should change and which should remain;
- do not invent text that the user did not request.

The PE-I2I system prompt gives detailed language-selection rules for its own rewriting output. Do not automatically treat those as base-model guarantees. Exact Cyrillic and multilingual text preservation must be tested in the owner's workflow.

### 5.7 Language and wording

The base model's official README uses English examples but does not establish a universal requirement that all edit prompts be English. Russian prompt behavior and exact Cyrillic handling in the owner's ComfyUI workflow remain unverified. Test Russian and English on equivalent tasks before recommending a language preference.

### 5.8 Negative prompt

The Comfy-Org base Image Edit template uses CFG 1. Its documentation states that at CFG 1 ComfyUI skips the negative-conditioning pass, so a negative prompt has no effect. Put critical preservation and exclusion requirements in the positive edit instruction while using CFG 1. Raise CFG only as a deliberate experiment if negative conditioning is needed; do not silently assume the negative prompt is active.


### 5.9 Coupled full-subject edits: changing clothing and pose together

**Purpose:** use this prompt mode when the requested edit changes several connected properties of the same person (for example, outfit + body pose + head direction) while the person and the surrounding scene must remain recognizable.

This is not a simple localized edit. Do not apply the short localized-edit structure mechanically. The prompt must describe a coherent target image, because the model has to coordinate garment construction, body geometry, identity, camera framing, and scene lighting in one generation.

Build the instruction in this order, using only the blocks relevant to the task:

1. **Declare the source and scope.** State that the supplied image is the canvas and identify the person being edited. Say whether the result should remain the same photograph/scene or become a new composition.
2. **Lock identity separately from pose, but do not verbally redraw the face.** Use a concise source-anchored identity instruction. Do not list the eyes, eyelids, nose, lips, jawline, and other unchanged facial features as if describing a new face. If the task does not require changing the head angle or expression, explicitly leave the face/head presentation outside the requested change. If the head must turn, describe only the required head orientation and gaze while keeping identity anchored to the source. When identity is critical and one source image is insufficient, consider a separate crop of the same source as an additional identity reference only after accounting for the extra memory/runtime cost. This extra-reference approach is experimental.
3. **Describe the target pose as body geometry.** Work from torso orientation to limbs:
   - torso/chest and pelvis direction relative to the camera;
   - weight-bearing leg and the position/bend of the other leg;
   - each arm separately, including which hand is visible and where it rests;
   - head direction and gaze.
   Avoid vague labels such as "dynamic", "fashion pose", or "natural pose" without describing the visible body arrangement. Avoid contradictory arm instructions. When exact left/right placement matters, state the subject's left/right side explicitly and describe its visible location in the frame if helpful. A pose reference image is preferable when precision is essential.
4. **Specify the garment as a designed object, and use a visual material reference when texture is important.** Identify each garment piece and its construction: cut, neckline, sleeve length, hem, waistband, rise, length, fit, and color. Describe the material through observable properties: knit/weave structure, thickness, opacity, stretch, seam visibility, fold behavior, and sheen. Avoid relying on generic adjectives such as "natural", "realistic", "premium", or "smooth" to create textile detail. If the exact textile surface is important, a close-up fabric or garment reference may communicate the required knit and finish more reliably than accumulating material adjectives. In a multi-reference prompt, identify that image as a material-surface reference only, and state which properties must not transfer (for example, its garment cut, color, logo, or composition). This is an experimental use of the reference workflow, not a guarantee. Remember that each additional reference can increase edit cost.
5. **Lock camera and framing.** State whether camera viewpoint, subject scale, aspect ratio, full-body visibility, and crop must remain the same. If pose changes, do not imply that the original body silhouette must remain unchanged.
6. **Describe lighting in concise photographic language.** Inspect the source image and preserve the lighting that is actually present; do not invent a new light source or a more dramatic setup unless requested. For the changed surface, describe only the visible response that matters: soft highlights where the existing light reaches the material, gentle tonal variation across the fabric, natural shadows around folds and overlaps, and subtle environmental color reflected in shaded areas when the source scene supports it. Keep the wording compact and image-specific. Do not turn the lighting block into a technical inventory of every garment area, fold, or light transition. Excessive lighting instructions can make the result look over-designed or digitally polished instead of like the same photograph. A white garment should retain tonal detail and should not become one uniformly bright surface.
7. **Protect physical coherence.** Ask for anatomically plausible joints, hands, feet, limb connections, believable garment tension and folds, and consistent contact with the floor. Keep this concise and tied to the requested pose.

#### Prompt quality check before sending

- Can the desired final pose be visualized from the wording alone?
- Is each arm assigned one unambiguous position?
- Is the garment described by construction and surface behavior, not just color and category?
- If textile microstructure is a key requirement, would a material close-up reference be more reliable than more adjectives?
- Is identity anchored to the source image without a long verbal inventory of untouched facial features?
- If the head/face is not meant to change, have we avoided making it an unnecessary generation target?
- Is the lighting description grounded in the source photograph and concise?
- Does it describe the main visible effects on the changed material without micromanaging every fold or surface plane?
- Are any color reflections on the garment supported by the source environment?
- Are identity, pose, camera/framing, and background treated as separate constraints?
- Does every sentence support a visible result? Remove redundant inventories and generic quality adjectives.
- Are any preservation instructions contradictory to the requested pose or garment change?

For this task type, "preserve everything else" is usually too broad by itself. Name the high-value invariants (identity, body proportions, camera/framing, background, and lighting) while allowing the requested pose and clothing to change.

#### Baseline-testing rule

When evaluating a prompt, always run it against the original source image with the same model, workflow, and settings. Do not use the previous edited output as the next baseline: chained edits accumulate drift and make it impossible to tell whether a prompt-writing change improved the result. A previous output may be used for a separate refinement experiment, but it must be labelled as a chained-edit test, not as a baseline comparison.


## 6. Settings and parameters

The table below distinguishes the current ComfyUI template defaults from model-level recommendations. The owner has not yet validated these settings on the M5 Max.

| ComfyUI control | Template value / range | Meaning and evidence |
|---|---|---|
| `resolution` | Template: `0`; node range documented as 0–4096, step 32 | Controls edit canvas pixel budget. At 0, canvas follows `image_1` size, rounded to multiples of 32. Above 0, scales the aspect ratio of `image_1` to a total pixel budget (not width or height). Comfy-Org docs. |
| `custom_size` | Off | Off: use canvas derived from `image_1`. On: use Resolution Selector width/height. Keep custom dimensions close to the resized `image_1` size or the edit may shift. Comfy-Org docs. |
| `width` / `height` | Template: 1024 × 1024; only used with custom size | Explicit canvas dimensions via Resolution Selector. Must be kept close to the canvas/reference dimensions. |
| `steps` | Template: 25 | Comfy-Org template default. Qwen Diffusers base example uses 40 steps; Comfy-Org says published base pipeline uses about 40–50 Euler steps. Comfy-Org also reports simple localized edits may hold up at 4–8 steps, while whole-frame edits and stubborn details may need more. These are separate workflow guidance, not a universal rule. |
| `cfg` | Template: 1 | Official ComfyUI path. At 1, negative conditioning is skipped and negative prompt is unused. Comfy-Org docs report CFG 2 can follow dense prompts more closely but may over-sharpen edges; treat as an experiment. |
| `sampler` | `euler` | Template/default path; official Diffusers example uses the Qwen pipeline rather than exposing ComfyUI sampler selection. |
| `scheduler` | `simple` | Template default. |
| `negative_prompt` | Empty | No effect at CFG 1 in the documented ComfyUI workflow. |
| `seed` | Random/variable | Controls repeatability in the workflow; record it for comparisons. |
| Cache `device` | `auto` | Qwen Image 2.1 Cache node. Options: auto, gpu, cpu, off. Auto uses spare VRAM then RAM; cpu uses RAM; off recomputes prefix every step and is slower but useful for debugging. Experimental node per Comfy-Org. |
| Cache `dtype` | `default` | Options: default, int8, int4. Comfy-Org describes default as lossless; int8 halves cache size at about BF16 accuracy; int4 quarters it but roughly doubles per-step error. Experimental node. |
| `refine_prompt` | Off | Optional PE-I2I rewrite. When off, raw prompt goes directly to image model. PE branch is evaluated only when this switch is on; PE checkpoint is not required for a normal run with it off. |
| `thinking` | Off | PE-I2I reasoning mode. Only relevant when using Prompt Enhancer; official Comfy-Org guide says turn it on together with refine_prompt and raise max_length first. |
| `max_length` | Template: 4096; node supports up to 32768 | Token budget shared by PE reasoning and rewritten prompt. Comfy-Org warns that 4096 may be too small with thinking enabled and can yield an empty rewrite. PE-I2I model card/repo gives 24000 max_new_tokens for its standalone reference setup; do not assume the ComfyUI node setting maps one-to-one without testing. |

### 6.1 Resolution notes

- The model supports native 2K generation/editing at model level.
- In the ComfyUI Image Edit template, output size follows `image_1` by default.
- `resolution = 0` preserves each reference's native pixel size except rounding to a multiple of 32.
- A nonzero `resolution` is a total pixel budget. Example in Comfy-Org docs: a 3000×4000 source with resolution 1024 becomes approximately 896×1184.
- The cost of the edit is strongly affected by the pixel dimensions of the canvas and by the number/size of references.
- Targets well above the model's trained 2K size may reduce prompt adherence, according to Comfy-Org docs.
- On the owner's 48 GB unified-memory Mac, do not assume 2K or native-size editing will fit comfortably. Start with a modest canvas and measure memory/time.

### 6.2 Prompt Enhancer (PE-I2I)

This is a separate optional model, not part of the base image-editing checkpoint:
- Checkpoint: `Qwen/Qwen-Image-2.1-PE-I2I`, repackaged for ComfyUI as `qwen3.5_9b_qwen_image_2.1_pe_i2i.int8_convrot.safetensors`.
- Architecture: fine-tuned Qwen3.5-VL 9B.
- Input: raw edit instruction plus source image(s).
- Output: a more precise actionable editing instruction; standalone PE output also includes canvas-ratio fields `wh_ratio` and `ratio_follow`.
- The Image Edit PE is not interchangeable with the T2I PE.
- ComfyUI template: `refine_prompt` is off by default. When off, prompt passes through unchanged and the PE branch is not evaluated. When on, the enhancer rewrite is sent to the image model.
- PE system prompt includes detailed rules for image-grounded interpretation, attribute preservation, image-tag use, and aspect-ratio choice. These rules describe the rewriter's behavior, not mandatory base-model syntax.
- If PE is enabled, inspect the rewritten prompt using the subgraph's Preview Any node before relying on it. If reasoning is enabled, raise max_length to avoid truncating the reasoning block and getting an empty rewrite.
- Owner preference: Prompt Enhancer is optional; do not make it a required part of the standard prompt workflow.

## 7. Workflow and environment

### 7.1 Official ComfyUI graph

Workflow: `image_qwen_image_2_1_image_edit.json` from Comfy-Org workflow_templates.

Main visible nodes include:
- Qwen Image 2.1 subgraph (model, text encoder, VAE, sampling, cache, edit prompt);
- LoadImage for `image_1` (edit canvas);
- LoadImage for `image_2` (additional content reference in the published example);
- ImageCompare for before/after;
- SaveImageAdvanced for PNG output.

The subgraph accepts up to 10 image slots in this template. It contains:
- diffusion model loader;
- base Qwen3-VL text encoder;
- VAE loader;
- optional PE-I2I text encoder and TextGenerateV2 branch;
- Qwen Image 2.1 text encoding, sampling, cache, and decode components.

### 7.2 Owner's installed files and workflow compatibility

The official template's default model selectors request INT8 for the diffusion model and base text encoder, while the owner has BF16 versions. The VAE selector already matches the owner's installed VAE. The PE-I2I file has since been downloaded by the owner.

For the owner's local workflow, verify the selectors point to the exact installed filenames:
- diffusion model: `qwen_image_2.1_bf16.safetensors`;
- base text encoder: `qwen3vl_8b_bf16.safetensors`;
- VAE: `qwen_image_2.1_vae_bf16.safetensors`;
- PE-I2I: `qwen3.5_9b_qwen_image_2.1_pe_i2i.int8_convrot.safetensors`.

Do not assume the official template's INT8 defaults match the owner's BF16 setup. Do not replace one checkpoint with another precision or variant without changing the loader to the correct installed file.

### 7.3 Hardware and memory

The owner uses Apple Silicon M5 Max with 48 GB unified memory. BF16 model weights are large and share unified memory with the operating system, ComfyUI, intermediate tensors, references, and cache. No reliable measured Image Edit peak-memory figure is available yet. Do not claim that a given image size will fit until tested.

Start with:
- one source image;
- no extra references;
- a modest source image / canvas around 1 MP;
- template steps 25 and CFG 1;
- PE off for the first base-model test;
- record memory pressure, runtime, output size, and result.

Increase one variable at a time.


### 7.4 Apple Silicon performance investigation — documented options and owner test plan

**Owner hardware:** M5 Max, 48 GB unified memory. The current local baseline uses BF16 diffusion and BF16 base text encoder, plus the BF16 VAE. Prompt Enhancer is optional and should remain disabled during baseline performance tests.

#### Model-weight footprint

The owner's installed BF16 files were previously confirmed in Terminal as approximately:
- diffusion model: 13 GB;
- Qwen3-VL 8B text encoder: 16 GB;
- VAE: 644 MB.

The published Comfy-Org repository also provides lower-memory INT8 ConvRot variants:
- `qwen_image_2.1_int8_convrot.safetensors`: 7.26 GB;
- `qwen3vl_8b_int8_convrot.safetensors`: 9.35 GB.

Comfy-Org identifies these INT8 variants as the lower-memory versions used by the templates, and BF16 as full precision requiring more memory. Approximate checkpoint-file savings against the owner's reported BF16 files:
- INT8 text encoder instead of BF16: about 6–7 GB less on disk;
- INT8 diffusion instead of BF16: about 5–6 GB less on disk;
- both INT8: about 12 GB less combined checkpoint storage.

These are file-size comparisons, not guaranteed peak-RAM savings. Actual MPS allocations, temporary tensors, caches, model residency, macOS use, and swap must be measured.

#### Recommended order of investigation

Do not change several things at once. Preserve the current BF16 workflow as the reference and duplicate the workflow before experiments.

1. **First candidate: BF16 diffusion + INT8 text encoder + BF16 VAE.** This isolates text-encoder quantization while retaining the current diffusion precision. It is a reasonable speed/memory compromise to test on Apple Silicon. A community M6 Mac mini benchmark reported faster sampling with BF16 diffusion while retaining the INT8 text encoder than with the all-INT8 template, but this is anecdotal, from different hardware and software, and is not proof for the owner's M5 Max.
2. **Second candidate: INT8 diffusion + INT8 text encoder + BF16 VAE.** This is the official lower-memory template pairing. Test whether the ConvRot diffusion checkpoint runs correctly and whether it is faster or slower on this MPS setup; Comfy-Org's lower-memory designation does not promise faster Apple Silicon inference.
3. **Then evaluate cache storage precision.** The Qwen Image 2.1 Cache node's `dtype=int8` halves cache storage and is documented as being close to BF16 accuracy. `int4` quarters it but roughly doubles per-step error; do not begin with int4. Keep `device=auto` initially. `device=off` recomputes the prefix each step and is slower, so it is a debugging option, not a speed optimization.
4. **Only after memory is stable, test faster sampling.** The official Turbo Image Edit workflow uses a separate Turbo diffusion checkpoint and a fixed 8-step `ManualSigmas` schedule. The official Turbo LoRA route reuses the base checkpoint and is documented for 8 steps with the base `euler/simple` sampler/scheduler. Keep these as separate experiments; do not alter the Turbo schedule or assume the base and Turbo step settings are interchangeable.
5. **Do not reduce resolution blindly.** The recent test images are 896×1184 (about 1.06 MP), which is already near a 1 MP canvas. Confirm the actual Image Edit `resolution` and `custom_size` controls before changing them. Comfy-Org documents that canvas pixel count is a major driver of sampling cost and that `resolution=0` follows the first image's dimensions; a nonzero value is a total pixel budget.
6. **Keep the Prompt Enhancer off.** With `refine_prompt=false`, its branch is not evaluated and its separate text encoder is not required for the base edit run. Do not count the downloaded PE checkpoint as an active runtime load unless logs show it was loaded.

#### Fair comparison protocol

For every test, record:
- exact diffusion, text-encoder, and VAE filenames;
- ComfyUI commit/version and PyTorch version;
- MPS availability and any startup flags;
- source dimensions, effective output dimensions, `resolution`, and `custom_size`;
- `steps`, CFG, sampler, scheduler, seed, cache device and cache dtype;
- PE state;
- time to load models separately from sampling time;
- peak memory pressure, swap delta, ComfyUI process RSS, and MPS allocated/driver-allocated memory if available;
- output quality and any errors or fallback to CPU.

Use the same source, prompt, output dimensions, settings, and seed when comparing precision variants. Run one variant at a time and allow memory to settle between tests. A faster run that enters swap or produces unstable output is not an optimization.

**Evidence status:** model file sizes, template variant choices, resolution behavior, cache controls, and Turbo options are documented by Comfy-Org. The hybrid BF16-diffusion/INT8-text-encoder pairing is a candidate supported by a separate community benchmark, not yet tested by the owner. No M5 Max performance claim is validated yet.


## 8. Limitations and failure modes

| Symptom | Evidence / likely interpretation | Mitigation or next test |
|---|---|---|
| Unrequested parts of image change | Common editing risk; exact causes not yet validated in owner's setup | Make the change target explicit; add a concise preservation clause for high-value invariants; avoid re-describing untouched areas in excessive detail. |
| Requested change is too weak | Editing may be under-specified or too conservative; no owner test yet | State the desired end state clearly and unambiguously; do not weaken the requested change while writing preservation instructions. |
| Face/identity drifts during garment or scene edits | Model-level documentation claims identity preservation, not a guarantee | Point to the correct identity source image; explicitly preserve face/identity and accessories; test with one reference first. |
| Wrong reference contributes to the edit | Ordered image slots can be confused if numbering/order changes | Keep a reference manifest; identify each image role and use matching `<imageN>` tags. |
| Marked area is not followed | Annotation may be too broad, unclear, or its color may be misinterpreted | Keep mark within target area; name the mark color in the prompt; specify final desired color if necessary. |
| Output canvas unexpectedly changes or edit shifts | Canvas size/custom_size mismatch | Keep custom size off initially; inspect `image_1` dimensions and resolution setting. If custom size is on, keep canvas close to the resized source. |
| Slow generation / high memory | Large canvas and multiple large references increase cost | Check canvas pixel dimensions first; reduce resolution or reference count for diagnosis; inspect cache settings. |
| Negative prompt appears ignored | At CFG 1 negative conditioning is skipped in the documented ComfyUI workflow | Put critical exclusions in positive prompt or test a higher CFG deliberately. |
| PE rewrite is blank | Comfy-Org docs warn that reasoning may consume the 4096-token budget and leave no room for a closing reasoning block / rewritten prompt | Keep PE off unless needed; if on with thinking, increase max_length toward PE-I2I's documented 24000 token budget and inspect Preview Any. |
| Fine checkerboard texture in photo-style output | Comfy-Org documents that the stock Qwen-Image-2.1 VAE can leave a fine checkerboard artifact in detailed photo-style output; this is a decoder artifact, not something fixed by increasing sampling steps. An unofficial `texture_fix_vae_for_qwen_image_2.1_bf16.safetensors` is documented as decoding identical latents with cleaner texture, at a small cost to reconstruction accuracy. This does **not** establish that the alternative VAE will make uniform/smooth fabric look more textile-like. | First identify whether the artifact is checkerboard. Test the alternative VAE separately with the same latent/seed and compare; do not treat it as a guaranteed fabric-detail enhancer. Source: Comfy-Org Qwen Image 2.1 docs, VAE decoding artifacts. |
| Hinged door opens in the wrong direction or reveals an unwanted interior | Owner reports that a text-only Qwen edit repeatedly reversed a specific apartment door's swing. The intended exterior view is: right jamb fixed directly beside the right wall; right vertical edge of the leaf is stationary at that jamb; handle/free edge is on the left. The requested final image should show only the exterior face of the door; the leaf remains in front of and visually occludes the doorway, with no view of the inner door face or apartment hallway. A wide-open angle that reveals the entrance interior contradicts this target. | Keep the original right wall, right jamb, hinge axis and door frame fixed. Describe the left/handle edge as the only moving edge, swinging outward toward the viewer while the door leaf continues to cover the opening. Use a small ajar angle only if needed to keep the exterior face dominant and the hallway occluded. Do not instruct the model to reveal the hallway or show the inner face. For reliable swing direction, add a visual reference of the same door already open in the exact intended orientation; a single closed-door image may not provide enough information. |\n| VAE alpha / downstream node issue | RGBA output can break custom nodes expecting RGB | Inspect alpha output; use SplitImageWithAlpha where required by downstream RGB-only nodes. |

Do not present an untested cause as fact. Record owner-run failures with exact workflow, prompt, source image, settings, and output.

## 9. Tested patterns and examples

### 9.1 Official single-image editing example (not owner-tested)

**Source:** QwenLM README / Diffusers example.  
**Task:** change the background of an input image to a sunset beach.  
**Prompt:** `Change the background to a sunset beach`.  
**Input:** one source image.  
**Settings:** base checkpoint BF16; 40 inference steps; seed 42 in the documented example.  
**Evidence:** Official example, not a ComfyUI or owner test.

### 9.2 Official detailed editing example (not owner-tested)

**Source:** QwenLM README.  
**Task:** turn a yacht sketch into a photorealistic yacht image.  
**Prompt characteristics:** explicit vessel structure, colors, side profile, sea, horizon, sky, lighting, reflections, and full-object framing.  
**Evidence:** Official example. Do not treat its long prompt as a mandatory format for localized edits.

### 9.3 Official ComfyUI multi-image example (not owner-tested)

**Source:** Comfy-Org Image Edit template.  
**Canvas:** `image_1`, portrait of a model wearing denim.  
**Reference:** `image_2`, light-blue denim shirt.  
**Prompt intent:** replace the character's clothing using the shirt reference while preserving the person.  
**Workflow defaults:** resolution 0, CFG 1, 25 steps, Euler / Simple, cache auto/default, refine_prompt off, thinking off, PNG output.  
**Evidence:** Official workflow example, not owner validation.

### 9.4 Owner test records

No completed Image Edit output has yet been confirmed in the owner's local ComfyUI setup. Add test records only after a real run. Each record must include:
- test ID and date;
- exact source image(s), their order, and roles;
- exact prompt as submitted;
- checkpoint, text encoder, VAE, PE state;
- ComfyUI and PyTorch versions;
- resolution, steps, CFG, sampler, scheduler, seed, cache device/dtype;
- output path and result assessment;
- what changed correctly and what drifted;
- evidence status: Observed or Validated.

A single successful run is **Observed**, not automatically Validated.


### 9.5 Owner test QE-I2I-001 — outfit replacement + pose change (Observed)

**Date:** 2026-12-24  
**Source:** one full-body image of a woman in a dark activewear set against a blue studio background. The original source image was used as the canvas.  
**Task:** replace the dark sleeveless activewear set with a milk-white long-sleeve cropped top and high-waisted full-length leggings; change the pose to a three-quarter back-facing stance with the head turned toward the camera. Preserve the woman, full-body framing, blue studio background, and scene lighting.

**Exact prompt submitted:**
```text
Edit the woman in the input image. Change her outfit to a coordinated milk-white activewear set: a fitted long-sleeve cropped sports top and high-waisted full-length leggings, made of matte, smooth performance fabric.

Change her pose noticeably. She is now standing in a three-quarter back-facing position, with her torso turned away from the camera and her head turned back toward the camera over her shoulder. One hand rests naturally on her waist, the other arm hangs relaxed by her side. Her legs are positioned naturally, with a stable, balanced stance.

Preserve the woman's original facial identity, facial features, hairstyle, hair color, skin tone, and body proportions. Keep her recognizable as the same woman. Maintain realistic human anatomy, natural hands and feet, and physically plausible clothing folds.

Keep the original blue studio background, camera framing, full-body composition, and lighting unchanged. Do not add any objects or people.
```

**Known settings:** one source image; Prompt Enhancer off; Thinking off; 25 steps; CFG 1; Euler sampler; Simple scheduler; negative prompt empty. Source/output canvas shown as 896 × 1152. Seed and cache settings were not recorded.

**Observed result:**
- The outfit category, light color, long sleeves, cropped hem, and leggings were applied.
- The body orientation changed substantially toward a three-quarter back view; the head remained turned toward the camera.
- The woman remained recognizable and the blue studio background and full-body framing were largely retained.
- The user's assessment identified three quality problems: the eyes/face rendering did not look right, the clothing surface looked too smooth/unnatural, and the light on the new outfit/subject did not integrate convincingly with the background lighting.
- The requested arm arrangement was not reproduced as clearly as the wording intended: the hand/arm placement was ambiguous in the output.
- "Matte, smooth performance fabric" specified a finish but not a convincing textile structure; the word "smooth" may have encouraged an overly uniform surface. This is a plausible prompt-level explanation, not a proven causal finding.
- "Keep the lighting unchanged" did not describe the actual direction, softness, contrast, or shadow behavior. The result shows that this preservation phrase alone was insufficient in this sample.

**What this test teaches (Observed, single sample only):**
- For combined garment + pose changes, use the dedicated full-subject prompt structure in Section 5.9 rather than a short generic edit instruction.
- Define each arm and leg position more concretely; generic "one hand ... the other arm ..." wording may leave the exact pose underdetermined.
- Describe the intended textile surface and construction, not only color, garment type, and "matte/smooth" finish.
- Translate "preserve lighting" into observable light direction, softness, contrast, and shadow/contact behavior.
- Keep the face/identity constraint separate from the requested head turn and body pose.
- The next baseline comparison must start again from the original source image. Do not use this output as the input for the next prompt-writing test.

**Evidence status:** Observed. One run does not establish a general model limitation or a validated prompt rule.



### 9.6 Owner test QE-I2I-002 — more explicit pose, garment, and lighting specification (Observed)

**Date:** 2026-12-24  
**Source:** the same original full-body woman image used for QE-I2I-001. This is a new run from the original source, not a chained edit of the previous output.  
**Task:** same combined outfit replacement and pose change as QE-I2I-001, with more explicit body geometry, arm placement, garment construction/surface description, and lighting behavior.

**Exact prompt submitted:**
```text
Use the input image as the original editing canvas. Edit the same woman, changing her outfit and body pose while retaining her identity and the original studio scene.

Pose: Place her in a clear three-quarter rear-facing stance. Her pelvis and torso are turned approximately 45 degrees away from the camera, so her back and one side are visible. She turns her head back over the shoulder closest to the camera, looking directly toward the camera. The arm closest to the camera hangs vertically along the outside of her thigh; its hand remains fully visible, relaxed, with naturally separated fingers. The opposite arm is bent, with that hand resting on her waist and the elbow angled slightly outward. Her weight rests mainly on one straight leg, while the other knee is softly bent and the foot is placed slightly behind. Keep her feet naturally separated and her balance physically convincing.

Outfit: Replace the original dark sleeveless set with a coordinated milk-white activewear outfit. The top is fitted, cropped, long-sleeved, with a simple rounded neckline and a hem ending just above the waistband. The leggings are high-waisted and full-length, fitted smoothly to the body and ending at the ankles.

The material is a dense, opaque technical performance knit with a very fine, subtly visible textile grain. It has a dry matte finish with soft, restrained highlights. Show realistic fabric thickness, subtle construction seams, natural tension across the body and small believable folds around the elbows, waist, hips and knees. The surface should retain the visual character of real athletic textile, with subtle texture visible in both highlights and midtones.

Identity: Preserve the same woman's facial identity and original facial geometry. Keep her original eye shape, eye spacing, eyelids, eyebrows, nose, lips, jawline, skin tone and natural facial proportions. Retain her dark hair and original pulled-back hairstyle. Do not reinterpret or beautify her face. Maintain her original body proportions.

Camera and environment: Keep the original vertical full-body composition, camera viewpoint, camera distance and subject scale. Her entire head and both bare feet must remain inside the frame. Preserve the original blue studio cyclorama, floor, background gradient and existing light pattern.

Lighting integration: Match the soft directional studio lighting visible on the woman's face and body in the original image. Retain the same balance between warm light on her skin and cool blue ambient light from the studio environment. The new white fabric must respond naturally to this lighting, with realistic light falloff, subtle tonal gradients, soft shadows and visible textile detail. Maintain natural contact shadows beneath her feet so that she remains grounded in the original studio.

Keep the result photorealistic, with coherent anatomy, natural joints, believable hands and feet, and physically plausible clothing construction. Do not add people, accessories, shoes or objects.
```

**Observed result:**
- The arm placement was clearer in the result: the near arm hangs alongside the thigh and the other arm is bent with the hand at the waist.
- The three-quarter rear-facing torso and turned-back head are readable and close to the requested arrangement.
- The woman remains recognizable; the face appears more stable than in QE-I2I-001 in this visual comparison, with no equally obvious eye distortion.
- The original blue studio background, vertical full-body framing, and broad lighting arrangement remain consistent.
- The white outfit still has a relatively uniform, smooth surface. The requested fine textile grain and subtle construction detail are not strongly visible.
- Lighting integration appears more coherent than in QE-I2I-001, although the fabric still lacks convincing micro-texture and tonal complexity.

**Interpretation limits:**
- This is an observed visual comparison, not a controlled A/B test. The seed and full parameter set for this second run were not recorded here, so improvements cannot be attributed exclusively to prompt wording.
- The more explicit pose wording is consistent with the clearer arm placement, but a repeat with a fixed seed and identical settings is needed to validate causality.
- Repeating material adjectives did not produce clearly visible textile grain in this sample. More descriptive wording alone may not be sufficient; a fabric reference image or a separate targeted material test may be needed, but this has not yet been validated.

**Prompt-writing lessons to carry forward (Observed / provisional):**
- Describe pose as explicit body geometry and assign each arm a distinct position.
- Separate identity preservation from head orientation and body-pose instructions.
- Describe clothing cut and construction separately from textile surface properties.
- Translate lighting preservation into source-grounded light direction, softness, color balance, and shadow behavior.
- Do not assume that repeating "texture", "realistic", or "photorealistic" will create visible textile microstructure.
- Do not keep expanding a prompt once the requested structure is already being followed; isolate unresolved visual qualities in a later controlled test.

**Evidence status:** Observed. No general performance guarantee is established by this single additional run.



### 9.7 Retrospective note — identity and fabric remain the priority (Observed + official PE guidance)

After QE-I2I-002, the owner noted that the eyes still drift from the original facial appearance and the white activewear still looks too smooth/uniform to read convincingly as real textile. The second output is an improvement in pose clarity, but it does not meet the primary identity-preservation requirement.

A review of the official PE-I2I system prompt revealed relevant guidance: identity should be anchored to the image reference rather than reconstructed through a long verbal list of facial features; verbal feature descriptions can cause the downstream editor to regenerate and degrade likeness. The PE prompt also advises naming preserved content by type/role instead of repeatedly describing its appearance. Because the owner's base edit workflow has Prompt Enhancer disabled, this remains official guidance from the optional rewriter, not proof of the base diffusion model's exact behavior.

**Implication for the next prompt-design test:**
- Remove the detailed facial inventory from the prompt.
- Use one concise identity-preservation clause anchored to the original source.
- Avoid requesting a new head angle or expression unless it is necessary for the user's desired pose.
- Keep the clothing construction and pose details explicit, but do not expand descriptions of untouched facial appearance.
- For textile realism, consider a separate close-up material reference rather than adding more generic texture adjectives.
- Test identity anchoring and textile referencing as separate variables where practical; do not add multiple new references in one experiment if the goal is to identify which change helped.

**Evidence status:** The owner's remaining eye drift and fabric smoothness are Observed in QE-I2I-002. The advice about reference-anchored identity and avoiding verbal facial reconstruction is documented in the official PE-I2I system prompt. Its effectiveness in the owner's base-model workflow remains to be Validated.


### 9.8 Owner test QE-I2I-003 — source-anchored identity and restrained pose change (Observed)

**Date:** 2026-12-24  
**Source:** the same original full-body woman image used for QE-I2I-001 and QE-I2I-002. The original source was used as the canvas; this was not a chained edit.  
**Task:** replace the dark activewear with a warm ivory-white long-sleeve top and full-length leggings; make a moderate three-quarter standing pose change while keeping the head facing the camera in its original orientation; prioritize preservation of the woman's face and identity.  
**Model configuration:** BF16 diffusion model; INT8 Qwen3-VL text encoder; BF16 VAE; Prompt Enhancer off; Thinking off. One source image. The user reports that generation was approximately twice as fast as the previous configuration. Exact elapsed time, seed, cache settings, and memory telemetry were not recorded. The user reports a brief red memory-pressure-zone excursion at the beginning of generation; whether pressure remained elevated after model loading was not measured.

**Exact prompt submitted:**
```text
Edit the woman in the input image. Replace her original outfit and change her body pose while preserving her original facial identity with the highest possible fidelity.

Facial identity — highest priority: The woman's face must remain as close as possible to the original photograph. Treat the original face as an existing photographic feature to preserve, not as a subject to redesign or regenerate. Retain the exact original eye shape, eyelid structure, eye spacing, eyebrow shape, nose, lips, jawline, facial proportions and natural expression. Preserve the original gaze direction and head orientation. Do not change her age, facial structure, makeup or distinctive features. Do not beautify, stylize or reinterpret her face.

Body pose: Change the position of her body into a natural three-quarter standing pose. Turn her shoulders and hips slightly to one side while keeping her head in its original orientation, facing the camera. Place one hand naturally on her waist, with the elbow gently angled outward. Let the opposite arm rest loosely along her thigh. Shift most of her weight onto one leg, with the other leg relaxed and slightly forward. Keep the posture balanced and anatomically natural. Avoid exaggerated curves or artificial posing.

Clothing: Replace the original outfit with a coordinated warm ivory-white activewear set: a fitted long-sleeve cropped athletic top and high-waisted full-length leggings.

The fabric should resemble real premium technical sports knit, not smooth synthetic plastic. Use a fine, tightly knitted textile structure with subtle irregular microtexture, a soft dry matte surface and restrained natural highlights. The material should have realistic thickness and slight elasticity. Show subtle stitching along garment construction lines, natural fabric tension over the shoulders, waist, hips and knees, and small compression folds where the body bends. Avoid perfectly uniform surfaces, excessive shine, rubber-like smoothness or painted-on fabric.

Lighting and photographic integration: Preserve the original blue studio background, camera perspective, framing, subject scale and lighting direction. The white textile must respond to the existing studio light with realistic tonal variation, soft shadows and gentle highlights. Preserve natural skin texture and the original relationship between the subject and the background.

Keep the entire woman within the original frame. Maintain realistic anatomy, natural hands and feet, believable joints and physically plausible clothing.
```

**Observed result (owner report):**
- Facial appearance/identity was preserved better than in the earlier runs; this aligns with the owner's priority for this task.
- The pose changed less than in QE-I2I-002. The owner considered the more restrained change closer to the desired balance between pose editing and identity preservation.
- The fabric still did not show sufficiently convincing, naturally shaped light. The lighting on the new garment remained too weak/flat or insufficiently integrated with the source scene, according to the owner's assessment.
- Switching to the INT8 text encoder was accompanied by an approximately 2× faster generation time in this run. This is a local observation for the owner's current M5 Max setup, not a general speed guarantee and not yet a controlled benchmark.
- Memory pressure briefly entered the red zone at the beginning of generation. Peak unified-memory use, swap, and duration of the spike were not recorded.

**What this test teaches (Observed, single sample only):**
- A more restrained body-pose change with the head/gaze kept in the source orientation can better serve identity preservation than turning the head into a new angle.
- The INT8 text encoder is a promising performance configuration for this owner workflow: retain the hybrid BF16-diffusion + INT8-text-encoder setup for a controlled follow-up comparison before changing the diffusion checkpoint.
- Generic phrases such as "preserve lighting", "soft shadows", "gentle highlights", and "realistic tonal variation" were still insufficient to produce the desired garment-light integration in this sample.
- The initial follow-up analysis proposed a highly detailed description of light behavior on individual garment planes. During prompt review, the owner judged that this more technical wording felt more AI-generated than the preceding version. Do not treat the longer lighting inventory as the preferred rule.
- The next candidate therefore returns to concise, source-grounded photographic language: soft highlights, gentle tonal variation, natural fold shadows, and subtle reflected color only where supported by the source scene.
- Keep the original source image, identity clause, pose, outfit, model configuration, and settings fixed when running that candidate. This isolates the lighting wording as far as the workflow allows.

**Interpretation limits:**
- The user reported the visual outcome; no pixel-level or instrumented comparison was performed.
- The roughly 2× speed improvement was not timed with a stopwatch or benchmark log in this record and may include other run-to-run differences.
- The red memory-pressure observation is qualitative. A brief initial spike is not enough to establish sustained memory exhaustion or a need to change model precision again.

**Evidence status:** Observed. The lighting refinement and INT8 speed effect require controlled follow-up tests.



### 9.9 Owner prompt candidate QE-I2I-004 — concise photographic lighting (Approved for next run; not yet generated)

**Date prepared:** 2026-12-24  
**Source planned:** the same original full-body woman image used for QE-I2I-001 through QE-I2I-003. Use the original photograph as `image_1`, not an edited output.  
**Task:** retain the identity-first and moderate-pose-change approach that the owner preferred in QE-I2I-003; replace the original dark activewear with the warm ivory-white set; revise only the lighting wording to be shorter and more photographic.  
**Status:** The owner considered this complete prompt version a good candidate. It has **not yet been run**, so there is no result or quality finding to record. Do not describe the candidate as a successful generation.

**Planned configuration:** BF16 diffusion model + INT8 Qwen3-VL text encoder + BF16 VAE; one source image; Prompt Enhancer off; Thinking off; 25 steps; CFG 1; Euler / Simple; same canvas size and remaining settings as the previous run. Confirm the active checkpoint selections before launch.

**Exact prompt candidate:**
```text
Edit the woman in the input image. Replace her original outfit and change her body pose while preserving her original facial identity with the highest possible fidelity.

Facial identity — highest priority: The woman's face must remain as close as possible to the original photograph. Treat the original face as an existing photographic feature to preserve, not as a subject to redesign or regenerate. Retain the exact original eye shape, eyelid structure, eye spacing, eyebrow shape, nose, lips, jawline, facial proportions and natural expression. Preserve the original gaze direction and head orientation. Do not change her age, facial structure, makeup or distinctive features. Do not beautify, stylize or reinterpret her face.

Body pose: Change the position of her body into a natural three-quarter standing pose. Turn her shoulders and hips slightly to one side while keeping her head in its original orientation, facing the camera. Place one hand naturally on her waist, with the elbow gently angled outward. Let the opposite arm rest loosely along her thigh. Shift most of her weight onto one leg, with the other leg relaxed and slightly forward. Keep the posture balanced and anatomically natural. Avoid exaggerated curves or artificial posing.

Clothing: Replace the original outfit with a coordinated warm ivory-white activewear set: a fitted long-sleeve cropped athletic top and high-waisted full-length leggings.

The fabric should resemble real premium technical sports knit, not smooth synthetic plastic. Use a fine, tightly knitted textile structure with subtle irregular microtexture, a soft dry matte surface and restrained natural highlights. The material should have realistic thickness and slight elasticity. Show subtle stitching along garment construction lines, natural fabric tension over the shoulders, waist, hips and knees, and small compression folds where the body bends. Avoid perfectly uniform surfaces, excessive shine, rubber-like smoothness or painted-on fabric.

Lighting and photographic integration: Preserve the original studio lighting and make the new white fabric look naturally photographed in the same scene. Let the existing light fall across the garment with soft, uneven tonal transitions: gentle highlights on illuminated areas, subtle shadows beneath the arms and around natural fabric folds, and slightly cool reflected tones from the blue studio background in shaded areas. Preserve the fine texture of the knit, with realistic variations in the way the fabric catches light. The clothing should not look uniformly white, airbrushed, glossy or digitally polished. Match the photographic quality of the original image.

Camera and environment: Preserve the original blue studio background, camera perspective, framing, subject scale and lighting relationship between the woman and the environment. Keep the entire woman within the original frame.

Maintain realistic anatomy, natural hands and feet, believable joints and physically plausible clothing construction. Do not add accessories, shoes, objects or other people.
```

**What this candidate is intended to test:**
- Whether the more concise lighting block improves the photographic integration of the white fabric without making the prompt excessively prescriptive.
- Whether the improved identity preservation and restrained pose change observed in QE-I2I-003 are retained.
- Whether the current hybrid checkpoint configuration continues to provide the reported speed improvement.

**Evaluation required after generation:** facial likeness (especially eyes), pose change, fabric surface, lighting integration, background/framing preservation, generation time, and memory-pressure behavior. Record actual settings and elapsed time where possible.

**Evidence status:** Prompt candidate approved by owner; no generation result yet.



## 10. Instructions to the AI assistant using this file

When this file is supplied:

1. Read the complete file before writing an Image Edit prompt or recommending settings.
2. Confirm the task type: localized edit, attribute change, removal/addition, background change, multi-reference transfer, new composition from references, outpainting, transparent-layer edit, or coupled full-subject edit (for example, clothing + pose).
3. For coupled full-subject edits, follow Section 5.9: specify pose geometry, garment construction/material, identity, camera/framing, and lighting as separate coordinated constraints.
4. Confirm which image is the canvas and preserve the exact supplied order of additional references.
5. Use `<image1>`, `<image2>`, etc. for multi-image ComfyUI prompts according to the actual input order.
6. Separate the requested change from the elements that must remain unchanged.
7. For a local edit, do not re-describe the entire image. Describe the target and use a concise preservation clause.
8. For a new composition based on references, actively specify composition, environment, lighting, and visual treatment according to the brief.
9. Anchor identity to the correct source image; do not reconstruct an unchanged face through a long verbal list of facial features. Point to the correct reference for identity, product design, garment, pose, or scene content; do not invent details that are not visible or requested.
10. When textile surface detail is central, consider a dedicated material reference and identify its limited role; account for the added memory/runtime cost.
11. Keep exact text strings intact. Do not invent text.
12. Do not rely on a negative prompt at CFG 1.
13. Assume Prompt Enhancer is off unless the user explicitly enables it. Do not impose PE's internal system prompt on the base model.
14. Do not transfer Turbo settings to the base checkpoint.
15. Distinguish model-level capabilities from what the active ComfyUI graph actually supports.
16. Never invent node names, mask behavior, image limits, parameter ranges, or hardware requirements.
17. If the desired behavior is uncertain, propose a small controlled test and state which variable it isolates.
18. Keep observed owner results separate from official documentation.

The goal is not to write the longest possible edit prompt. The goal is to make the requested change unambiguous while protecting the content the user wants to keep.

## 11. Open questions and items to verify

1. Establish a repeatable BF16-diffusion + BF16-text-encoder baseline on the owner's M5 Max, recording model-load time, sampling time, peak unified memory, swap, and MPS allocator values.
2. Compare BF16 diffusion + INT8 text encoder against the baseline using the same source, prompt, canvas, seed, and settings.
3. Compare INT8 diffusion + INT8 text encoder only after the hybrid configuration is measured; verify MPS compatibility, output quality, runtime, and peak memory.
4. Measure cache `dtype=int8` versus `default` with the model pair held fixed; test int4 only if memory is still constrained.
5. Test the official 8-step Turbo Image Edit route or official Turbo LoRA separately after the base workflow is stable; compare quality and elapsed time.
6. Confirm actual Image Edit `resolution/custom_size` values; test a smaller canvas only if a measurable memory/runtime benefit is needed.
7. With the original portrait as the only input, compare a concise source-anchored identity clause against the previous verbose facial-feature inventory. Keep seed and every setting fixed; record eye shape/spacing, eyelids, and overall likeness. This tests PE-I2I's recommendation in the base model.
8. After performance is stable, test a close-up crop of the same original face as an extra identity-only reference (`image_2`), with `image_1` remaining the edit canvas. Compare against the one-image baseline and record any blending, likeness, latency, and memory changes.
9. Separately test a close-up real textile/material reference for the activewear surface. State that it supplies only the textile construction/surface and not garment cut, color, branding, or composition. Compare this with text-only material description; do not combine this test with the identity-crop test.
10. If actual checkerboard artifacts are visible in detailed photo-style output, compare the stock VAE with the unofficial texture-fix VAE using identical latents/seed where the workflow permits. Do not treat this as a test of whether VAE improves smooth-fabric realism.
11. Confirm whether PE-I2I checkpoint is ignored by the loader when `refine_prompt` is off, as Comfy-Org documentation states.
12. Test PE-I2I memory and latency only if the owner elects to use it.
13. Compare a concise localized edit prompt with a more detailed one while keeping all settings fixed.
14. Test garment transfer with `image_1` as person/canvas and `image_2` as garment reference.
15. Test a localized color change with and without a colored Paint Pen annotation.
16. Test removal of an object and inspect whether the newly exposed area is coherent.
17. Test a background replacement while preserving the foreground subject.
18. Test multiple references and verify slot numbering and role isolation.
19. Test Russian versus English edit prompts under otherwise identical conditions.
20. Test exact Cyrillic text replacement and preservation.
21. Compare 25 steps with 40 steps on a fixed seed for one localized edit and one full-frame edit.
22. Compare `resolution=0` with a modest nonzero pixel budget and measure output quality, runtime, and memory.
23. Test cache `device` options only after a stable baseline.
24. Test RGBA editing and verify alpha-channel preservation through the actual save path.
25. Determine whether any separate-mask workflow is exposed in the owner's current ComfyUI version.


## Owner project note — apartment entrance door geometry (2026-12-25)

For the winter boy film's apartment entrance photo, the owner clarified the intended geometry after repeated incorrect edits:

- Describe left/right from the **exterior viewer's perspective**, looking straight at the entrance photograph.
- The **right vertical door edge is fixed** to the **right-hand door jamb**, immediately adjacent to the right wall. This is the hinge/pivot side and must stay stationary.
- The **handle is on the left/free edge** of the door leaf.
- Crucial correction: the door must **not swing toward the exterior camera**. That places the leaf in the foreground on the right and blocks the entrance opening.
- Instead, the left/free handle edge swings **away from the exterior camera, inward into the entrance vestibule/building**, while the right hinge edge stays fixed. The leaf should recede behind the facade plane and sit deeper inside near the right side, leaving the doorway opening and view into the entrance unobstructed.
- Preserve the original exterior face of the door as seen by the exterior camera; do not make the foreground door leaf cover the opening. The target composition must show the open doorway, with the door leaf positioned deeper inside rather than protruding toward the viewer.
- Do not use words such as “toward the viewer,” “toward the camera,” or “toward the courtyard” for the door's swing direction. Use the explicit spatial relationship above.
- This owner clarification supersedes earlier contradictory notes that described the door moving toward the viewer/exterior. Do not reuse those earlier directions.

This is an owner-specific spatial requirement for this entrance, not a universal rule for all doors. When writing prompts, explicitly state the hinge side, free edge, swing depth relative to the camera, and which part of the doorway must remain visible.

## 12. Change history

| Date | Model/version | Change | Evidence/source |
|---|---|---|---|
| 2026-12-24 | Qwen-Image-2.1 base, Image Edit | Initial research draft created; official model README, ComfyUI docs, workflow template, and PE-I2I documentation reviewed; local owner tests pending | QwenLM README/model card; Comfy-Org docs and workflow JSON; Qwen PE-I2I model card and system prompt |
| 2026-12-24 | Qwen-Image-2.1 base, Image Edit | Added a dedicated coupled full-subject prompt method (clothing + pose), baseline-testing rule, and first owner test record QE-I2I-001. Findings remain Observed, not Validated. | One owner-run ComfyUI edit from the original source image; exact prompt and known settings recorded in Section 9.5 |
| 2026-12-24 | Qwen-Image-2.1 base, Image Edit | Added second owner test QE-I2I-002 and Apple Silicon performance investigation: documented INT8 variants, cache controls, resolution cost, and Turbo paths; M5 Max measurements pending. | Second owner-run output; Comfy-Org Qwen-Image-2.1 ComfyUI docs and Comfy-Org model file listings checked on 2026-12-24 |
| 2026-12-24 | Qwen-Image-2.1 base, Image Edit | Added identity-first prompting guidance: anchor unchanged facial identity to the source rather than verbally enumerating facial features; added material-reference testing path and retrospective note after QE-I2I-002. PE-I2I guidance is distinguished from base-model validation. | Official Qwen PE-I2I system_prompt.txt plus owner-observed residual eye drift and overly smooth fabric in QE-I2I-002 |
| 2026-12-24 | Qwen-Image-2.1 base, Image Edit | Added documented stock-VAE checkerboard caveat and the unofficial texture-fix VAE as a separate, unvalidated decoder experiment; explicitly distinguished this from smooth-fabric realism. | Current Comfy-Org Qwen Image 2.1 documentation, VAE decoding artifacts section |
| 2026-12-24 | Qwen-Image-2.1 base, Image Edit | Added owner test QE-I2I-003. Recorded better facial-identity preservation and approximately 2× faster generation with BF16 diffusion + INT8 text encoder (owner-reported), plus a brief initial red memory-pressure spike. Expanded the coupled-edit lighting method to specify garment-plane gradients, fold/occlusion shadows, source-consistent highlights, and supported ambient bounce. | Owner-reported third edit run; exact prompt and configuration recorded in Section 9.8 |
| 2026-12-24 | Qwen-Image-2.1 base, Image Edit | Revised lighting guidance after the owner found an over-detailed technical lighting block less photographic. Added QE-I2I-004 as a complete prompt candidate approved by the owner but not yet generated; explicitly separated prompt approval from generation evidence. | Owner feedback on prompt wording; candidate prompt recorded in Section 9.9 |
| 2026-12-25 | Qwen-Image-2.1 base, Image Edit | Added an owner-observed architectural edit correction for the winter-story entrance: define door left/right from the viewer's exterior source-image viewpoint; handle on left, fixed hinge edge on right, left/free edge swings outward toward viewer/courtyard from left to right. Avoid ambiguous "open outward" wording and use an open-door visual reference if text-only control fails. | Owner feedback after Qwen edited the door in the wrong direction |
| 2026-12-25 | Qwen-Image-2.1 base, Image Edit | Refined the winter-story door target after reviewing the misunderstood prompt: right jamb remains directly beside the right wall and fixed to the door's right edge; only the left handle edge moves outward toward the viewer. The door must remain in front of and visually cover the doorway; show only its exterior face, with no inner door face or apartment hallway visible. Do not request a wide opening or reveal the vestibule. | Owner correction of target composition and door/jamb geometry |
