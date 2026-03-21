# T016 — Video Generation Flow

## Metadata
- **Phase**: 4 — Animation Video Generation
- **Complexity**: Medium
- **Agent**: cli agent
- **Depends On**: T002, T003, T005, T013, T015
- **Blocks**: T017
- **Branch**: feat/T016-video-generation-flow

## Objective
Build the interactive CLI flow for Phase 2 of the AnimationForge pipeline — loading the game plan and character bible from the session, presenting the animation prompt plan with cost estimates, running the video generation orchestrator with a Rich progress dashboard, and handling failures with retry options.

## Requirements
- **Interactive CLI flow** (Phase 2 of pipeline):
  1. Load `GamePlan` and `CharacterBible` from session (validate both exist, error if missing)
  2. Display animation prompt plan in a Rich table with columns: Animation ID | View | Duration | Estimated Cost
  3. Show total estimated cost (sum of all `duration * $0.05/sec`), ask for user confirmation to proceed
  4. Run video generation orchestrator with Rich progress dashboard (live status per video)
  5. Display results summary: table of successful / failed / skipped animations with costs
  6. For failed animations: prompt user to retry failed videos or skip them
  7. Save final `video_manifest.json` to session
  8. Display total cost spent for the session (images + videos cumulative)
- **CLI flags**:
  - `--skip-confirmation` — bypass the cost confirmation prompt, proceed directly to generation
  - `--videos DIR` — provide a directory of pre-existing video files to skip generation entirely; videos matched to animations by filename convention (`{anim_id}.mp4`)
- **Error handling**:
  - If session is missing game plan or character bible, display clear error with instructions to run the character designer flow first
  - If `--videos` directory is provided but files don't match expected animation IDs, warn about unmatched animations

## Implementation Notes
- Register this flow as a Click command/group under the main CLI entry point, following the pattern from T013
- The cost estimate table should clearly show per-animation and total costs before any API calls are made
- For top-down RPG, the table will have 4 rows per animation (one per direction) — group them visually or show a subtotal per animation
- The Rich progress dashboard from the orchestrator (T015) should be the primary display during generation — this flow just wraps it with pre/post steps
- When `--videos` is used, still generate the manifest by scanning the provided directory and mapping files to animation IDs
- The retry prompt after failures should show which animations failed and their error reasons, then offer: (R)etry all failed / (S)elect which to retry / (C)ontinue without retrying
- Cumulative session cost should include costs from the character designer phase (T013) — read from session metadata
- Consider showing a "point of no return" warning before starting generation, since video generation costs can be significant

## Acceptance Criteria
- [ ] Loads game plan and character bible from session; errors clearly if either is missing
- [ ] Displays prompt plan table with animation ID, view, duration, and estimated cost
- [ ] Shows total estimated cost and requires confirmation before proceeding
- [ ] Video generation runs with Rich progress dashboard showing real-time status
- [ ] Results summary shows success/fail/skip counts with per-animation costs
- [ ] Failed animations trigger retry prompt with retry/select/continue options
- [ ] `video_manifest.json` saved to session after completion
- [ ] Total session cost (images + videos) displayed at end
- [ ] `--skip-confirmation` bypasses cost confirmation
- [ ] `--videos DIR` loads pre-existing videos and skips generation
- [ ] Unmatched video files in `--videos` directory produce clear warnings

## Files
- `animation_forge/cli/video_flow.py` — Video generation CLI flow
- `tests/cli/test_video_flow.py` — Tests with mocked orchestrator and prompts
