# T031 — Error Recovery

## Metadata
- **Phase**: 8 — Integration & Polish
- **Complexity**: Medium
- **Agent**: pipeline
- **Depends On**: T029
- **Blocks**: T032
- **Branch**: feat/T031-error-recovery

## Objective
Implement never-crash pipeline behavior with per-phase error boundaries, specific recovery strategies for known failure modes, and partial results handling so that the pipeline always produces the best possible output even when individual steps fail.

## Requirements
- **Never-crash pipeline behavior** (v1 PROVEN pattern):
  - Every phase execution wrapped in `try/except Exception`
  - On failure: save current state to session immediately, display error with Rich formatting, offer interactive choice: `[R]etry` (re-run the phase), `[S]kip` (mark failed, continue to next phase), `[A]bort` (save and exit)
  - Failed phases never lose previous phase results — session is saved before and after each phase
  - Non-interactive mode (`--no-prompt`): default to skip on failure, log the error
- **Specific recovery strategies**:
  - **Grok API failures**: retry with exponential backoff (1s, 2s, 4s, 8s, max 3 retries per call), skip individual animations on persistent failure (don't fail the entire phase for one bad animation)
  - **rembg model download failure**: cascade to fallback models (`u2net` → `u2netp` → `isnet-general-use`), if all fail fall back to numpy-based simple background subtraction
  - **ffmpeg errors**: check video file integrity with ffprobe before extraction, re-download video if possible (session stores video URLs), skip corrupted videos with warning
  - **Disk space**: check available disk space before frame extraction phase (estimate: n_videos × duration × fps × frame_size), warn if less than 2x estimated space available, abort if less than 1x
  - **Network failures**: detect offline mode (attempt a lightweight connectivity check), skip AI-dependent phases (0, 1, 2) in offline mode, allow processing phases (3-7) to continue
  - **Memory**: catch `MemoryError` during image processing, reduce batch size and retry
- **Partial results handling**:
  - If N out of M animations succeed, package the N successful ones
  - Note missing animations in `metadata.json` under a `missing_animations` field with failure reasons
  - Display a partial results summary: "Completed 10/12 animations (walk and cast failed: Grok API timeout)"
- **Error log**: save all errors to `session/error_log.json` as a list of entries:
  ```json
  {
    "timestamp": "ISO 8601",
    "phase": 3,
    "phase_name": "Frame Extraction",
    "error_type": "FFmpegError",
    "message": "...",
    "animation_id": "walk",
    "recovered": true,
    "recovery_action": "skipped"
  }
  ```
- **Error summary at pipeline end**: Rich table showing all errors encountered, grouped by phase, with recovery status

## Implementation Notes
- Implement a `phase_error_boundary` decorator/context manager that wraps phase execution with the try/except + save + prompt logic
- The retry logic for Grok API should be in the API client (T010), but this task adds the orchestrator-level retry/skip/abort wrapper
- Disk space check: `shutil.disk_usage(output_path)` returns `(total, used, free)` — compare `free` against estimate
- Network check: `httpx.get("https://httpbin.org/status/200", timeout=5)` — quick and reliable
- Offline mode should be stored in session so resume knows to skip AI phases
- Error log is append-only — `resume` continues appending to the same log
- All paths via `pathlib.Path` — no `os.path`
- Use `logging` module for structured error logging in addition to the JSON error log
- The `--no-prompt` flag should be respected by both `run` and `resume` commands

## Acceptance Criteria
- Pipeline never crashes to an unhandled exception — all phases are wrapped in error boundaries
- Grok API failures retry with exponential backoff up to 3 times before offering skip
- rembg model failure cascades through fallback models
- ffmpeg errors on individual videos don't crash the extraction phase
- Disk space warning appears when space is low, abort when critically low
- Network failure is detected and AI-dependent phases are skipped in offline mode
- Partial results (e.g., 10/12 animations) produce a valid ZIP with the successful animations
- `error_log.json` contains structured entries for every error encountered
- Error summary table displays at pipeline end with phase grouping and recovery status
- `--no-prompt` mode skips without interactive prompts
- Failed phases don't corrupt or lose previous phase results

## Files
- `animation_forge/utils/error_recovery.py` — Error boundary decorator, retry logic, disk/network checks (create)
- `animation_forge/utils/error_log.py` — JSON error log writer/reader (create)
- `animation_forge/phases/orchestrator.py` (modify — wrap phases with error boundaries)
- `tests/utils/test_error_recovery.py` (create)
