# T029 — Pipeline Orchestration

## Metadata
- **Phase**: 8 — Integration & Polish
- **Complexity**: High
- **Agent**: cli
- **Depends On**: T003, T020, T024, T028
- **Blocks**: T032
- **Branch**: feat/T029-pipeline-orchestration

## Objective
Wire all pipeline phases into a single `run` command that orchestrates the full character animation workflow from game definition through final ZIP export, with support for phase subsets and pre-existing video input.

## Requirements
- Implement the `run` command as the primary entry point, executing phases in order:
  - **Phase 0**: Game Definition (T009) — game type selection, research, game plan
  - **Phase 1**: Character Designer (T013) — character bible, reference images
  - **Phase 2**: Video Generation (T016) — animation videos via Grok API
  - **Phase 3**: Frame Extraction (T017) — ffmpeg frame extraction with 4-frame skip
  - **Phase 4**: Background Removal (T018) — rembg subject isolation
  - **Phase 5**: Segmentation (T019) — motion analysis, keypose selection
  - **Phase 6**: Game Refinement (T024) — canvas normalization, cleanup, trim, alpha threshold
  - **Phase 7**: Export & Package (T025-T028) — spritesheets, Unity export, metadata, ZIP
- **Phase completion tracking**: mark each phase in `session.phases_completed` list upon successful completion
- **`--phases` flag**: run a subset of phases (e.g., `--phases 3-7` to skip generation, `--phases 6` for single phase)
  - Validate that prerequisite phases are already completed before running a subset
  - Range syntax: `3-7`, single: `6`, comma-separated: `3,5,7`
- **`--videos` flag**: provide a directory of pre-existing video files to skip phases 0-2
  - Scan the directory for `.mp4`/`.webm` files
  - Infer `anim_id` from filename (e.g., `idle.mp4` → `idle`)
  - Require a `--game-type` flag when using `--videos` (no game definition phase to infer it)
  - Create a minimal session with video paths populated
- **Pipeline overview display at start**:
  - Table showing which phases will run, with checkmarks for already-completed phases
  - Estimated cost for AI-dependent phases (Phase 0 character research, Phase 1 reference images, Phase 2 video generation)
  - Total estimated time based on animation count
- **Pipeline summary display at end**:
  - Total frames extracted, refined, and exported
  - Number of animations and spritesheets generated
  - File sizes: individual spritesheets, total, ZIP
  - Total API cost accumulated across all phases
  - Total elapsed time (wall clock)
  - Path to output ZIP
- **Rich live display** during execution:
  - Current phase indicator with spinner
  - Phase progress (e.g., "Phase 3/7 — Frame Extraction")
  - Elapsed time counter
  - Running cost counter (updates after each AI API call)

## Implementation Notes
- Each phase is a function with signature: `def run_phase_X(session: Session, config: GameTypeConfig) -> Session`
- Phases return an updated session — functional pipeline pattern, no global mutation
- The orchestrator should be a simple loop over phase functions with error boundary per phase (T031 adds recovery, but the basic structure should support it)
- Use Click's `@click.command()` with options for `--phases`, `--videos`, `--game-type`
- Phase numbering in `--phases` flag matches the pipeline numbering (0-7), not task numbering
- Rich Live context manager for the real-time display — update on each phase transition and within phases that support progress callbacks
- Cost tracking: each AI-calling phase returns cost in its session update, orchestrator accumulates
- Time tracking: `time.perf_counter()` for elapsed time measurement
- All paths via `pathlib.Path` — no `os.path`
- The `--videos` flag is critical for the "bring your own videos" workflow — users who generate videos externally (e.g., RunwayML, Pika) should be able to use the processing pipeline

## Acceptance Criteria
- `animation-forge run` executes all 8 phases in order and produces a ZIP output
- `--phases 3-7` skips phases 0-2 and runs 3 through 7 (prerequisite check passes if phases 0-2 are in session)
- `--phases 3-7` fails with a clear error if prerequisite phases are not completed
- `--videos /path/to/videos --game-type platformer_2d` creates a session and starts from phase 3
- Pipeline overview table displays correctly before execution begins
- Pipeline summary displays correct totals after execution completes
- Rich live display shows current phase, elapsed time, and running cost during execution
- Each phase completion is recorded in `session.phases_completed`
- Session is saved after each phase (crash recovery point)
- Cost accumulates correctly across all AI-dependent phases

## Files
- `animation_forge/phases/orchestrator.py` (create)
- `animation_forge/main.py` (modify — add `run` command with Click options)
- `tests/phases/test_orchestrator.py` (create)
