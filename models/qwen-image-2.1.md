# Qwen Image 2.1 — AI Working Instructions

> **Document status:** Research draft. Official sources were checked on 2026-12-24. The local ComfyUI workflow was inspected, and the owner's initial visual tests were summarized. The prompt guidance below is a working model-specific guide, not a claim that every recommendation has been experimentally validated. Read the complete file before writing prompts or suggesting settings.

## 0. File metadata

- **Model:** Qwen-Image-2.1 (base/original checkpoint; not Turbo or Pro).
- **Exact model identifier:** Qwen/Qwen-Image-2.1.
- **Developer:** Qwen Team / QwenLM.
- **Model family:** Qwen Image.
- **Release date:** 2026-09-20, according to the official Qwen release notes.
- **Model type:** Image generation and image editing.
- **Core generation component:** 7B-parameter, 32-layer single-stream Diffusion Transformer (DiT).
- **Text encoder:** Qwen3-VL 8B.
- **VAE:** 64-channel RGBA autoencoder with 16× spatial compression.
- **Primary owner workflow:** ComfyUI, Text-to-Image, BF16 model weights.
- **Owner environment snapshot:** Apple Silicon MacBook Pro M5 Max, 48 GB unified memory; ComfyUI v0.49.0-57-g28a70744d and PyTorch 2.17.0.dev20261223 were reported during December 2026 testing. Treat software versions as a dated snapshot, not permanent requirements.
- **Research last checked:** 2026-12-24.
- **Documentation status:** Draft — official model documentation reviewed; owner prompt experiments require further capture and controlled validation.
- **Known separate variants:** Qwen-Image-2.1-Turbo and Qwen-Image-2.1 Pro. They are not interchangeable with this base-model instruction. In particular, do not transfer Turbo's 8-step schedule to the base checkpoint.

## 1. What this model is for

Qwen-Image-2.1 is an image model that combines text-to-image generation and image editing in one model family. The official release describes the model as a compact image-generation system with a 7B-parameter visual generation component.

The model is intended for:
- generating an image from a text prompt;
- editing an existing image using a text instruction and one or more conditioning images;
- combining multiple reference images into a new composition;
- generating images with an alpha channel and transparent background;
- producing images with detailed layouts and visible typography.

The developer highlights improvements in typography, portrait lighting, fine textures, editing versatility, and transparent-image generation. These are official product claims. They are not guarantees that every image will render text, faces, anatomy, or materials perfectly.

### 1.1 Model architecture in practical terms

The official repository describes the base model as:
- a 32-layer, 7B-parameter single-stream DiT;
- a Qwen3-VL 8B text encoder that encodes text instructions and conditioning images into a unified representation;
- a 64-channel RGBA VAE with 16× spatial compression;
- a Flow Matching pipeline using Euler discrete scheduling and dynamic shifting;
- mixed-granularity attention and prefix KV-cache reuse, so text and conditioning-image context can be reused across denoising steps.

This architecture explains why the same model can work with written instructions and image conditions. It does not imply that the model exposes dedicated semantic reference slots such as “identity image,” “pose image,” or “lighting image.” Those roles must not be presented as native controls unless a specific workflow provides them.

### 1.2 Do not confuse model variants

This file covers the original Qwen-Image-2.1 checkpoint only.

- **Qwen-Image-2.1 base:** the subject of this document; official Diffusers examples use 40 inference steps.
- **Qwen-Image-2.1-Turbo:** a separate checkpoint using an 8-step sampling schedule. The official repository says its recommended schedule is included in the checkpoint configuration. Do not copy its step count or sampling assumptions to the base model.
- **Qwen-Image-2.1 Pro:** a hosted API offering; API-specific behavior and parameters belong in a separate integration guide.

Do not silently replace the target model with Turbo just because it has the same 2.1 family name.

## 2. Official sources

All sources below were checked on 2026-12-24.

| Source | Publisher | Direct URL | What it supports |
|---|---|---|---|
| Qwen-Image-2.1: Compact, Efficient, and Unified Image Creation | Qwen official blog, 2026-09-20 | https://qwen.ai/blog?id=qwen-image-2.1 | Release announcement and high-level improvements |
| Qwen-Image-2.1 repository README | QwenLM | https://github.com/QwenLM/Qwen-Image-2.1 | Modes, architecture, example prompts, resolution, settings, editing, references, RGBA |
| Qwen-Image-2.1 model card | Qwen on Hugging Face | https://huggingface.co/Qwen/Qwen-Image-2.1 | Model identifier, quick-start code, supported use and licensing |
| Official ComfyUI Text-to-Image workflow | Comfy-Org | https://github.com/Comfy-Org/workflow_templates/blob/main/templates/image_qwen_image_2_1_t2i.json | ComfyUI graph and its initial UI settings |
| Official ComfyUI Image Editing workflow | Comfy-Org | https://github.com/Comfy-Org/workflow_templates/blob/main/templates/image_qwen_image_2_1_image_edit.json | ComfyUI editing workflow entry point |
| Comfy-Org Qwen-Image-2.1 weights | Comfy-Org on Hugging Face | https://huggingface.co/Comfy-Org/Qwen-Image-2.1 | ComfyUI-compatible model files |

### Source interpretation rules

- Use QwenLM's model repository and model card for model-level capabilities and architecture.
- Use Comfy-Org's workflow templates for ComfyUI graph design and workflow defaults.
- A UI default is not automatically a model-wide recommendation.
- A prompt contained in a ComfyUI example is an example, not a mandatory syntax.
- The Prompt Enhancer's internal system prompt is not the base image model's prompt specification.

