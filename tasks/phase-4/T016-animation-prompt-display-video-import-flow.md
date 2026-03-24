# T016 — Animation Prompt Display + Video Import Flow

## Metadata
- **Phase**: 4 — Animation Video Generation
- **Complexity**: Medium
- **Agent**: cli agent
- **Depends On**: T002, T003, T005, T013, T014, T015
- **Blocks**: T017
- **Branch**: feat/T016-animation-prompt-display-video-import-flow

## Objective
Build the interactive CLI flow for the animation video phase of the AnimationForge pipeline — loading the game plan and character bible from the session, generating and displaying all animation video prompts for the user to copy into Grok's web UI, then importing the user-generated video files with validation and summary display.

## Requirements
- **Interactive CLI flow**:
  1. Load `GamePlan` and `CharacterBible` from session (validate both exist, error if missing with instructions to run character designer flow first)
  2. Generate animation video prompts using the animation prompt engine (T014)
  3. Display ALL prompts in Rich panels/table (one per animation):
     - Animation name as header
     - Full prompt text (copy-friendly, no syntax highlighting)
     - Recommended duration (e.g., "Set Grok duration slider to ~5 seconds")
     - Camera angle note (e.g., "Side view — for platformer sprite")
     - Motion tips (e.g., "Should show full walk cycle with arm swing")
  4. For top-down RPG: group directional variants under each animation header (4 prompts per animation)
  5. Show instruction panel: "Copy these prompts into Grok and generate videos for each animation. Save each video with the animation name (e.g., idle.mp4, walk.mp4)"
  6. Wait for user to provide video files:
     - Interactive mode: prompt for each animation's file path one by one
     - Or accept `--videos DIR` to point to a directory for bulk import
  7. Run video import manager (T015) to validate and import all provided videos
  8. Display import summary in Rich table: imported/missing/skipped animations with details
  9. Save `video_manifest.json` and update session state
- **CLI flags**:
  - `--videos DIR` — provide a directory of pre-existing video files for bulk import, skip interactive file prompts
  - `--prompts-only` — display prompts and exit without waiting for video import (useful for generating prompts to use later)
  - `--plan PATH` — load a custom `prompt_plan.json` (for users who edited prompts manually)
- **Error handling**:
  - If session is missing game plan or character bible, display clear error with instructions to run the character designer flow first
  - If `--videos` directory doesn't exist, display clear error
  - If bulk import has unmatched files, warn but continue with matched ones

## Implementation Notes
- Register this flow as a Click command/group under the main CLI entry point, following the pattern from T013
- For top-down RPG, the prompt display will have 4 rows per animation (one per direction) — group them visually under the animation name with a subtotal count
- Rich panels for prompts should use `highlight=False` to prevent Rich from colorizing the prompt text (makes copy-paste cleaner)
- The `--prompts-only` flag is useful workflow: user runs once to see prompts, generates videos over time, then runs again with `--videos` to import
- The `--plan` flag supports manual prompt editing: user exports prompts, tweaks them, then feeds the edited plan back
- When in interactive mode, show a progress indicator: "Importing video 3 of 8..."
- After import, if any animations are missing, offer the option to continue anyway or go back and provide more files
- Session state should track which phase has been completed (character design → video import → processing)

## Acceptance Criteria
- [ ] Loads game plan and character bible from session; errors clearly if either is missing
- [ ] Generates and displays all animation video prompts in Rich panels
- [ ] Each prompt panel shows: animation name, prompt text, duration recommendation, camera angle, motion tips
- [ ] Top-down RPG prompts are grouped by animation with directional variants
- [ ] Instruction panel clearly tells user to copy prompts into Grok and generate videos
- [ ] Interactive mode prompts for each animation's video file path
- [ ] `--videos DIR` loads video files from directory via bulk import
- [ ] Video import runs validation and displays summary in Rich table
- [ ] `video_manifest.json` saved to session after import
- [ ] `--prompts-only` flag displays prompts and exits without waiting for import
- [ ] `--plan PATH` flag loads custom prompt plan from file
- [ ] Missing/unmatched videos produce clear warnings but don't crash
- [ ] No API calls anywhere in this flow

## Files
- `animation_forge/cli/video_flow.py` — Animation prompt display + video import CLI flow
- `tests/cli/test_video_flow.py` — Tests with mocked prompt engine and import manager
