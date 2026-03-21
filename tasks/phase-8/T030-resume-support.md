# T030 — Resume Support

## Metadata
- **Phase**: 8 — Integration & Polish
- **Complexity**: Medium
- **Agent**: pipeline
- **Depends On**: T002, T029
- **Blocks**: T032
- **Branch**: feat/T030-resume-support

## Objective
Implement a `resume` command that detects previous sessions and continues the pipeline from the last completed phase, enabling recovery from interruptions without re-running expensive AI generation phases.

## Requirements
- **`resume` command**: load `session_config.json` from a previous session, determine the last completed phase, and resume from the next phase
- **Session detection**: scan `output/` directory for `session_*` subdirectories, display a numbered list for user selection
  - Show per session: character name, game type, phases completed (e.g., "0-4 of 0-7"), last modified date
  - Sort by last modified (most recent first)
  - If only one session exists, auto-select it with a confirmation prompt
- **Phase dependency check**: before resuming, verify all prerequisite artifacts exist on disk for the next phase
  - Phase 3 needs: video files in `videos/`
  - Phase 4 needs: raw frames in `frames/raw/`
  - Phase 5 needs: background-removed frames in `frames/clean/`
  - Phase 6 needs: segmented frames in `frames/segmented/`
  - Phase 7 needs: refined frames in `frames/refined/` (or clean frames if no refinement)
  - Display missing artifacts clearly if dependency check fails
- **Partial phase completion handling**:
  - Detect partially completed phases: e.g., phase 3 extracted 8/12 videos before crash
  - Offer three options via Rich prompt: `[R]etry` (re-run the phase from scratch), `[S]kip` (mark as complete, move to next), `[A]bort` (exit)
  - Detection heuristic: phase is in `phases_completed` but expected output count doesn't match session metadata
- **`--session` flag**: provide a direct path to a session directory, skip session selection
- **`--from-phase` flag**: force restart from a specific phase number, re-running that phase and all subsequent phases
  - Warn the user that this will overwrite existing output for those phases
  - Require confirmation before proceeding
- **Session summary on resume**: display a Rich panel with:
  - Character name and game type
  - Phases completed (with names, not just numbers)
  - Total cost so far
  - Last run date and elapsed time of previous run
  - Next phase to execute

## Implementation Notes
- Session directories follow the convention `output/session_{character}/` with a `session_config.json` inside
- Use the session manager from T002 to load/save session state — don't duplicate session logic
- `--from-phase` should update `session.phases_completed` to remove the specified phase and all later phases before passing to the orchestrator
- The resume command internally calls the same orchestrator from T029 — it just sets up the session and starting phase, then delegates
- Artifact existence checks should use `Path.exists()` and `len(list(Path.glob("*.png")))` — not just directory existence
- All paths via `pathlib.Path` — no `os.path`
- Rich `Prompt.ask` for interactive session selection and retry/skip/abort choices

## Acceptance Criteria
- `animation-forge resume` scans `output/` and lists available sessions
- Selecting a session displays a summary and resumes from the correct next phase
- `--session /path/to/session` loads that session directly without scanning
- `--from-phase 4` re-runs phases 4-7 after confirmation, preserving phases 0-3 results
- Phase dependency check catches missing artifacts and displays which files are expected
- Partial phase completion is detected and user is offered retry/skip/abort
- Session with all phases completed displays "Pipeline already complete" message
- Resume produces the same final output as an uninterrupted full run

## Files
- `animation_forge/commands/resume.py` (create)
- `animation_forge/main.py` (modify — add `resume` command)
- `tests/commands/test_resume.py` (create)