## 3. Task modes and capabilities

### 3.1 Text-to-Image (T2I)

**Status: Official.**

The model can generate an image from a text prompt without an input image. The prompt is passed as a natural-language text string. Official examples range from a short subject-and-setting description to a long, highly specified poster description.

The official repository's simple example describes a neon shop sign, its exact text, a rainy night, and reflections on wet pavement. Its longer example describes a complete educational poster, including page layout, exact text, diagrams, tables, colors, and object positions.

**Practical implication:** the prompt can be short when the task is simple. A complex composition needs more explicit description. The official examples do not establish a mandatory word count or fixed number of sentences.

### 3.2 Image Editing / Image-to-Image

**Status: Official.**

The model accepts an existing image together with a text instruction. The official Diffusers example passes both a prompt and an input image to the same QwenImage21Pipeline.

For editing prompts, distinguish:
1. what must change;
2. what must remain unchanged;
3. where the change should occur, if the region is known;
4. any exact replacement text, color, shape, or object details.

Do not rewrite the entire image description when the user asks for one limited edit. State the requested change and explicitly preserve important unaffected content.

The exact editing controls depend on the selected ComfyUI workflow or inference implementation. The owner's current T2I workflow is not an image-editing workflow.

### 3.3 Multiple reference images

**Status: Official capability; detailed role semantics are not fully documented.**

The QwenLM README says Qwen-Image-2.1 supports up to 10 reference images for multi-subject composition. Its examples include:
- combining several individual portrait references into a group photograph;
- assembling an outfit from separate references for a model, clothing, shoes, bag, and hat.

The official example passes an ordered list of images together with one text instruction. The documentation does not define a universal set of named reference roles or a mandatory syntax for assigning them.

**AI guidance:** when several images are supplied, explicitly identify each image by its order and describe its intended contribution in ordinary language. For example, state which reference supplies the person, which supplies the garment, and which supplies the environment. This is a practical prompt-writing recommendation, not a special model token or a guarantee of perfect role isolation.

Do not silently reorder, remove, or renumber references. If the role of an image is ambiguous, ask only for the missing distinction that materially affects the result.

The owner's current T2I workflow does not expose a multi-reference input. The capability is documented at model level, but it has not yet been validated in the owner's local ComfyUI setup.

### 3.4 Transparent image generation (RGBA)

**Status: Official.**

The model natively supports transparent-image generation. The QwenLM README recommends this prompt wrapper:

> This is an RGBA image with transparency. [description of the subject]. The image has alpha channel and the background is transparent.

Replace the bracketed description with the actual requested subject. Do not add a background scene unless the user wants one. Save the result in a format that preserves alpha; the official example saves a PNG.

The owner's current SaveImageAdvanced node is configured for PNG, 8-bit, sRGB, channels set to auto. Actual alpha preservation in the owner's current workflow still needs a direct test.

### 3.5 Local or region-guided editing

**Status: Official capability announcement; exact implementation is workflow-dependent.**

The model announcement and model card describe local edits using circles, painted annotations, or separate masks. The developer also describes subject extraction and transparent-layer editing.

Do not invent the precise node names, mask conventions, or parameter ranges. Inspect the active ComfyUI editing workflow before giving implementation instructions. The current owner workflow is T2I and does not establish these editing controls.

### 3.6 What this model does not cover

Qwen-Image-2.1 is an image model, not a video-generation model. Do not use this instruction to write prompts for video generation, motion, temporal continuity, camera movement over time, or audio. Select a dedicated video-model instruction file for those tasks.

## 4. Input and reference handling

### 4.1 Text input

The base model receives a prompt describing the desired image or requested edit. No rigid base-model prompt grammar, required headings, special prompt tokens, or fixed word count is specified in the official Qwen-Image-2.1 README.

Use clear natural-language descriptions. Exact prompt composition should reflect the complexity of the requested image.

### 4.2 Image input

Official documentation confirms image-conditioned editing and multi-reference use. The single-image example passes one input image; the multi-reference example passes a list of images.

Do not assume that a standard T2I workflow automatically supports image inputs. The workflow graph must actually expose and connect the required image inputs.

### 4.3 Reference roles

The official materials show that references can contribute people, objects, clothing, or other visual content. They do not establish a dedicated native role field for every possible reference type.

Use an explicit textual mapping when roles matter:
- Reference 1 — subject identity or person to preserve.
- Reference 2 — garment or product to reproduce.
- Reference 3 — pose or composition to follow.
- Reference 4 — environment or background to use.

Only use roles that correspond to the images actually provided. These labels are explanatory prompt language, not guaranteed model controls. The model may blend features across images; role separation must be tested for important production work.

### 4.4 First-frame references

A first-frame concept is primarily relevant to video models. Do not describe an image reference as a video first frame when working with Qwen-Image-2.1. For a still image, describe it as an image reference and explain what should be preserved or adapted.

### 4.5 Reference count, file formats, and limits

- Up to 10 reference images for multi-subject composition: **Official**.
- Exact maximum input dimensions, supported file formats, and image preprocessing limits: **not fully specified in the model README; verify in the selected workflow/runtime**.
- Whether semantic roles remain strictly separated across many references: **requires testing**.

## 5. Prompt construction — most important section

### 5.1 Official prompt format

The official base-model documentation uses a natural-language prompt string. It does not prescribe a rigid syntax, mandatory section labels, fixed word count, or special token pattern for ordinary T2I prompts.

