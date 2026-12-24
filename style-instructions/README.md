# AI style instructions

This directory contains the detailed, model-agnostic instructions that explain how an AI assistant should understand and apply each visual style.

## How the files are used

When preparing a generation prompt, provide the AI assistant with **two separate instruction files**:

1. The selected style instruction from this directory — defines the visual language and how to communicate it.
2. The exact target model/task-mode instruction from `models/` — defines the model's prompt format, reference handling, controls, settings, and workflow.

The user's brief and project references remain the source of the actual subject, identity, action, setting, objects, and story. Neither instruction file should invent those details.

## Files

- [VS-001 — PHOTOREALISM](VS-001-photorealism.md) — model-agnostic photographic rendering principles for still images and video; cross-model validation is pending.

These files are not Telegram cards. The matching human-facing Telegram card is stored in `data/cards/` and links to the corresponding file here.
