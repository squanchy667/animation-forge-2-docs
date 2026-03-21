# T019 — Segmentation

## Metadata
- **Phase**: 5 — Processing Pipeline
- **Complexity**: Medium
- **Agent**: pipeline
- **Depends On**: T018
- **Blocks**: T021
- **Branch**: feat/T019-segmentation

## Objective
Map each video's background-removed frames to its animation type from the GamePlan (1 video = 1 animation), then identify and extract the active action range within each animation by trimming idle wind-up and cool-down frames.

## Requirements
- Map each `anim_id` to its animation metadata from the GamePlan (animation name, category, loop flag, direction)
- **Action range detection** using motion analysis on alpha channel geometry:
  - Compute per-frame bounding box from alpha channel (non-zero alpha extent)
  - Calculate inter-frame motion: center-of-mass shift, bbox size changes, alpha pixel count changes
  - Detect action start: first frame where cumulative motion exceeds a noise threshold
  - Detect action end: last frame where cumulative motion exceeds the noise threshold
  - Skip wind-up frames (character transitioning from idle to action pose)
  - Skip cool-down frames (character returning from action to idle pose)
- **v1 learning — aggressive trim**: After detecting action range, trim an additional percentage from each edge:
  - Locomotion animations (walk, run, idle): trim 15% from start and end
  - Combat animations (attack, cast, hurt, death): trim 20% from start and end
  - Minimum 5 frames must remain after trimming — if fewer, reduce trim percentage
- Output path convention: `frames/segmented/{anim_id}/frame_0001.png` (re-numbered from 1, consecutive)
- Save `animation_map` to session: `anim_id` → `{name, frame_count, original_frame_range, trimmed_frame_range, loop, category, direction, frames_dir}`
- **Top-Down RPG special handling**: Each animation has 4 videos (one per cardinal direction: down, left, right, up). Segment each direction separately with its own action range detection. Store direction in animation_map.
- Log per-animation summary: original frame count → trimmed frame count, detected action range, trim percentage applied

## Implementation Notes
- Motion analysis should use the alpha channel only — character color changes between frames are irrelevant for action detection
- Bounding box computation: find min/max row and column indices where alpha > 0
- Center-of-mass: weighted average of (row, col) positions by alpha value
- Noise threshold for motion detection: configurable, default 2% of frame diagonal (very small movements are just AI rendering noise)
- The trim percentages (15%/20%) should be configurable via the session or config, not hardcoded
- Category classification comes from the GamePlan — each animation has a `category` field (locomotion, combat, transition, utility)
- Re-numbering must be contiguous: if frames 12-45 are selected from 60 total, output is frame_0001.png through frame_0034.png
- Copy frames rather than move — preserve `frames/nobg/` as a cache for re-runs with different parameters

## Acceptance Criteria
- Each animation's frames are mapped to their GamePlan animation metadata
- Motion analysis correctly identifies the active action range within each animation
- Wind-up and cool-down frames are trimmed with category-appropriate percentages (15% locomotion, 20% combat)
- At least 5 frames remain after trimming for every animation
- Output frames in `frames/segmented/{anim_id}/` are re-numbered contiguously from 0001
- `animation_map` is saved to session with complete metadata per animation
- Top-Down RPG animations are segmented per-direction with separate action ranges
- Original `frames/nobg/` directory is preserved (not modified)
- Per-animation summary is logged showing frame count reduction and detected ranges

## Files
- `animation_forge/phases/segmentation.py` — Segmentation and action range detection
- `animation_forge/utils/motion.py` — Motion analysis utilities (bbox, center-of-mass, motion scoring)
- `tests/phases/test_segmentation.py` — Unit tests with synthetic frame sequences
