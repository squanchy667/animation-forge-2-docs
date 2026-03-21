# T013 — Character Designer Flow

## Metadata
- **Phase**: 3 — Character Designer
- **Complexity**: Medium
- **Agent**: cli agent
- **Depends On**: T002, T003, T005, T009, T011, T012
- **Blocks**: T016
- **Branch**: feat/T013-character-designer-flow

## Objective
Build the interactive CLI flow for Phase 1 of the AnimationForge pipeline — guiding the user through character concept creation, bible construction, reference image generation, and image selection, all with Rich-powered UI and running cost tracking.

## Requirements
- **Interactive CLI flow** (Phase 1 of pipeline):
  1. Show character concept questionnaire with Rich prompts (name, role, physical traits, wardrobe, art style)
  2. Build `CharacterBible` from user responses using the bible builder
  3. Display bible summary in a Rich panel for user confirmation (allow edit/redo)
  4. Generate reference images via the reference image generator (show progress with cost tracking)
  5. Display generated images — show file paths and attempt to open in default system viewer (`open` on macOS, `xdg-open` on Linux)
  6. User selects best reference image via numbered selection prompt
  7. Save `CharacterBible` + selected reference path to session
- **CLI flags**:
  - `--character NAME` — pre-set character name, skip the name prompt
  - `--bible PATH` — load an existing `character_bible.json` file, skip questionnaire entirely (jump to step 3 for confirmation)
- **Cost display**: show running cost total in the Rich status bar, updated after each API call

## Implementation Notes
- Use `rich.prompt.Prompt` and `rich.prompt.Confirm` for interactive inputs
- The questionnaire should have sensible flow: name → role → physical description (height, build, skin, hair, eyes, marks) → wardrobe (outfit, armor, weapons, accessories, colors) → personality keywords
- For physical description and wardrobe, consider offering genre-suggested defaults that the user can accept or override
- Bible summary panel should use `rich.panel.Panel` with `rich.table.Table` inside for clean formatting
- Image viewer opening is best-effort — catch `FileNotFoundError` / `subprocess` errors silently
- When `--bible` is provided, validate the JSON against `CharacterBible` schema before proceeding
- Session persistence uses the session manager from T003 — store bible path and selected reference path
- If image generation fails partway through, show what succeeded and offer to continue with available images or retry failed batches
- Register this flow as a Click command/group under the main CLI entry point

## Acceptance Criteria
- [ ] Questionnaire collects all `CharacterBible` fields with Rich prompts
- [ ] Bible summary displays correctly in Rich panel with all fields visible
- [ ] User can confirm or re-edit the bible before proceeding
- [ ] Reference images generate with visible progress bar and cost tracking
- [ ] File paths of generated images are displayed; system viewer opens on supported platforms
- [ ] Numbered selection prompt allows choosing the primary reference image
- [ ] Bible and selected reference are saved to session
- [ ] `--character` flag pre-sets name and skips name prompt
- [ ] `--bible` flag loads existing JSON and skips to confirmation step
- [ ] Running cost total is displayed and updated after each API call
- [ ] Partial generation failures are handled gracefully with retry option

## Files
- `animation_forge/cli/character_flow.py` — Character designer CLI flow
- `animation_forge/cli/prompts.py` — Rich prompt helpers for questionnaire (if not already from T005)
- `tests/cli/test_character_flow.py` — Tests with mocked prompts and API calls
