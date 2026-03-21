# T012 — Reference Image Generator

## Metadata
- **Phase**: 3 — Character Designer
- **Complexity**: High
- **Agent**: api agent
- **Depends On**: T010, T011
- **Blocks**: T013, T015
- **Branch**: feat/T012-reference-image-generator

## Objective
Take a `CharacterBible` and game type as input, generate optimized Grok image prompts per game genre, produce multiple reference images via the Grok API client, and let the user select the best reference image to serve as the visual anchor for all subsequent video generation.

## Requirements
- **Prompt templates per game type**:
  - **Platformer**: `"2D game character sprite, side view, [bible description], solid bright green background, full body, pixel art style, centered in frame"`
  - **Top-Down RPG**: `"2D game character sprite, front facing, [bible description], solid bright green background, full body, top-down RPG style, 3/4 view"`
  - **Card/Battler**: `"2D game character portrait, front facing, [bible description], solid bright green background, waist-up, detailed painted style, dramatic lighting"`
- **Image generation**: 4 images per view using `grok-imagine-image-pro` at 2k resolution, 3:4 aspect ratio
- **Views generated** (genre-dependent):
  - **All genres**: front reference (T-pose or neutral stance), front action pose
  - **Platformer only**: side view (profile)
  - **Top-Down RPG only**: back view
- **Download**: all generated images saved to `session/references/` directory with naming convention `{view}_{index}.png`
- **Selection**: return list of image paths for user selection; selected image stored as `primary_reference` in session
- **Cost display**: show per-batch and cumulative cost after each generation round

## Implementation Notes
- `[bible description]` is the output of `CharacterBible.to_prompt()` — inserted verbatim, no modification
- Always include "solid bright green background" in prompts — this is critical for the background removal pipeline in later phases
- "centered in frame" helps avoid cropped characters at image edges
- Generate views sequentially (not in parallel) to stay well within the 300 RPM image limit
- Each view generates 4 candidates (n=4), so platformer generates 3 views x 4 = 12 images, top-down generates 3 views x 4 = 12 images, card/battler generates 2 views x 4 = 8 images
- File naming: `front_neutral_01.png`, `front_neutral_02.png`, `front_action_01.png`, `side_01.png`, etc.
- The selected primary reference image path is saved to session metadata for use by the video generation phase (T015)
- Consider adding a negative prompt suffix if the API supports it: "no text, no watermark, no frame border"

## Acceptance Criteria
- [ ] Prompt templates match the specified format for each game type exactly
- [ ] Correct views are generated per genre (platformer: front+action+side, top-down: front+action+back, card: front+action)
- [ ] 4 images generated per view at 2k resolution with 3:4 aspect ratio
- [ ] All images downloaded to `session/references/` with correct naming convention
- [ ] Returns list of all generated image paths grouped by view
- [ ] Selected primary reference is persisted to session metadata
- [ ] Cost tracking displays per-batch and cumulative totals
- [ ] "solid bright green background" appears in every generated prompt

## Files
- `animation_forge/character/reference_generator.py` — Prompt building and generation orchestration
- `animation_forge/character/prompt_templates.py` — Genre-specific prompt template strings
- `tests/character/test_reference_generator.py` — Unit tests with mocked Grok client
