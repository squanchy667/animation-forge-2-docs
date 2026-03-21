# T021 — Global BBox + Motion Analysis Utils

## Metadata
- **Phase**: 6 — Game Refinement
- **Complexity**: High
- **Agent**: pipeline
- **Depends On**: T019
- **Blocks**: T022, T023
- **Branch**: feat/T021-global-bbox-motion-utils

## Objective
Compute a global bounding box across all animations for consistent character scale, and build motion analysis utilities that power keypose selection and action range detection throughout the refinement pipeline.

## Requirements
- **Global bounding box computation**:
  - Scan ALL nobg frames across ALL animations in the session
  - Compute per-frame bounding box from alpha channel (min/max row and column where alpha > 0)
  - Compute the union of all per-frame bounding boxes across every animation
  - Result: `(x0, y0, x1, y1)` global bbox — the maximum character extent across all frames of all animations
  - This ensures consistent scale: every animation crops to the same region, so the character doesn't shift/resize between animations
  - Cache the computed `global_bbox` in session for re-runs (skip recomputation if present and frame set hasn't changed)
- **Motion analysis utilities**:
  - `frame_pose_signature(frame: Image) -> tuple[float, float, float, float]`:
    - Returns `(center_x, center_y, bbox_width, bbox_height)` computed from alpha channel
    - Center is the centroid of non-zero alpha pixels
    - Width/height are the bounding box dimensions of non-zero alpha extent
  - `compute_cumulative_motion(frames: list[Image]) -> list[float]`:
    - Computes cumulative motion scores between consecutive frames
    - Returns list of length `len(frames)` where index 0 is 0.0 and index i is the sum of inter-frame motion from frame 0 to frame i
  - **Motion score formula** (v1 proven weights):
    - `score = |delta_cx| * 2.0 + |delta_cy| * 1.5 + |delta_w| * 1.0 + |delta_h| * 1.0`
    - Horizontal movement weighted highest (most important for side-scrolling games)
    - Vertical movement weighted above size changes (jumps are significant)
  - `detect_action_range(frames: list[Image], trim_pct: float) -> tuple[int, int]`:
    - Uses cumulative motion to find the start and end of significant motion
    - Applies trim_pct to both edges of the detected range
    - Returns `(start_idx, end_idx)` inclusive indices
- All functions work on RGBA PIL `Image` objects, using alpha channel analysis exclusively
- Utility functions must be stateless — no session dependency, pure functions with image inputs

## Implementation Notes
- Global bbox computation is O(N) over all frames — can be slow for large sessions. Show a Rich progress bar during computation.
- For center-of-mass computation, use numpy: `np.argwhere(alpha > 0)` then compute mean of rows and columns
- Bounding box: `np.argwhere(alpha > 0)` → `min(rows), min(cols), max(rows), max(cols)`
- The motion score weights (2.0, 1.5, 1.0, 1.0) are proven from v1 — do not change without A/B testing
- `compute_cumulative_motion` returns a monotonically increasing list — useful for dividing into equal-motion segments
- Global bbox should have a small padding (2-5%) added to avoid clipping character extremities in edge frames
- Consider adding `invalidate_global_bbox()` to session for when frames are reprocessed
- All functions should handle edge cases: fully transparent frames (no visible character), single-pixel characters, etc.

## Acceptance Criteria
- Global bounding box is computed as the union of all per-frame bounding boxes across all animations
- `global_bbox` is cached in session and reused on subsequent runs
- `frame_pose_signature()` correctly returns centroid and bbox dimensions from alpha channel
- `compute_cumulative_motion()` returns a monotonically increasing list of cumulative motion scores
- Motion score formula uses the proven weights: `|Δcx|*2.0 + |Δcy|*1.5 + |Δw|*1.0 + |Δh|*1.0`
- `detect_action_range()` correctly identifies action start/end and applies trim percentage
- Fully transparent frames are handled gracefully (zero motion, zero-size bbox)
- Global bbox includes configurable padding (default 3%)
- Rich progress bar displays during global bbox computation

## Files
- `animation_forge/phases/refinement/bbox.py` — Global bounding box computation
- `animation_forge/phases/refinement/motion.py` — Motion analysis utilities (pose signature, cumulative motion, action range)
- `animation_forge/phases/refinement/__init__.py` — Package exports
- `tests/phases/refinement/test_bbox.py` — Unit tests with synthetic RGBA images
- `tests/phases/refinement/test_motion.py` — Unit tests for motion utilities
