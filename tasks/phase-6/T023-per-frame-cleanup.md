# T023 — Per-Frame Cleanup Pipeline

## Metadata
- **Phase**: 6 — Game Refinement
- **Complexity**: High
- **Agent**: pipeline
- **Depends On**: T021
- **Blocks**: T024
- **Branch**: feat/T023-per-frame-cleanup

## Objective
Apply a 7-step per-frame cleanup pipeline to transform raw background-removed frames into crisp, game-ready sprites at the target canvas size with consistent alignment and sharp edges.

## Requirements
- **7-step cleanup pipeline** (v1 PROVEN, each step in order):
  1. **Normalize to standard resolution**: Resize frame to the intermediate resolution from the refinement profile (e.g., 784x1168 for platformer) using `LANCZOS` resampling. This standardizes input regardless of source video resolution.
  2. **White smoke kill**: Convert to HSV. For pixels where `saturation < white_kill[0]` AND `value > white_kill[1]`, set `alpha = 0`. Removes residual white/gray smoke artifacts that survived BG removal. Parameters come from refinement profile `white_kill: [sat_thresh, val_thresh]`.
  3. **Binary alpha threshold**: For every pixel, if `alpha > alpha_thresh` → set to 255, else → set to 0. Produces crisp, non-antialiased sprite edges. `alpha_thresh` from refinement profile (default 100).
  4. **Crop to global bounding box**: Crop the frame to the `global_bbox` computed in T021, with additional `trim_pct` padding on each side. This ensures all frames across all animations show the same spatial region.
  5. **Resize to target canvas**: Resize cropped frame to the final canvas dimensions from the refinement profile (e.g., 128x256 for platformer) using `LANCZOS` resampling.
  6. **Sharpen**: Apply `PIL.ImageFilter.UnsharpMask(radius=1, percent=40, threshold=2)` to recover detail lost during the downscale in step 5. These parameters are proven from v1.
  7. **Final alpha clean pass**: Apply binary alpha threshold again after resize — LANCZOS introduces intermediate alpha values during downscale that must be re-crisped.
- **Alignment** (applied during step 4/5, game-type dependent):
  - Platformer / Card Battler: bottom-align the character (feet anchored to canvas bottom edge)
  - Top-Down RPG: center-align the character (centered both horizontally and vertically)
- Output: single cleaned RGBA PNG frame at exact canvas dimensions
- All parameters are loaded from the refinement profile — no hardcoded values in the pipeline code:
  - `intermediate_resolution: [width, height]`
  - `white_kill: [sat_threshold, val_threshold]`
  - `alpha_thresh: int`
  - `trim_pct: float`
  - `canvas: [width, height]`
  - `alignment: "bottom" | "center"`
  - `sharpen: {radius, percent, threshold}`

## Implementation Notes
- The cleanup function should accept a single PIL Image + cleanup config dict, and return a single PIL Image — pure function, no side effects
- Step 2 (white smoke kill): use numpy for vectorized HSV operations. Convert RGBA → RGB → HSV, apply threshold, write back to alpha channel
- Step 3 and 7 are identical operations — extract into a helper: `apply_alpha_threshold(image, threshold) -> Image`
- Step 4 (crop to global bbox): add `trim_pct` as proportional padding. E.g., if `trim_pct = 0.05`, add 5% of bbox width/height as padding on each side. Clamp to image bounds.
- Bottom-align: after cropping to bbox, paste character at bottom of target canvas. Character's lowest non-transparent pixel should be at `canvas_height - 1`.
- Center-align: paste character at center of target canvas using `((cw - fw) // 2, (ch - fh) // 2)`.
- Sharpen should only affect RGB channels, not alpha — extract alpha before sharpen, apply UnsharpMask to RGB, recombine
- This module is called per-frame by the refinement orchestrator (T024) — optimize for single-frame throughput, not batch
- Reuse the three-layer cleanup from T018's `cleanup.py` if any additional cleanup is needed, but the 7 steps here replace the need for it on refined frames

## Acceptance Criteria
- All 7 cleanup steps execute in the correct order for every frame
- Intermediate resolution normalization produces consistent input regardless of source video resolution
- White smoke kill removes low-saturation, high-value artifacts without affecting character pixels
- Binary alpha threshold produces strictly 0 or 255 alpha values (no antialiasing)
- Global bounding box crop with trim_pct padding is applied consistently across all frames
- Final canvas size matches the refinement profile exactly
- UnsharpMask sharpening recovers detail lost during LANCZOS downscale
- Bottom-alignment anchors character feet to canvas bottom (platformer/card)
- Center-alignment centers character in canvas (top-down RPG)
- All parameters come from the refinement profile — zero hardcoded thresholds in pipeline code
- Output is a valid RGBA PNG at exact canvas dimensions

## Files
- `animation_forge/phases/refinement/cleanup.py` — 7-step per-frame cleanup pipeline
- `animation_forge/phases/refinement/alignment.py` — Alignment utilities (bottom-align, center-align)
- `tests/phases/refinement/test_cleanup.py` — Unit tests with synthetic RGBA frames
- `tests/phases/refinement/test_alignment.py` — Unit tests for alignment modes
