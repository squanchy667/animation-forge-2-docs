# T017 — Frame Extraction

## Metadata
- **Phase**: 5 — Processing Pipeline
- **Complexity**: Medium
- **Agent**: pipeline
- **Depends On**: T008, T016
- **Blocks**: T018
- **Branch**: feat/T017-frame-extraction

## Objective
Extract individual frames from all generated animation videos using ffmpeg, producing sequentially-numbered PNG files ready for background removal processing.

## Requirements
- Run `ffprobe` analysis on each video before extraction: capture duration, native FPS, resolution, codec
- Extract frames using `ffmpeg` at configurable FPS (default 30fps for maximum keypose candidates)
- **CRITICAL v1 learning**: Skip the first 4 frames of every video — AI green screen fade-in produces partially transparent / corrupted frames
- Output path convention: `frames/raw/{anim_id}/frame_0001.png` (1-indexed, 4-digit zero-padded)
- Rich progress bar per video extraction showing frame count as it progresses
- After extraction, verify minimum usable frame count — warn if fewer than 10 frames remain after the 4-frame skip
- Save extraction metadata to session per video:
  - `source_fps`: native FPS from ffprobe
  - `extraction_fps`: configured extraction FPS
  - `duration`: video duration in seconds
  - `resolution`: (width, height) tuple
  - `total_frames_extracted`: count after skip
  - `frames_dir`: absolute path to raw frames directory
- Support re-extraction: if `frames/raw/{anim_id}/` already exists and has correct frame count, skip with info message
- Handle edge cases: corrupted videos (ffprobe fails), extremely short videos (< 0.5s), videos with no usable frames after skip

## Implementation Notes
- Use `subprocess.run` with `capture_output=True` for ffmpeg/ffprobe — parse stderr for progress info
- ffprobe command: `ffprobe -v quiet -print_format json -show_streams -show_format {video_path}`
- ffmpeg extraction command: `ffmpeg -i {video_path} -vf "select='gte(n\,4)'" -vsync vfr -fps_mode vfr -r {fps} {output_pattern}`
- Alternative skip approach: extract all frames, then delete first 4 — simpler but wastes I/O. Prefer the ffmpeg filter approach.
- All paths via `pathlib.Path` — no `os.path`
- Frame numbering starts at 0001 regardless of the 4-frame skip (consumers should not know about the skip)
- Log total extraction time per video for cost/performance tracking

## Acceptance Criteria
- ffprobe metadata is extracted and saved to session for every video
- First 4 frames of each video are skipped (not present in output)
- Output frames are 1-indexed, 4-digit zero-padded PNGs in `frames/raw/{anim_id}/`
- Extraction FPS is configurable (default 30)
- Rich progress bar displays during each video's extraction
- Warning is logged if any video yields fewer than 10 usable frames
- Extraction metadata (frame counts, FPS, duration, resolution) is persisted to session
- Re-running extraction on already-extracted videos skips gracefully
- Corrupted/missing videos produce a clear error message without crashing the pipeline

## Files
- `animation_forge/phases/frame_extraction.py` — Main extraction logic
- `animation_forge/utils/ffmpeg.py` — ffprobe/ffmpeg wrapper utilities
- `tests/phases/test_frame_extraction.py` — Unit tests with mocked subprocess calls