Official examples demonstrate two valid levels of detail:
- A concise prompt for a simple scene or object.
- A long, explicit description for a dense composition with many elements and visible text.

Do not turn either example into a universal length rule.

**Important distinction about Prompt Enhancer:** the owner's ComfyUI subgraph contains an optional Qwen3.5-based Prompt Enhancer. Its internal system prompt instructs that enhancer to produce a long English, observer-style description with a prescribed sequence and approximate length. Those are instructions for the separate rewriting component, not official syntax requirements for the Qwen-Image-2.1 base model. The owner rarely uses the enhancer. Do not require its use and do not impose its 400–500-word / one-paragraph format on normal Qwen-Image-2.1 prompts.

### 5.2 Recommended prompt structure for ordinary T2I

The following is a practical working structure derived from the official examples and the owner's image-making requirements. It is not a mandatory model syntax. Use only the sections that matter for the specific brief.

1. **Image type and main subject.** Identify whether the result is a photograph, product image, portrait, fashion editorial, poster, illustration, or another intended medium. Name the subject and the action or state.
2. **Subject-defining details.** Describe the features that must be accurate: shape, silhouette, proportions, outfit, product construction, surface, expression, or other brief-specific details. For a person or product supplied by reference, preserve the reference rather than inventing a replacement.
3. **Composition and framing.** Describe shot size, camera angle, perspective, placement in frame, orientation, negative space, and what must fit inside the boundaries. For full-body subjects or products, state whether the entire subject must remain visible.
4. **Environment and spatial relationships.** Explain the background, foreground, surrounding objects, and relationships such as in front of, behind, beside, above, or reflected in.
5. **Visual treatment.** Describe the requested style and rendering approach using observable properties. Avoid relying on vague labels alone.
6. **Materials, surface, and color.** Name relevant materials and their visible response: matte or glossy, translucent or opaque, fine grain, brushed metal, soft fabric, reflections, and color relationships. Include only materials that belong to the brief.
7. **Lighting and optical appearance.** Describe the source, direction, softness, contrast, shadow behavior, highlights, reflections, and depth of field when relevant.
8. **Text and graphic elements.** For visible text, provide exact wording, script, capitalization, punctuation, position, relative size, and hierarchy. Describe layout elements and their relationships.
9. **Critical constraints.** State the few essential preservation or exclusion requirements that are easy to miss, such as keeping the whole product in frame, preserving a supplied identity, or not adding unrequested text.

For a simple image, several of these dimensions can fit into one or two sentences. For a dense poster or multi-object composition, describe the layout in sufficient detail that the position and relationship of each important element are unambiguous.

### 5.3 Language and wording

- Official Qwen-Image-2.1 examples are written in English. The model README does not establish that English is mandatory or that Russian is unsupported.
- Russian prompt behavior has not yet been compared against English in a controlled owner test. Do not claim that the base model must always receive English.
- Preserve exact image text in the script requested by the user. Do not translate, transliterate, paraphrase, or alter exact strings.
- The official examples use ordinary descriptive sentences. Do not assume Stable Diffusion token weighting, emphasis syntax, or special tags are required.
- Avoid vague quality boosters as substitutes for description. Explain the desired visible result rather than stacking words such as “masterpiece,” “ultra quality,” or “8K.”
- Avoid arbitrary details. A sample prompt's age, hair color, clothing, prop, or background is not a default for another task.

### 5.4 Negative prompts and exclusions

The owner's current ComfyUI workflow has an empty negative prompt and CFG set to 1. In a standard classifier-free-guidance calculation, CFG=1 reduces the output to the positive-conditioning prediction; the negative/unconditional branch therefore does not provide the usual exclusion guidance.

Practical consequence for this exact configuration:
- Put essential exclusions in the positive prompt as clear descriptions of the intended image, for example “no visible lettering or logos” when the image must contain no text.
- Do not tell the assistant to rely on the negative prompt while CFG remains 1.
- Increasing CFG to make negative prompting influential is an experiment, not a documented recommendation for the owner's current setup. Do not change CFG casually or present a higher value as validated.

This is a workflow-level interpretation of the current KSampler configuration, not a claim that every Qwen interface handles negative prompts identically.

### 5.5 Mode-specific prompt differences

**Text-to-Image**
- Describe the intended finished image.
- Make the subject, composition, and key visual relationships explicit.
- Use more detail when the composition has multiple regions, many objects, or exact typography.
- Do not force a long prompt when the requested image is simple.

**Single-image editing**
- Identify the supplied image as the source.
- State the requested edit precisely.
- State which identity, geometry, objects, text, or other features must stay unchanged.
- Limit the instruction to the requested area or property when the edit is local.

**Multiple-reference composition**
- Identify references by their supplied order.
- Assign each image a clear contribution in natural language.
- State how the resulting subjects or objects should relate to one another.
- Avoid contradictory instructions such as asking the model to copy every reference in full when the images show incompatible scenes.

**Transparent RGBA generation**
- Use the official transparency wrapper from Section 3.4.
- Describe the subject and any desired edge/material detail inside the wrapper.
- Do not describe a visible backdrop if the intention is a transparent background.
- Save as PNG or another format that preserves the alpha channel.

### 5.6 Text-heavy images, posters, and designed layouts

Qwen-Image-2.1 is officially presented as improving typography and can generate detailed text-containing layouts. For a poster, infographic, label, editorial page, or similar design:

