# T009 — Game Definition Flow

## Metadata
- **Phase**: 2 — Game Definition
- **Complexity**: Medium
- **Agent**: cli
- **Depends On**: T002, T003, T005, T007, T008
- **Blocks**: T013
- **Branch**: feat/T009-game-definition-flow

## Objective
Wire together the game type selection, research, and game plan generation into an interactive CLI flow that guides the user from "what kind of game?" to a confirmed, saved GamePlan.

## Requirements
- **Game definition phase handler** (`animation_forge/phases/game_definition.py`):
  - `async run_game_definition(session: SessionV2, options: RunOptions) -> GamePlan` — orchestrates the full flow
  - Steps:
    1. **Game type selection**: show numbered menu of available game types (from registry) in a Rich table with columns: #, Type, Canvas, FPS, Perspective, Animations Count
    2. **Inspiration game input**: prompt "What game inspires this character's style?" with free text input; show examples per genre (e.g., platformer → "Hollow Knight, Celeste, Dead Cells")
    3. **Game research**: run `GameResearcher.research_game()` with a Rich progress spinner; display "Researching {game_name} animation specs..."
    4. **Research results display**: show results in a Rich panel with: game name, genre, sprite size, FPS, art style, confidence score (color-coded: green >0.7, yellow 0.3-0.7, red <0.3), and list of found animations
    5. **Game plan generation**: call `GamePlanGenerator.generate()` with game type + research results
    6. **Comparison table**: show the `generate_comparison()` table — defaults vs research vs final
    7. **Summary panel**: show total animations, total frames, estimated videos, estimated cost
    8. **Confirmation**: ask "Proceed with this game plan?" with options: [Y]es, [E]dit animations, [R]e-research, [C]ancel
    9. **Save**: write `game_plan.json` to session, mark phase as started/complete
  - **Edit animations sub-flow** (if user selects Edit):
    - Show animation list with numbers
    - Allow user to: change frame count, toggle loop, remove animation, add custom animation
    - Re-display comparison table after edits
    - Return to confirmation prompt
- **Flag handling**:
  - `--genre` / `-g`: skip step 1, use provided game type directly
  - `--skip-research`: skip steps 2-4, go straight to game plan with defaults only
  - `--inspiration` / `-i`: skip step 2, use provided game name
  - `--dry-run`: show the plan but don't save to session or advance pipeline
- **Error handling**:
  - If research fails: show warning, offer to continue with defaults or retry
  - If user cancels: raise `PipelineCancelledError` (handled by CLI to exit cleanly)
  - If session already has a game plan: ask "A game plan already exists. Overwrite? [y/N]"

## Implementation Notes
- This is the first phase the user interacts with after `animation-forge run` — it sets the tone for the entire experience
- Keep the flow conversational but efficient — don't over-prompt; use sensible defaults
- The game type menu should show a brief description for each type to help users choose:
  - Platformer: "Side-scrolling action (Hollow Knight, Celeste, Dead Cells)"
  - Top-Down RPG: "Overhead perspective (Stardew Valley, Pokémon, Zelda)"
  - Card/Battler: "Front-facing combat cards (Slay the Spire, Monster Train)"
- Research step should have a timeout: if research takes >30 seconds, offer to skip
- The comparison table is the key trust-building moment — make it visually clear where data comes from
- For the edit sub-flow, keep it simple: numbered list → pick number → edit field → confirm
- Session integration: `mark_phase_started(session, "game_definition")` at the top, `mark_phase_complete(session, "game_definition")` at the end, `save_session()` after each meaningful step (so interrupt/resume works)
- If `--phases` was used and doesn't include this phase, skip entirely (return existing game plan from session)
- The `PipelineCancelledError` should be a custom exception in `animation_forge/utils/exceptions.py`

## Acceptance Criteria
- Running `animation-forge run -c "test_char"` shows the game type menu with 3 options
- Selecting a game type shows the inspiration game prompt with genre-appropriate examples
- Research runs with a progress spinner and displays results in a formatted panel
- The comparison table shows defaults vs research vs final plan with color-coded sources
- Cost estimate panel shows image, video, and API cost breakdown
- Typing "y" at confirmation saves game_plan.json and advances to the next phase
- Typing "e" at confirmation enters the edit sub-flow
- Typing "c" at confirmation exits cleanly with a message
- `--genre platformer_2d` skips the game type menu
- `--skip-research` skips research and uses defaults only
- `--dry-run` shows the plan but doesn't save
- If research fails, a warning is shown and the user can continue with defaults
- Session is saved after each step (interrupt at step 4 → resume picks up at step 4)
- Re-running on a session with an existing game plan asks for overwrite confirmation

## Files
- `animation_forge/phases/game_definition.py` (create)
- `animation_forge/utils/exceptions.py` (create)
- `animation_forge/commands/run.py` (modify — wire game definition phase into run command)
