# AI style instructions

This directory contains detailed, model-agnostic instructions that explain how an AI assistant should understand and apply each visual style.

## How the files are used

For generation, provide the AI assistant with:
- the selected style instruction from this directory — defines the visual language and how to communicate it;
- the separate instruction for the exact target model and task mode from `models/` — defines the model's prompt format, reference handling, controls, settings, and workflow.

The user's brief and project references remain the source of the actual subject, identity, action, setting, objects, and story.

Illustrative images accompanying a style card in Telegram are only there to help people recognize and understand the style. They are not model-input references. Do not pass them to a generation model unless the user separately and explicitly chooses one as a reference for the current project.

## Files

- [VS-001 — PHOTOREALISM](VS-001-photorealism.md) — model-agnostic photographic rendering principles for still images and video; cross-model validation is pending.

These files are not Telegram cards. The matching human-facing Telegram card is stored in `data/cards/` and contains the single link to the corresponding file here.
