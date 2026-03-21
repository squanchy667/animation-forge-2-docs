# T018 — Background Removal + 3-Layer Cleanup

## Metadata
- **Phase**: 5 — Processing Pipeline
- **Complexity**: High
- **Agent**: pipeline
- **Depends On**: T017
- **Blocks**: T019
- **Branch**: feat/T018-background-removal

## Objective
Remove green screen backgrounds from extracted frames using rembg with a multi-model fallback cascade, followed by a proven three-layer post-cleanup pipeline that eliminates green fringe, smoke artifacts, and edge contamination.

## Requirements
- **Primary method**: rembg with `isnet-anime` model (best for AI-generated art, proven in v1)
- **Fallback cascade** (try in order on failure):
  1. `isnet-anime` — primary, optimized for anime/game art
  2. `u2net_human_seg` — fallback for more realistic character styles
  3. `u2net` — general-purpose fallback
  4. numpy HSV color-distance — last resort, pure math green removal
- **Three-layer post-cleanup pipeline** (v1 PROVEN pattern, applied to every frame after BG removal):
  1. **Green-dominant pixel kill**: For each pixel, if `green > red + 10` AND `green > blue + 10`, set `alpha = 0`. Eliminates green spill that rembg misses.
  2. **Low-saturation smoke/dust kill**: Convert to HSV. If `saturation < 0.25` AND `value > configurable_threshold` (default 0.7), reduce alpha proportionally. Kills white/gray smoke artifacts from AI video generation.
  3. **Outer edge band cleanup**: Dilate the alpha mask to find a 3px outer band around the character silhouette. Within this band only, kill pixels with low saturation (fringe pixels). **IMPORTANT**: Do NOT erode the whole character — only clean the outer 1-3px band. Inner dark areas, shadows, and detail must be preserved.
- Output path convention: `frames/nobg/{anim_id}/frame_0001.png` (RGBA PNGs, same numbering as input)
- Rich progress bar per frame within each animation
- Log which method was used (rembg model name or numpy fallback) per frame in session
- numpy fallback implementation: convert to HSV, compute color distance from pure green (H=120), zero alpha for pixels within configurable distance threshold

## Implementation Notes
- rembg session should be created once and reused across all frames (model loading is expensive)
- Fallback detection: if rembg produces an image where > 90% of pixels have alpha > 200, the model likely failed to detect the subject — try next model
- The three-layer cleanup should be a separate reusable function, not embedded in the removal loop — it's also used in T023 (per-frame cleanup)
- For the edge band: use `scipy.ndimage.binary_dilation` on the alpha mask, then XOR with original mask to get the band
- Smoke kill threshold should be configurable via session/config (different AI generators produce different smoke levels)
- All image operations use PIL/Pillow and numpy — no OpenCV dependency
- Process frames in filesystem order (sorted by filename) for deterministic output
- Memory management: process one frame at a time, don't load entire animation into memory

## Acceptance Criteria
- rembg with `isnet-anime` is used as the primary background removal method
- Fallback cascade activates automatically when primary model fails, trying models in order
- Green-dominant pixel kill removes residual green spill pixels
- Low-saturation smoke kill reduces alpha on smoke/dust artifacts without affecting the character
- Edge band cleanup operates only on outer 1-3px band — inner character detail is preserved
- Output frames are RGBA PNGs in `frames/nobg/{anim_id}/` with matching frame numbers
- Rich progress bar shows per-frame progress for each animation
- Session records which method was used per frame
- numpy fallback produces usable results when all rembg models fail
- Processing a single frame does not exceed 500MB additional memory

## Files
- `animation_forge/phases/background_removal.py` — BG removal with fallback cascade
- `animation_forge/phases/cleanup.py` — Three-layer post-cleanup pipeline (reusable)
- `animation_forge/utils/image.py` — Image utility functions (HSV conversion, alpha ops)
- `tests/phases/test_background_removal.py` — Unit tests with sample RGBA images
- `tests/phases/test_cleanup.py` — Unit tests for three-layer cleanup