- Write every required text string exactly as supplied.
- Separate text content from its visual treatment: wording, placement, size, color, weight, and hierarchy.
- Describe the major regions of the composition and their order.
- State the relationship between headings, body copy, diagrams, icons, tables, and decorative elements.
- For tables or charts, explicitly give the intended labels and values rather than saying “a data table.”
- Do not invent extra text, logos, signatures, labels, or watermarks.
- If small background writing is not important and should not be legible, say so explicitly.

These are prompt-clarity recommendations. Exact typography accuracy and long-text fidelity still require visual inspection.

### 5.7 Prompt assembly checklist

Before returning a prompt, the AI assistant should check:

- Is the exact task mode identified?
- Does the prompt preserve the user's actual subject, identity, and requested content?
- Are the defining details concrete rather than vague?
- Is the composition clear, including the frame boundaries and important placements?
- Are materials, lighting, and visual treatment described only where relevant?
- Are exact visible text strings preserved character for character?
- Are all exclusions expressed in a way that works with the active CFG/negative-prompt setup?
- Are reference images numbered in the same order as supplied?
- Has enhancer-specific syntax been kept out of the base prompt unless the user explicitly enabled that component?
- Does the prompt avoid adding arbitrary props, styling, age, appearance, or narrative details?

## 6. Settings and parameters

Always separate **official model documentation**, **the official ComfyUI example workflow**, and **the owner's current workflow**. They have different defaults and must not be blended into one universal parameter table.

### 6.1 Official base-model parameters

| Parameter | Official information | Evidence |
|---|---|---|
| Inference steps | Official Diffusers example uses 40; README lists 40 as the base checkpoint default | Official |
| Native resolution level | 2K output is supported; README lists 2048 × 2048 as the default size in its parameter table | Official |
| Aspect ratio sizes | See the table below | Official |
| Guidance | The official SGLang example uses guidance scale 1. The base-model Diffusers quick-start does not explicitly set it in the shown call | Official example; interface-dependent |
| Seed | A seed is shown in examples for reproducibility; no universal seed recommendation | Official examples |
| Sampler / scheduler | Architecture section describes Flow Matching with Euler discrete scheduling and dynamic shifting | Official architecture description |

Recommended base-model aspect-ratio sizes from the QwenLM README:

| Aspect ratio | Width × height |
|---|---:|
| 1:1 | 2048 × 2048 |
| 4:3 | 2400 × 1792 |
| 3:4 | 1792 × 2400 |
| 3:2 | 2528 × 1696 |
| 2:3 | 1696 × 2528 |
| 16:9 | 2752 × 1536 |
| 9:16 | 1536 × 2752 |

These are official recommended sizes, not a requirement to use 2K for every task. Choose the output resolution according to the intended use and the resources available in the active runtime.

### 6.2 Official ComfyUI T2I template defaults

The official Comfy-Org T2I workflow uses the following initial UI values:

| Setting | Official ComfyUI template value |
|---|---:|
| Aspect ratio | 1:1 |
| Resolution selector | 1 megapixel |
| Resolution multiple | 8 |
| Width × height | 1024 × 1024 |
| Steps | 25 |
| CFG | 1 |
| Sampler | Euler |
| Scheduler | Simple |
| Batch size | 1 |
| Prompt Enhancer | Off by default |
| Negative prompt | Empty |

These are workflow defaults. They do not contradict the QwenLM README's 40-step / native-2K examples; they are a separate ComfyUI starting profile.

### 6.3 Owner's current ComfyUI profile

The owner-provided workflow JSON “квен т2ф.json” was inspected on 2026-12-24.

| Component or setting | Current owner workflow |
|---|---|
| Diffusion model | qwen_image_2.1_bf16.safetensors |
| Text encoder | qwen3vl_8b_bf16.safetensors |
| VAE | qwen_image_2.1_vae_bf16.safetensors |
| Resolution | 1:1, 1 megapixel, 1024 × 1024 |
| Resolution multiple | 8 |
| Steps | 25 |
| CFG | 1 |
| Sampler | Euler |
| Scheduler | Simple |
| Negative prompt | Empty |
| Batch size | 1 |
| Prompt Enhancer switch | Off |
| Enhancer thinking switch | Off |
| Save output | PNG, 8-bit, sRGB, channels auto |

**This table is the best starting point when the user asks for a prompt for their current setup.** Do not silently substitute the official Diffusers example's 40 steps or 2K size, and do not change the owner's workflow settings unless the task specifically asks for settings advice.

### 6.4 Parameter guidance and unknowns

- The owner's 25-step / 1024 × 1024 profile is the current starting point, not yet a quality-validated optimum for all image types.
- The official base checkpoint's README uses 40 inference steps. A controlled comparison of 25 versus 40 steps on the owner's BF16 ComfyUI setup is still needed.
- The official README supports native 2K sizes. Performance, memory use, and visual benefit at 2K on the owner's local Apple Silicon setup need separate testing.
- Do not claim that all dimensions must be multiples of 32. The official recommended dimensions happen to be divisible by 32, while the owner's ResolutionSelector is set to a multiple of 8.
- Do not claim that “advanced samplers need fewer steps” without a named sampler and a documented or tested comparison.
- Keep sampler and scheduler as separate UI parameters. In the owner's graph they are Euler and Simple respectively.
- Turbo's 8-step sampling schedule belongs only to the Turbo checkpoint.

## 7. Workflow and environment

### 7.1 Owner's local ComfyUI model files

The owner's current BF16 model files are:

- Diffusion model: models/diffusion_models/qwen_image_2.1_bf16.safetensors
- Text encoder: models/text_encoders/qwen3vl_8b_bf16.safetensors
- VAE: models/vae/qwen_image_2.1_vae_bf16.safetensors

