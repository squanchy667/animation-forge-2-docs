# T020 — Pipeline Phase Integration

## Metadata
- **Phase**: 5 — Processing Pipeline
- **Complexity**: Medium
- **Agent**: cli
- **Depends On**: T003, T005, T017, T018, T019
- **Blocks**: T029
- **Branch**: feat/T020-pipeline-integration

## Objective
Wire frame extraction, background removal, and segmentation into the CLI pipeline as sequential processing phases with Rich console output, phase completion tracking, and support for running individual phases selectively.

## Requirements
- Integrate T017 (frame extraction), T018 (background removal), and T019 (segmentation) as pipeline phases 3-5:
  - Phase 3: Frame Extraction
  - Phase 4: Background Removal + 3-Layer Cleanup
  - Phase 5: Segmentation
- Phases run sequentially: extract → bg_remove → segment (each depends on the previous phase's output)
- **Rich console output between phases**:
  - After extraction: table showing per-animation frame counts, source FPS, duration
  - After BG removal: table showing method used per animation, fallback activations, frames processed
  - After segmentation: table showing per-animation action ranges, original vs trimmed frame counts
- **Phase completion markers**: save `phases_completed` list in session (e.g., `["extract", "bg_remove", "segment"]`)
- **Selective phase execution**: `--phases` CLI flag to run specific phases (e.g., `--phases 3-5`, `--phases 4,5`, `--phases 5`)
  - Validate that prerequisite phases are complete before running a later phase (e.g., can't run segmentation without BG removal)
  - If prerequisite output exists from a previous run, allow skipping earlier phases
- **Error handling**: if background removal fails for some frames within an animation, continue processing remaining frames and log warnings. Do not abort the entire pipeline for partial failures.
- Phase timing: log elapsed time for each phase in session and display in summary
- Overall processing summary at the end: total frames processed, total time, any warnings/errors encountered

## Implementation Notes
- Each phase function should accept a session object and return an updated session — pure data flow
- Phase completion check: verify output directory exists AND frame count matches expected count from session
- The `--phases` flag should parse range syntax (`3-5`) and comma-separated syntax (`3,5`) — use a simple parser, no external dependency
- Rich output: use `rich.table.Table` for the between-phase summaries and `rich.panel.Panel` for phase headers
- Error accumulation: collect warnings/errors in a list during processing, display all at the end rather than interrupting flow
- Phase numbering in the CLI should match the overall pipeline numbering (phases 1-2 are interactive flows from earlier phases)
- Consider adding a `--dry-run` flag that shows what would be processed without actually running ffmpeg/rembg

## Acceptance Criteria
- `animation-forge process --phases 3-5` runs extraction, BG removal, and segmentation in sequence
- `animation-forge process --phases 5` runs only segmentation (if phases 3-4 output exists)
- Running a phase without its prerequisite output produces a clear error message
- Rich tables display between phases showing per-animation statistics
- `phases_completed` list in session accurately reflects which phases have finished
- Partial BG removal failures do not crash the pipeline — affected frames are skipped with warnings
- Phase timing is logged and displayed in the final summary
- All phase outputs are verified (correct file counts) before marking phase as complete

## Files
- `animation_forge/phases/pipeline.py` — Pipeline orchestration and phase sequencing
- `animation_forge/main.py` (modify) — Add `process` command with `--phases` flag
- `animation_forge/utils/display.py` (modify) — Phase summary table formatters
- `tests/phases/test_pipeline.py` — Integration tests for phase sequencing and selective execution
