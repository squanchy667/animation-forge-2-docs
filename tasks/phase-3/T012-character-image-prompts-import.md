# T012 — Character Image Prompts + Import

## Metadata
- **Phase**: 3 — Character Designer
- **Complexity**: Medium
- **Agent**: pipeline agent
- **Depends On**: T010, T011
- **Blocks**: T013
- **Branch**: feat/T012-character-image-prompts-import

## Objective
Take a `CharacterBible` and game type as input, generate optimized Grok image prompts per game genre using the prompt generator engine, display them in copy-friendly Rich panels for the user to manually generate in Grok's web UI, then accept and validate the user-provided image files for use as character references.

## Requirements
- **Prompt generation** using the prompt generator engine (T010):
  - **Platformer**: `"2D game character sprite, side view, [bible description], solid bright green background, full body, centered"`
  - **Top-Down RPG**: `"2D game character sprite, front facing, [bible description], solid bright green background, 3/4 view"`
  - **Card/Battler**: `"2D game character portrait, front facing, [bible description], dramatic lighting, detailed"`
- **Multiple view prompts** (genre-dependent):
  - **All genres**: front reference (T-pose or neutral stance), action pose
  - **Platformer**: + side view (profile)
  - **Top-Down RPG**: + back view
- **Prompt display**: show each prompt in a Rich panel with:
  - Clear prompt text (easy to select and copy)
  - View name as panel title (e.g., "Front Reference", "Side View")
  - Notes for user: recommended aspect ratio, Grok settings tips
  - Numbered prompts for easy reference
- **Image import**: after user generates images in Grok:
  - Prompt user to enter file path for their selected reference image
  - Support multiple image paths (one per view) or a single selected reference
  - Validate each provided image:
    - File exists on disk
    - Is PNG or JPG format (check extension and magic bytes)
    - Has reasonable dimensions (at least 256x256, warn if below 512x512)
  - Copy selected reference image to `session/references/selected_reference.png`
  - Save all provided images to `session/references/` with view-based naming
- **Prompt persistence**: save all generated prompts to `session/prompts/image_prompts.json` for reference

## Implementation Notes
- `[bible description]` is the output of `CharacterBible.to_prompt()` — inserted verbatim, no modification
- Always include "solid bright green background" in prompts — this is critical for the background removal pipeline in later phases
- "centered in frame" helps avoid cropped characters at image edges
- Rich panels should use `rich.panel.Panel` with syntax highlighting disabled for easy copy-paste
- Consider using `rich.console.Console.print()` with `highlight=False` to prevent Rich from colorizing parts of the prompt text
- File validation should use `imghdr` or Pillow to verify actual image format, not just extension
- The selected primary reference image path is saved to session metadata for use by the video generation phase
- If user provides a path that doesn't exist, show a clear error and re-prompt (don't crash)

## Acceptance Criteria
- [ ] Prompt templates match the specified format for each game type
- [ ] Correct views are generated per genre (platformer: front+action+side, top-down: front+action+back, card: front+action)
- [ ] Prompts display in Rich panels with copy-friendly formatting
- [ ] Each prompt panel includes view name, prompt text, and user notes
- [ ] File path input accepts and validates user-provided image paths
- [ ] Image validation checks: file exists, is PNG/JPG, has reasonable dimensions
- [ ] Selected reference image is copied to `session/references/selected_reference.png`
- [ ] All prompts saved to `session/prompts/image_prompts.json`
- [ ] "solid bright green background" appears in every generated prompt
- [ ] Invalid file paths produce clear error messages and re-prompt (no crash)
- [ ] No API calls, no `xai_sdk`, no network dependencies anywhere in this module

## Files
- `animation_forge/character/image_prompts.py` — Prompt generation and display logic
- `animation_forge/character/image_import.py` — Image file validation and import logic
- `animation_forge/character/prompt_templates.py` — Genre-specific prompt template strings
- `tests/character/test_image_prompts.py` — Unit tests for prompt generation per genre
- `tests/character/test_image_import.py` — Unit tests for image validation and import