The workflow's main path uses the Qwen-Image-2.1 model, Qwen3-VL text encoder, and Qwen Image VAE. The exact model-loader and encoder nodes can vary with ComfyUI version and workflow template.

The provided workflow includes a Prompt Enhancer checkpoint as an optional component, but its refine_prompt switch is off. It is not a required dependency for ordinary T2I in the owner's current workflow.

### 7.2 Main ComfyUI T2I path

The inspected subgraph is titled “Text to Image (Qwen Image 2.1)”. Its base generation path contains:
- UNETLoader for the diffusion model;
- CLIPLoader for Qwen3-VL;
- TextEncodeQwenImage21 for prompt conditioning;
- EmptyLatentImage for the output latent dimensions;
- KSampler;
- VAELoader and VAEDecode;
- SaveImageAdvanced for output.

The actual graph also contains optional prompt-rewriting nodes, a switch, and a cache node. Do not mistake the presence of those optional nodes for a requirement to run the enhancer.

### 7.3 Output handling

The owner's workflow saves PNG, 8-bit, sRGB, with channels set to auto. When transparency is requested, verify that the generated output actually contains alpha and that the saving path preserves it. A transparent-looking checkerboard preview alone is not proof of an alpha channel.

### 7.4 Hardware and software notes

- The owner runs ComfyUI on Apple Silicon using BF16 model weights.
- The Qwen Hugging Face model card notes that the device can be switched to MPS for Apple devices in the Diffusers example.
- The QwenLM repository reports native ComfyUI support and links to the Comfy-Org workflows.
- Do not transfer CUDA-only commands or hardware assumptions into instructions for the owner's MPS/ComfyUI setup.
- Memory use and speed depend on resolution, precision, model placement, runtime versions, and other loaded components. There is no single official memory requirement in the sources above that can be used as a guarantee for this Mac.

## 8. Limitations and failure modes

### 8.1 Owner-observed image issues

The owner reported the following initial visual tests in December 2026. These are observations, not validated universal weaknesses.

| Test | Task | Observed result | Evidence status |
|---|---|---|---|
| QWEN21-OBS-001 | Object/product photograph | Result was considered good | Observed |
| QWEN21-OBS-002 | Advertising portrait | Result was considered good overall | Observed |
| QWEN21-OBS-003 | Designer poster / fashion figure | First version looked too AI-generated; eyes were poor; the supporting leg extended beyond the frame | Observed |
| QWEN21-OBS-004 | Revised designer-poster prompt | The owner judged the revised result noticeably better | Observed |

Exact prompts, seeds, and per-test settings have not yet been recovered for these examples. Do not present them as reproducible prompt recipes or as validated patterns. Add complete test records when the exact prompts and outputs are available.

### 8.2 Areas requiring attention

- **Human faces and eyes:** inspect facial structure, eye direction, gaze alignment, and skin rendering rather than assuming a “photorealistic” label guarantees realism.
- **Anatomy and framing:** for full-body subjects, describe the required crop and explicitly state which body parts must remain inside the frame. Check weight distribution and support-leg placement.
- **Text and typography:** spell exact text out in the prompt and inspect every character in the result. Improved typography is an official claim, not a guarantee of exact spelling.
- **Multiple references:** semantic role isolation is not fully specified by the official documentation and requires task-specific tests.
- **Russian prompts and text:** language support and exact Cyrillic rendering have not been sufficiently validated in the owner's workflow.
- **Transparent output:** native RGBA support is official, but alpha preservation in the owner's current save path needs a direct test.
- **High resolution:** official 2K support does not guarantee that 2K is the best choice for every local task or that it will be faster.
- **Image editing:** model-level support is official, but the current owner workflow is T2I; do not assume its editing controls are already installed or connected.

Do not invent causal explanations for a failure based only on its visual symptom. Record a possible cause as a hypothesis until tested.

## 9. Tested patterns and examples

### 9.1 Owner experiment records — December 2026

The following records capture the actual test sequence discussed with the owner. They are **Observed**, not universal validated patterns.

| Test ID | Task | Prompt status | Result / owner feedback | Evidence |
|---|---|---|---|---|
| QWEN21-OBS-001 | Product / object advertising photograph (explicitly not perfume) | Original prompt text not recovered from the files and conversation material currently accessible | The result was considered good. This was the first practical object-focused prompt in the sequence. | Observed |
| QWEN21-OBS-002 | Advertising portrait | Original prompt text not recovered from the files and conversation material currently accessible | The result was considered good overall. | Observed |
| QWEN21-OBS-003 | Designer poster with a fashion figure | Original first-version prompt text not recovered | The woman looked too AI-generated; the supporting leg extended outside the frame; the eyes were poorly rendered. | Observed |
| QWEN21-OBS-004 | Revised designer-poster prompt | Exact revised prompt text not recovered | The owner explicitly said the revised result was better. This is the successful revision we want to preserve once the exact prompt is recovered. | Observed |

**Important recovery note:** The workflow JSON `квен т2ф.json` contains the sample input `green apple` in the active T2I node and contains the official template's separate long fashion-poster example. Neither is the owner's actual product, advertising-portrait, or revised-poster test prompt. They must not be copied into the owner experiment records as if they were those prompts.

The image attachments currently accessible in the Library do not contain the exact prompt metadata for these four summarized test runs. Some other saved fashion and portrait images belong to different dates/projects and cannot safely be attributed to this Qwen Image 2.1 prompt experiment. Therefore, the missing original texts for those specific runs are deliberately left unreconstructed rather than silently replaced with invented wording.

