# T025 — Spritesheet Packer

## Metadata
- **Phase**: 7 — Export & Package
- **Complexity**: Medium
- **Agent**: pipeline
- **Depends On**: T004, T024
- **Blocks**: T028
- **Branch**: feat/T025-spritesheet-packer

## Objective
Generate one spritesheet PNG per animation using a fixed-cell grid layout, producing game-ready sprite assets with consistent canvas sizing and transparent backgrounds.

## Requirements
- Generate a separate spritesheet per animation — one PNG file per `anim_id`
- Grid layout: `ceil(sqrt(n_frames))` columns, left-to-right, top-to-bottom fill order
- Fully transparent (RGBA) background — no solid color fill
- Cell size equals the canvas size from the refinement profile (e.g., 128x256 for platformer, 256x384 for card battler)
- **Frame source priority**:
  - If `refined_frames` exists in session, use `frames/refined/{anim_id}/` — these are already at target canvas size, skip resize
  - If no refinement was run, resize raw frames to target canvas using `PIL.Image.LANCZOS` resampling
- Output path: `export/Sprites/{character}_{anim_id}.png` (e.g., `mage_idle.png`, `mage_walk.png`)
- **Top-Down RPG directional handling**:
  - If directions exist per animation, produce either:
    - Separate sheet per direction: `{character}_{anim_id}_{direction}.png` (e.g., `mage_walk_down.png`)
    - Or combined directional sheet: all 4 directions in one sheet, one row per direction (4 rows), configurable via `directional_layout` in game type config (`"separate"` or `"combined"`)
- PPU (Pixels Per Unit) calculation: nearest power-of-2 based on frame height (v1 proven pattern) — e.g., height 256 → PPU 256, height 192 → PPU 128
- Return a spritesheet manifest dict: `anim_id → {path, columns, rows, cell_width, cell_height, frame_count, ppu}`
- Save manifest to session as `spritesheet_manifest`
- Rich progress bar showing per-animation packing progress
- Log spritesheet dimensions and file size for each generated sheet

## Implementation Notes
- Use `PIL.Image.new("RGBA", (sheet_width, sheet_height), (0, 0, 0, 0))` for the transparent base
- Paste frames with `sheet.paste(frame, (x, y), frame)` — the third argument is the alpha mask, critical for transparency
- Grid math: `cols = ceil(sqrt(n_frames))`, `rows = ceil(n_frames / cols)` — last row may have empty cells, that's fine
- Apply `UnsharpMask(radius=1, percent=40, threshold=2)` after any LANCZOS resize — v1 proven pattern to recover detail lost in downscale
- Apply alpha binary threshold after resize: `alpha > 100 → 255, else → 0` — v1 proven pattern for crisp sprite edges
- All paths via `pathlib.Path` — no `os.path`
- PPU formula: `2 ** floor(log2(frame_height))` — gives nearest power-of-2 not exceeding frame height
- For combined directional sheets, direction order is: down, left, right, up (standard RPG Maker convention)

## Acceptance Criteria
- Each animation produces exactly one spritesheet PNG (or one per direction for separate directional mode)
- Spritesheet background is fully transparent (alpha channel is 0 for empty cells)
- Cell dimensions match the canvas size from the active refinement profile
- Grid layout fills left-to-right, top-to-bottom with correct column count
- Refined frames are used when available (no redundant resize)
- Non-refined frames are resized to target canvas with LANCZOS + sharpen + alpha threshold
- PPU is calculated as nearest power-of-2 of frame height
- Spritesheet manifest contains correct metadata for every animation
- Top-Down RPG directional animations produce correct layout (separate or combined)
- Output files follow the `{character}_{anim_id}.png` naming convention
- Rich progress bar displays during packing

## Files
- `animation_forge/phases/spritesheet_packer.py` (create)
- `animation_forge/utils/image_utils.py` (modify — add grid layout and PPU helpers)
- `tests/phases/test_spritesheet_packer.py` (create)
