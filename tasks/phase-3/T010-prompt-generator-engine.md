# T010 — Prompt Generator Engine

## Metadata
- **Phase**: 3 — Character Designer
- **Complexity**: Medium
- **Agent**: pipeline agent
- **Depends On**: T001
- **Blocks**: T012, T014
- **Branch**: feat/T010-prompt-generator-engine

## Objective
Build the core prompt generation engine that constructs optimized Grok prompts for both image and video generation. The engine produces prompt strings following Grok best practices — it does NOT make any API calls. Prompts are displayed for the user to copy into Grok's web UI manually.

## Requirements
- **Prompt structure** follows Grok best practices order: Medium > Subject > Wardrobe > Environment > Lighting > Camera
- **Image prompt generation**:
  - Takes a `CharacterBible` and game type as input
  - Builds character reference prompts by inserting `CharacterBible.to_prompt()` verbatim into the template
  - Returns structured `ImagePrompt` objects with `prompt_text`, `view`, `notes_for_user`
- **Video prompt generation**:
  - Takes a `GamePlan`, `CharacterBible`, and game type as input
  - Builds animation video prompts combining character description + motion description + view + background
  - Returns structured `VideoPrompt` objects with `prompt_text`, `anim_id`, `duration_recommendation`, `notes_for_user`
- **Genre-aware prompt styles**:
  - **Platformer**: side view camera, horizontal motion emphasis, "solid bright green background"
  - **Top-Down RPG**: overhead / 3/4 view camera, directional variants (down, up, left, right), "solid bright green background"
  - **Card/Battler**: front view camera, dramatic lighting, upper body expressiveness
- **Prompt templates**: configurable templates stored in `config/prompt_templates/` as JSON files
  - `platformer.json`, `top_down_rpg.json`, `card_battler.json`
  - Each template defines: `image_template`, `video_template`, `default_view`, `background_instruction`, `style_suffix`
- **Key prompt rules** (encoded from Grok behavior):
  - Negative prompts do NOT work in Grok — always describe what you want, never what you don't want
  - Always include "solid bright green background" in video prompts for background removal pipeline
  - Character description from `CharacterBible.to_prompt()` is inserted verbatim in every prompt for visual consistency
  - Include "no camera movement, fixed camera angle" in video prompts to prevent unwanted pans
  - Include "smooth motion" in video prompts to reduce jittery AI artifacts
- **Output**: `PromptPlan` dataclass containing:
  - `prompts`: list of prompt objects (either `ImagePrompt` or `VideoPrompt`)
  - `game_type`: the genre used for template selection
  - `character_name`: for display purposes
  - `total_prompt_count`: count of all prompts generated
  - `notes`: list of general tips for the user (e.g., "Generate each prompt separately in Grok")

## Implementation Notes
- Use Python `dataclasses` for `ImagePrompt`, `VideoPrompt`, and `PromptPlan`
- Template loading: read JSON from `config/prompt_templates/` at engine init, cache in memory
- The engine should be stateless — given inputs, it produces the same prompts every time
- Keep individual prompt text under ~100 words to stay within Grok's effective prompt window
- `CharacterBible.to_prompt()` output is the most critical piece — it anchors character consistency across all prompts
- Prompt plan should be serializable to `prompt_plan.json` (human-readable, indented JSON) so users can manually tweak prompts before using them
- For top-down RPG, video prompts generate 4 directional variants per animation — document the multiplier clearly in the plan's notes
- The `notes_for_user` field on each prompt should contain practical tips: recommended Grok settings, aspect ratio, duration slider position

## Acceptance Criteria
- [ ] Image prompts follow the Medium > Subject > Wardrobe > Environment > Lighting > Camera structure
- [ ] Video prompts include character description + motion description + view + green background + smooth motion
- [ ] Genre-specific templates produce correct view angles and styles per game type
- [ ] Prompt templates are loaded from `config/prompt_templates/` JSON files
- [ ] No negative prompts appear in any generated prompt text
- [ ] "solid bright green background" appears in every video prompt
- [ ] Character bible description is inserted verbatim (no modification) in every prompt
- [ ] `PromptPlan` serializes to human-readable `prompt_plan.json`
- [ ] Top-down RPG correctly generates 4 directional variants per animation
- [ ] Each prompt includes `notes_for_user` with practical Grok usage tips
- [ ] No API calls, no `xai_sdk`, no `httpx`, no network dependencies anywhere in this module

## Files
- `animation_forge/prompts/engine.py` — Main `PromptGeneratorEngine` class
- `animation_forge/prompts/__init__.py` — Package exports
- `animation_forge/prompts/models.py` — `ImagePrompt`, `VideoPrompt`, `PromptPlan` dataclasses
- `animation_forge/prompts/template_loader.py` — JSON template loader from `config/prompt_templates/`
- `config/prompt_templates/platformer.json` — Platformer prompt templates
- `config/prompt_templates/top_down_rpg.json` — Top-down RPG prompt templates
- `config/prompt_templates/card_battler.json` — Card/Battler prompt templates
- `tests/prompts/test_engine.py` — Unit tests for prompt generation across all genres
- `tests/prompts/test_template_loader.py` — Unit tests for template loading and validation