The activewear campaign prompt recovered in Section 9.2 is stored as its own exact prompt record. It has not yet been unambiguously linked to QWEN21-OBS-001, -002, -003, or -004. Do not silently merge it into the product-photo, advertising-portrait, or poster record until the matching output/run is identified.

When additional original prompts are recovered, preserve them verbatim and add:
- the complete prompt exactly as submitted to Qwen Image 2.1 (not a paraphrase or later rewrite);
- the corresponding output image or stable file reference;
- the generation settings and seed when available;
- whether the prompt is the first version or a revision;
- a short note describing the specific change between versions.

### 9.2 Recovered owner prompt — activewear campaign / vertical advertising portrait

**Test ID:** QWEN21-PROMPT-001  
**Date recovered:** 2026-12-24  
**Task:** Full-length premium activewear campaign photograph with empty copy space on the left. The brief describes a vertical advertising composition rather than a neutral headshot.  
**Prompt source:** Exact text supplied by the owner in chat.  
**Workflow:** Qwen Image 2.1 T2I, Prompt Enhancer intended to remain off. The exact run settings, seed, output-image link, and whether this prompt maps to the previously discussed poster observation still need to be attached.  
**Evidence status:** Observed prompt text recovered; output association and final visual assessment pending.

The owner supplied the prompt in two parts: a complete Version 3 prompt containing a long eye-detail paragraph, followed by an explicit instruction to replace that paragraph with a shorter version. Both the source wording and the assembled result are preserved below.

#### Version 3 — source prompt as supplied

