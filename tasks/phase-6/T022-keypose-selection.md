# T022 — Motion-Aware Keypose Selection

## Metadata
- **Phase**: 6 — Game Refinement
- **Complexity**: High
- **Agent**: pipeline
- **Depends On**: T021
- **Blocks**: T024
- **Branch**: feat/T022-keypose-selection

## Objective
Select the most representative frames (keyposes) from each animation using motion-aware selection that distributes frames at equal motion intervals rather than equal time intervals, ensuring high-motion parts get more frames and still parts get fewer.

## Requirements
- **Motion-aware keypose selection algorithm** (v1 PROVEN: beats even time-based subsampling):
  1. Compute cumulative motion curve across all segmented frames using `compute_cumulative_motion()` from T021
  2. Divide total cumulative motion into N equal segments, where N = `target_frames` from the refinement profile
  3. For each segment boundary (at motion milestones `total_motion * i / N` for i in 1..N), find the frame whose cumulative motion is closest to that milestone
  4. Always include the first frame (index 0) as the starting pose
  5. The selected frames are the keyposes — frames at evenly-spaced motion milestones, NOT time milestones
- Result: high-motion sections (attacks, jumps) get proportionally more frames; low-motion sections (wind-up, holds) get fewer
- Input: list of segmented frame paths + `target_frames` count from refinement profile
- Output: list of selected frame paths, exactly `target_frames` in count
- **Edge cases**:
  - If fewer segmented frames than `target_frames`: use all available frames, log info message
  - If cumulative motion is near-zero (idle animation, T-pose): fall back to even time-based selection (every Nth frame)
  - Near-zero motion threshold: total motion < 1.0 (configurable)
- **Loop animation handling**:
  - For animations marked as `loop: true` in the GamePlan, ensure the first and last selected keyposes are visually compatible
  - Compute motion distance between first and last selected frame — if above a threshold, replace the last frame with the first frame's near-duplicate from the sequence
  - This prevents jarring loop discontinuity in the final spritesheet animation
- Preserve frame order — selected frames must maintain their original chronological order

## Implementation Notes
- Use `numpy.searchsorted` on the cumulative motion array for efficient frame lookup at each motion milestone
- The first frame should always be index 0 (starting pose), then N-1 remaining frames are distributed by motion
- For loop compatibility check: compute `frame_pose_signature()` for first and last selected frames, compare bbox positions — if delta exceeds 10% of frame dimensions, they're incompatible
- Motion-zero fallback: `np.linspace(0, len(frames)-1, target_frames, dtype=int)` for even time-based selection
- Don't load all frames into memory simultaneously — load frame paths, compute signatures frame-by-frame, then load only selected frames for output
- Log the selection: "Selected frames [3, 8, 12, 15, 19, 24] from 30 total (motion-aware)" or "Selected frames [0, 5, 10, 15, 20, 25] from 30 total (time-based fallback)"

## Acceptance Criteria
- Keypose selection distributes frames at equal motion intervals, not equal time intervals
- Exactly `target_frames` frames are selected (unless fewer available)
- High-motion sections receive more frames than low-motion sections
- First frame (index 0) is always included in the selection
- Near-zero motion animations fall back to even time-based selection
- Loop animations have compatible first and last keyposes
- Frame chronological order is preserved in the output
- Selected frame paths are returned as a list for downstream consumption
- Selection method (motion-aware vs time-based fallback) is logged per animation

## Files
- `animation_forge/phases/refinement/keypose.py` — Keypose selection algorithm
- `tests/phases/refinement/test_keypose.py` — Unit tests with synthetic motion curves
