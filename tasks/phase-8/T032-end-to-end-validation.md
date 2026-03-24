# T032 — End-to-End Validation

## Metadata
- **Phase**: 8 — Integration & Polish
- **Complexity**: High
- **Agent**: integration
- **Depends On**: T029, T030, T031
- **Blocks**: —
- **Branch**: feat/T032-end-to-end-validation

## Objective
Build a comprehensive validation suite that tests the full pipeline flow for all three game types, verifying session persistence, artifact integrity, and output correctness using dry-run mode with test fixture videos instead of requiring user-provided files.

## Requirements
- **Validation suite for all 3 game types**:
  - **Platformer flow**: game definition → character design → 12 animations (idle, run, jump, fall, attack, hurt, death, crouch, dash, wall_slide, climb, land) → refinement (128x256 canvas) → export
  - **Top-Down RPG flow**: game definition → character design → 6 animations × 4 directions (idle, walk, attack, cast, hurt, death × down/left/right/up) → export
  - **Card/Battler flow**: game definition → character design → 7 animations (idle, attack, special, block, hurt, death, victory) → export
- **Validation checks per flow**:
  - **Session persistence**: interrupt pipeline at each phase boundary (simulate via `--phases` flag), resume successfully, final output matches uninterrupted run
  - **Config loading**: all 3 game type configs, refinement profiles, and animation requirements load without errors
  - **Frame counts**: refined frame counts match `target_frames` from the active refinement profile for each animation
  - **Canvas consistency**: every frame within an animation set has the exact same (width, height) dimensions
  - **Spritesheet validity**: correct grid layout (columns × rows ≥ frame_count), no fully-transparent non-trailing cells (empty cells only in the last row's tail)
  - **ZIP integrity**: open ZIP with `zipfile.ZipFile`, verify all expected files are present per the spec structure, verify no extra unexpected files
  - **Metadata accuracy**: `metadata.json` animation entries match actual spritesheet properties (frame count, columns, rows, cell size)
  - **Prompt generation**: image and video prompts generated correctly per game type
  - **Import guide**: `IMPORT_GUIDE.md` contains correct cell sizes and animation table matching metadata
- **`--dry-run` flag**: use sample test videos instead of requiring user-provided files
  - Phases 0-2 load pre-built fixtures instead of requiring interactive input
  - Fixture data: pre-generated session config, character bible, and sample video files
  - Processing phases (3-7) run normally on the fixture videos
- **Test fixtures** in `tests/fixtures/`:
  - `platformer_sample.mp4` — short (2-3 second) synthetic video with a moving sprite-like shape on green background
  - `rpg_sample.mp4` — short synthetic video with top-down character movement on green background
  - `battler_sample.mp4` — short synthetic video with card-style character animation on green background
  - `session_platformer.json` — pre-built session config for platformer flow
  - `session_rpg.json` — pre-built session config for RPG flow
  - `session_battler.json` — pre-built session config for battler flow
  - Fixture videos can be generated programmatically with PIL/numpy (colored rectangles on green background, with simple motion) — no need for real character art
- **Validation report**: generate `validation_report.json` after each full run:
  ```json
  {
    "game_type": "platformer_2d",
    "timestamp": "ISO 8601",
    "checks": [
      {
        "name": "config_loading",
        "status": "pass",
        "details": "All 3 game type configs loaded"
      },
      {
        "name": "frame_count_accuracy",
        "status": "fail",
        "details": "idle: expected 6, got 5",
        "severity": "warning"
      }
    ],
    "summary": {
      "total": 9,
      "passed": 8,
      "failed": 1,
      "warnings": 1
    }
  }
  ```

## Implementation Notes
- Structure as a pytest test suite AND a standalone `validate` CLI command — tests for CI, command for manual verification
- Each validation check should be an independent function that returns a `CheckResult` dataclass with `name`, `status`, `details`, `severity`
- Severity levels: `error` (pipeline broken), `warning` (output degraded but usable), `info` (non-critical observation)
- Fixture video generation script: `tests/fixtures/generate_fixtures.py` — creates synthetic test videos using PIL frames piped to ffmpeg
  - Platformer fixture: 64x128 colored rectangle bouncing on green (0,255,0) background
  - RPG fixture: 48x48 colored square moving in 4 directions on green background
  - Battler fixture: 96x144 colored shape with simple scale animation on green background
- Session persistence test: run phases 0-3, kill session, resume phases 4-7, compare output against a full uninterrupted run (diff the ZIP contents)
- Canvas consistency check: `set(img.size for img in frames)` should have exactly 1 element
- Spritesheet cell validation: extract each cell from the grid, check that non-trailing cells have non-zero alpha pixels
- The `validate` command should accept `--game-type` to run a single flow or `--all` to run all three
- All paths via `pathlib.Path` — no `os.path`

## Acceptance Criteria
- Validation suite runs for all 3 game types without errors in dry-run mode
- Session persistence test: interrupted and resumed pipeline produces identical output to uninterrupted run
- Config loading check passes for all game types, refinement profiles, and animation requirements
- Frame count check verifies refined frames match target counts from profiles
- Canvas consistency check confirms uniform dimensions within each animation set
- Spritesheet grid layout is correct (no misaligned cells, empty cells only at end)
- ZIP integrity check confirms all expected files present with correct internal structure
- Prompt generation produces correct templates per game type
- `validation_report.json` is generated with pass/fail per check and summary counts
- Test fixtures are generated programmatically (no binary files checked into git)
- `animation-forge validate --dry-run --all` runs the full suite and exits with code 0 on success, 1 on failure

## Files
- `animation_forge/commands/validate.py` — CLI validate command (create)
- `animation_forge/validation/runner.py` — Validation orchestrator (create)
- `animation_forge/validation/checks.py` — Individual validation check functions (create)
- `animation_forge/validation/report.py` — Report generation (create)
- `animation_forge/main.py` (modify — add `validate` command)
- `tests/fixtures/generate_fixtures.py` — Synthetic test video generator (create)
- `tests/fixtures/session_platformer.json` (create)
- `tests/fixtures/session_rpg.json` (create)
- `tests/fixtures/session_battler.json` (create)
- `tests/test_e2e_validation.py` — pytest integration tests (create)
