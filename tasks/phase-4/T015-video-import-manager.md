# T015 — Video Import Manager

## Metadata
- **Phase**: 4 — Animation Video Generation
- **Complexity**: Medium
- **Agent**: pipeline agent
- **Depends On**: T014
- **Blocks**: T016
- **Branch**: feat/T015-video-import-manager

## Objective
Build the video import manager that handles importing user-generated video files after they have been manually created in Grok's web UI. Supports both interactive per-animation file input and bulk directory import with filename convention matching.

## Requirements
- **Interactive file import**: for each animation in the `GamePlan`, prompt the user for the video file path
  - Display animation name and expected content (e.g., "idle — character standing still, subtle breathing")
  - Allow user to skip individual animations (will be excluded from final package)
- **Bulk import** via `--videos` flag:
  - Point to a directory containing video files
  - Auto-match videos to animations by filename convention: `idle.mp4`, `walk.mp4`, `run.mp4`, `attack_1.mp4`, etc.
  - For top-down RPG directional variants: `idle_down.mp4`, `idle_up.mp4`, `idle_left.mp4`, `idle_right.mp4`
  - Report unmatched files (present in directory but not in game plan) and missing animations (in game plan but no file)
- **Video validation** for each provided file:
  - File exists on disk
  - Is MP4 or MOV format (check extension and file header magic bytes)
  - Run `ffprobe` to extract: duration (seconds), resolution (width x height), codec
  - Warn if resolution is below 480p or duration is under 2 seconds
  - Warn if duration exceeds 15 seconds (may have excess footage to trim)
- **File management**:
  - Copy (or symlink with `--symlink` flag) videos to `session/videos/{anim_id}.mp4`
  - Maintain original filenames in manifest for reference
- **Import summary** displayed in Rich table:
  - Columns: Animation ID | Status (imported / skipped / missing) | Duration | Resolution | Source Path
  - Summary row: total imported, skipped, missing counts
- **Manifest output**: save `video_manifest.json` mapping each `anim_id` to:
  - `video_path`: local file path in session directory
  - `original_path`: user-provided source path
  - `duration`: video duration in seconds (from ffprobe)
  - `resolution`: width x height string
  - `status`: imported / skipped
  - `anim_id`: animation identifier

## Implementation Notes
- Use `subprocess.run` to call `ffprobe` — it should already be available (ffmpeg is a project dependency from v1)
- ffprobe command: `ffprobe -v quiet -print_format json -show_format -show_streams <file>` — parse the JSON output
- For bulk import, filename matching should be case-insensitive and strip common suffixes (e.g., `idle_final.mp4` matches `idle`)
- Symlink mode (`--symlink`) avoids copying large video files — useful during development
- If ffprobe is not available, fall back to basic file checks (exists, extension, file size) and warn that detailed validation is skipped
- The manifest should be written atomically (write to temp file, then rename) to avoid corruption on interrupt
- For top-down RPG bulk import, try multiple naming patterns: `{anim}_{direction}.mp4`, `{direction}_{anim}.mp4`, `{anim}-{direction}.mp4`
- Interactive mode should use `rich.prompt.Prompt` with path completion hints

## Acceptance Criteria
- [ ] Interactive mode prompts for each animation's video file path
- [ ] User can skip individual animations during interactive import
- [ ] Bulk import (`--videos` flag) auto-matches files by filename convention
- [ ] Unmatched and missing files are reported clearly
- [ ] Video validation checks: file exists, is MP4/MOV, ffprobe extracts duration/resolution
- [ ] Warnings shown for low resolution, short duration, or excessive duration
- [ ] Videos copied to `session/videos/{anim_id}.mp4` (or symlinked with `--symlink`)
- [ ] Import summary displayed in Rich table with correct counts
- [ ] `video_manifest.json` saved with all specified fields
- [ ] ffprobe fallback works gracefully when ffprobe is not installed
- [ ] No API calls, no `xai_sdk`, no network dependencies anywhere in this module

## Files
- `animation_forge/import_manager/video_import.py` — Main `VideoImportManager` class
- `animation_forge/import_manager/__init__.py` — Package exports
- `animation_forge/import_manager/video_validator.py` — Video file validation with ffprobe
- `animation_forge/import_manager/filename_matcher.py` — Filename-to-animation matching logic
- `animation_forge/import_manager/manifest.py` — `VideoManifest` read/write
- `tests/import_manager/test_video_import.py` — Unit tests for import flow
- `tests/import_manager/test_video_validator.py` — Unit tests for validation with mocked ffprobe
- `tests/import_manager/test_filename_matcher.py` — Unit tests for filename matching patterns
