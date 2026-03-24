# T013 — Character Designer Flow

## Metadata
- **Phase**: 3 — Character Designer
- **Complexity**: Medium
- **Agent**: cli agent
- **Depends On**: T002, T003, T005, T011, T012
- **Blocks**: T016
- **Branch**: feat/T013-character-designer-flow

## Objective
Build the interactive CLI flow for the character design phase of the AnimationForge pipeline — guiding the user through character concept creation, bible construction, prompt generation and display, and reference image import, all with Rich-powered UI. No API calls are made; the user generates images manually in Grok's web UI.

## Requirements
- **Interactive CLI flow**:
  1. Show character concept questionnaire with Rich prompts (name, role, physical traits, wardrobe, art style)
  2. Build `CharacterBible` from user responses using the bible builder (T011)
  3. Display bible summary in a Rich panel for user confirmation (allow edit/redo)
  4. Generate image prompts using the prompt generator engine via T012
  5. Display all prompts in Rich panels with copy-friendly formatting
  6. Show instructions: "Copy these prompts into Grok, generate your character images"
  7. Wait for user: "Enter the path to your selected reference image:"
  8. Validate and import the reference image via T012's import logic
  9. Save `CharacterBible` + selected reference path to session
- **CLI flags**:
  - `--character NAME` — pre-set character name, skip the name prompt
  - `--bible PATH` — load an existing `character_bible.json` file, skip questionnaire entirely (jump to step 3 for confirmation)
  - `--reference PATH` — provide reference image path directly, skip prompt display and image input steps (jump straight to validation and import)
- **Rich UI**:
  - Questionnaire uses `rich.prompt.Prompt` and `rich.prompt.Confirm` for interactive inputs
  - Bible summary in `rich.panel.Panel` with `rich.table.Table` inside
  - Image prompts in numbered `rich.panel.Panel` elements with clear copy-friendly text
  - Instructions displayed in a highlighted info panel

## Implementation Notes
- Use `rich.prompt.Prompt` and `rich.prompt.Confirm` for interactive inputs
- The questionnaire should have sensible flow: name → role → physical description (height, build, skin, hair, eyes, marks) → wardrobe (outfit, armor, weapons, accessories, colors) → personality keywords
- For physical description and wardrobe, consider offering genre-suggested defaults that the user can accept or override
- Bible summary panel should use `rich.panel.Panel` with `rich.table.Table` inside for clean formatting
- When `--bible` is provided, validate the JSON against `CharacterBible` schema before proceeding
- When `--reference` is provided, skip steps 4-7 entirely — go directly to validation and session save
- Session persistence uses the session manager from T003 — store bible path and selected reference path
- Register this flow as a Click command/group under the main CLI entry point
- If the user provides an invalid reference image path, re-prompt with a clear error (don't crash the flow)

## Acceptance Criteria
- [ ] Questionnaire collects all `CharacterBible` fields with Rich prompts
- [ ] Bible summary displays correctly in Rich panel with all fields visible
- [ ] User can confirm or re-edit the bible before proceeding
- [ ] Image prompts display in numbered Rich panels with copy-friendly text
- [ ] Instructions panel clearly tells user to copy prompts into Grok's web UI
- [ ] File path input accepts and validates reference image path
- [ ] Bible and selected reference are saved to session
- [ ] `--character` flag pre-sets name and skips name prompt
- [ ] `--bible` flag loads existing JSON and skips to confirmation step
- [ ] `--reference` flag provides image path directly, skips prompt display and input steps
- [ ] Invalid reference paths produce clear error and re-prompt
- [ ] No API calls anywhere in this flow

## Files
- `animation_forge/cli/character_flow.py` — Character designer CLI flow
- `animation_forge/cli/prompts.py` — Rich prompt helpers for questionnaire (if not already from T005)
- `tests/cli/test_character_flow.py` — Tests with mocked prompts and file inputs