\`\`\`text
A premium activewear campaign photograph featuring a single athletic adult woman wearing a fitted charcoal sports top and deep graphite leggings. Full-length head-to-toe composition: her entire body, including both legs and both feet, is visible inside the frame, with clear breathing room above her head and below her feet. No part of her body touches or crosses the image borders.

The model stands in a stable, natural fashion pose. Her weight rests on one straight supporting leg, with the supporting foot fully planted on the studio floor. Her other leg is slightly bent and positioned a little forward, without excessive extension. Her torso is turned gently three-quarters toward the camera, while her face is directed toward the lens. Both eyes are clearly visible and looking directly into the camera.

The eyes are a precise focal point of the portrait: naturally shaped eyelids following the curvature of each eye, clearly defined upper and lower eyelid margins, realistic irises and pupils with consistent proportions, subtle natural reflections in the eyes. Both pupils are aligned toward the same point, creating a coherent direct gaze. The eyes have natural depth and moisture, without exaggerated brightness, oversized irises, artificial sharpness or a glassy appearance. Eyelashes are individually subtle rather than thick or doll-like. The area around the eyes retains realistic skin texture and fine natural creases. The expression remains composed and confident, without an exaggerated stare.

The model is positioned in the right third of the vertical composition. The left side remains open and uncluttered for advertising copy. The camera is placed at approximately waist height, several steps away from the model, using a natural perspective without wide-angle distortion.

Her skin shows realistic fine texture, visible pores and subtle tonal variation. Facial features are clearly defined, with natural proportions and no heavy retouching or smoothing. The activewear has a close, believable fit, with visible fabric weave, realistic stretch, seams and natural folds around the waist, hips and knees.

The setting is a minimal architectural studio with a muted cobalt-blue floor and matching backdrop. Soft directional light illuminates the model's face and body, while a more defined side light creates geometric shadows across the background and floor. Premium editorial sportswear campaign photography, realistic human proportions, controlled colour palette, refined commercial art direction. No additional people, no logos, no text.
\`\`\`

#### Requested change

Replace the entire paragraph beginning “The eyes are a precise focal point of the portrait” with this shorter description. Do not append the replacement after the original paragraph.

#### Version 3 — assembled prompt after the eye-paragraph replacement

\`\`\`text
A premium activewear campaign photograph featuring a single athletic adult woman wearing a fitted charcoal sports top and deep graphite leggings. Full-length head-to-toe composition: her entire body, including both legs and both feet, is visible inside the frame, with clear breathing room above her head and below her feet. No part of her body touches or crosses the image borders.

The model stands in a stable, natural fashion pose. Her weight rests on one straight supporting leg, with the supporting foot fully planted on the studio floor. Her other leg is slightly bent and positioned a little forward, without excessive extension. Her torso is turned gently three-quarters toward the camera, while her face is directed toward the lens. Both eyes are clearly visible and looking directly into the camera.

Her eyes have natural proportions and a relaxed, focused gaze. The irises, pupils and eyelids are clearly defined but not overly sharp or emphasized. The eyes look naturally integrated into her face, with subtle catchlights and realistic surrounding skin.

The model is positioned in the right third of the vertical composition. The left side remains open and uncluttered for advertising copy. The camera is placed at approximately waist height, several steps away from the model, using a natural perspective without wide-angle distortion.

Her skin shows realistic fine texture, visible pores and subtle tonal variation. Facial features are clearly defined, with natural proportions and no heavy retouching or smoothing. The activewear has a close, believable fit, with visible fabric weave, realistic stretch, seams and natural folds around the waist, hips and knees.

The setting is a minimal architectural studio with a muted cobalt-blue floor and matching backdrop. Soft directional light illuminates the model's face and body, while a more defined side light creates geometric shadows across the background and floor. Premium editorial sportswear campaign photography, realistic human proportions, controlled colour palette, refined commercial art direction. No additional people, no logos, no text.
\`\`\`

**What this prompt can teach us (initial observation, not yet validated):**
- The prompt clearly protects full-body framing and explicitly keeps both feet inside the frame. This is a useful response to the earlier reported problem of a supporting leg/foot leaving the image boundary.
- The pose is described through weight distribution, planted support foot, and a mildly bent secondary leg, rather than relying only on “natural pose”.
- The layout reserves the left third for copy and places the model in the right third. This should be treated as a deliberate advertising-layout instruction, not as a universal portrait composition.
- Version 3 spends a full paragraph anatomically specifying the eyes. The owner explicitly requested replacing it with the shorter paragraph above. Preserve both versions so the effect of this wording change can be evaluated rather than assuming it caused an improvement.
- The revised eye paragraph reduces the number of micro-instructions while retaining natural proportions, a focused gaze, clear definition, subtle catchlights, and realistic surrounding skin.
- No conclusion about which eye paragraph performs better should be made until the matching generated outputs are compared under the same workflow and settings.

**Unresolved metadata:** exact generation date, seed, dimensions, steps, CFG, sampler/scheduler, checkpoint precision, generated image filename, and whether the Prompt Enhancer was off for this exact run. The user's normal baseline is enhancer-off; do not mark that as confirmed for this specific run until checked.

### 9.3 Additional recovered owner prompts — product, editorial portrait, and graphic poster

These three exact prompts were supplied by the owner on 2026-12-24. They are stored verbatim. Their exact corresponding output images, seeds, and run metadata have not yet been positively matched, so do not merge them into the summarized observation records solely on the basis of task category.

#### QWEN21-PROMPT-002 — Experimental graphic design poster: FORM / MOTION

**Task:** Vertical exhibition poster / flat graphic design.  
**Prompt source:** Exact text supplied by the owner.  
**Evidence status:** Observed prompt text recovered; matching output and evaluation pending.

\`\`\`text
A contemporary experimental graphic design poster for an exhibition titled "FORM / MOTION". Vertical poster layout inspired by Swiss modernist typography and contemporary art direction. The composition is asymmetrical and structured by an underlying grid. An oversized bold black sans-serif title occupies the upper-left area, with the words "FORM" and "MOTION" arranged on separate lines. The typography is large, tightly spaced and partially cropped by the poster edges. In the centre and lower-right area, several abstract geometric forms overlap: a large cobalt-blue sphere, a flattened acid-lime circle and a deep-black rectangular shape. The forms create a sense of movement and tension without becoming decorative clutter. A small secondary line near the bottom reads "AN EXHIBITION OF CONTEMPORARY DESIGN". A final small line reads "OBJECTS · SPACE · MATERIAL". All text is correctly spelled, clearly legible and aligned to the same grid. The palette is limited to warm off-white, vivid cobalt blue, acid lime and black. Strong negative space, precise typographic hierarchy, bold geometric balance, refined print-design aesthetic. Flat graphic artwork, not a photograph, no mockup, no frame, no three-dimensional physical poster.
\`\`\`

**Prompt characteristics worth tracking:** exact title and supporting copy; asymmetrical grid; controlled geometric vocabulary; limited palette; typography hierarchy; explicit instruction for flat artwork rather than a photographed poster mockup.

**Association note:** this prompt contains no human figure. It must not be identified as the earlier reported fashion-figure poster test with the cropped supporting leg and poorly rendered eyes unless the matching output proves that association.

#### QWEN21-PROMPT-003 — Editorial fashion portrait

**Task:** Close-up editorial fashion portrait, upper-chest crop.  
**Prompt source:** Exact text supplied by the owner.  
**Evidence status:** Observed prompt text recovered; matching output and evaluation pending.

\`\`\`text
A close-up editorial fashion portrait of a young adult woman, framed from the upper chest. Her shoulders are turned slightly away from the camera while her face is directed toward the lens. Her gaze is intense and composed, looking just past the camera. Her expression is serious and relaxed, without a smile. Dark hair falls naturally around her face, with a few loose strands near the cheek. She wears a simple black structured jacket. The composition places her slightly to the right, leaving some negative space on the left. The background is a softly blurred dark grey architectural surface. Directional window light comes from the left, illuminating one side of her face while the other remains in gentle shadow. Visible natural skin texture, realistic facial proportions, understated editorial fashion photography.
\`\`\`

**Prompt characteristics worth tracking:** upper-chest crop; shoulders and face oriented differently; gaze just past the lens; simple styling; asymmetrical subject placement with negative space; directional window light; restrained description of natural skin texture.

#### QWEN21-PROMPT-004 — Sculptural product photograph: table lamp

**Task:** Contemporary product still life / advertising photograph.  
**Prompt source:** Exact text supplied by the owner.  
**Evidence status:** Observed prompt text recovered; matching output and evaluation pending.

\`\`\`text
A sculptural table lamp with a deep burgundy dome-shaped shade and a curved brushed aluminum stem. The lamp stands alone on a pale limestone pedestal, slightly off-centre in the frame. Its silhouette is clean and distinctive, with a smooth matte shade contrasting against the subtly reflective metal. Soft directional studio light comes from the upper left, creating a gentle highlight along the metal curve and a defined shadow on the pedestal. The background is a warm muted grey, seamless and uncluttered. Contemporary product photography, restrained composition, realistic material rendering and precise reflections. No additional objects, no text, no logos.
\`\`\`

**Prompt characteristics worth tracking:** one isolated product; distinct material contrast between matte burgundy shade and brushed aluminum stem; pale limestone support; off-centre placement; controlled studio light; clear exclusions against props, text, and logos.

### 9.4 Prompt-to-output matching still required

The owner has now supplied exact prompt text for:
- an activewear campaign with a full-length model and left-side advertising space (Section 9.2);
- a Swiss-modernist-inspired geometric exhibition poster (Section 9.3);
- a close-up editorial fashion portrait (Section 9.3);
- an isolated sculptural table-lamp product photograph (Section 9.3).

Do not assume these four prompts map one-to-one onto the four earlier observation rows. In particular:
- the earlier observation of a designer poster with a fashion figure is not the same described task as the geometric FORM / MOTION poster;
- the activewear prompt includes full-body framing and an explicit support-foot instruction, but it has not yet been established which generated image/run it belongs to;
- the portrait and table-lamp prompts may correspond to earlier successful portrait and product tests, but the output associations still need confirmation.

When the matching images or run history become available, link each prompt to its output and record the actual result. Until then, these are exact recovered prompt examples with incomplete run metadata, not fully validated recipes.

### 9.5 Required complete test record format

For each future test, include:
- test ID and date;
- exact checkpoint and model files;
- ComfyUI/PyTorch versions;
- task mode;
- full prompt as actually submitted to the base model;
- reference images and their order/roles, if any;
- width, height, steps, CFG, sampler, scheduler, seed, and precision;
- whether Prompt Enhancer was enabled (normally **off** for the owner's baseline);
- output and a concise result assessment;
- what worked, what failed, and what changed in the next run;
- evidence status: Observed or Validated.

A test without its exact prompt may be logged as an observation, but it is not a reusable prompt example.

### 9.6 Official examples are not owner validation

The official QwenLM repository contains examples of:
- T2I generation from a short natural-language prompt;
- complex educational poster generation with detailed layout and typography;
- editing a yacht sketch into a photorealistic yacht image;
- multi-reference composition;
- transparent RGBA generation.

Use these examples to understand documented task modes. Do not label them as tests run by the owner.

## 10. Instructions to the AI assistant using this file

When this file is supplied:

1. Read the complete document before composing a prompt or suggesting settings.
2. Confirm whether the user requests T2I, single-image editing, multi-reference composition, or transparent RGBA output.
3. Confirm that the target is Qwen-Image-2.1 base, not Turbo or Pro. Do not transfer Turbo's 8-step schedule.
4. For the owner's current T2I workflow, start from the BF16 model files and UI values in Section 6.3 unless the user says the workflow has changed.
5. Write natural-language prompts. Use the recommended structure as a flexible guide, not a rigid template.
6. Match prompt length to image complexity. Do not impose a universal word count or a fixed 20-sentence structure.
7. Do not apply the Prompt Enhancer's internal system prompt to the base model. Assume Prompt Enhancer is off unless the user explicitly says it is enabled.
8. Preserve all user-specified text, objects, counts, colors, positions, identity details, and reference roles.
9. When people or products are supplied by reference, do not invent or replace their identity-defining features.
10. For full-body compositions, clarify the framing and explicitly protect important limbs or the entire subject from accidental cropping when that matters.
11. For image edits, separate what changes from what must be preserved.
12. For multiple references, retain their supplied order and assign roles clearly in natural language. Do not invent special syntax.
13. For RGBA generation, use the official transparency prompt wrapper and ensure the output format preserves alpha.
14. With CFG=1 in the owner's current workflow, do not rely on the negative prompt to exclude content. Put critical exclusions into the positive description.
15. Do not present unverified language behavior, sampler settings, parameter ranges, or reference semantics as facts.
16. Separate Official, Observed, Validated, Hypothesis, and Unknown claims.
17. If the prompt or result is uncertain, propose a small controlled test and state what variable it is intended to isolate.
18. Do not ask for details already present in the user's brief, attached references, or current conversation.

The goal is not to produce the longest possible prompt. The goal is to translate the user's requested image into a clear, complete, model-appropriate description while preserving the user's intent.

## 11. Open questions and items to verify

1. Recover and store the exact improved prompt used in the successful designer-poster revision.
2. Recover the exact prompts and run settings for the product photograph and advertising portrait tests.
3. Compare concise and detailed prompts on the same subject while keeping model, seed, and settings fixed.
4. Compare Russian and English prompts under otherwise identical conditions.
5. Test exact text rendering in Cyrillic and Latin, including punctuation and multi-line layouts.
6. Compare CFG=1 with a controlled higher-CFG test before giving any negative-prompt recommendation.
7. Compare 25 and 40 steps on the owner's BF16 workflow with identical prompts and seeds.
8. Compare 1024 and official native-2K sizes on the owner's local hardware, including memory and quality observations.
9. Validate image-reference role separation and ordering in the local multi-reference workflow.
10. Test the image-editing workflow, including what remains unchanged after a localized edit.
11. Test RGBA generation and inspect the saved PNG alpha channel.
12. Record which ComfyUI nodes and input formats are required for local editing, masks, circles, and multi-image references.
13. Determine whether any language-specific prompt changes are supported by repeatable results rather than assumption.

## 12. Change history

| Date | Model/version | Change | Evidence/source |
|---|---|---|---|
| 2026-12-24 | Qwen-Image-2.1 base | Initial model-specific research draft; official sources checked; owner workflow inspected; initial owner observations recorded as incomplete | QwenLM README, Hugging Face model card, Qwen release blog, Comfy-Org workflow templates, owner-provided workflow JSON |
