# T027 — Metadata & Import Guide

## Metadata
- **Phase**: 7 — Export & Package
- **Complexity**: Low
- **Agent**: unity
- **Depends On**: T001
- **Blocks**: T028
- **Branch**: feat/T027-metadata-import-guide

## Objective
Generate a `metadata.json` file summarizing the entire pipeline output and an `IMPORT_GUIDE.md` with step-by-step Unity import instructions, both tailored to the character's game type.

## Requirements
- **metadata.json generation**:
  - `character_name`: string
  - `game_type`: string (e.g., `"platformer_2d"`)
  - `canvas`: `{ "width": int, "height": int }`
  - `fps`: int
  - `animations`: dict keyed by `anim_id`, each containing:
    - `spritesheet`: relative path to PNG (e.g., `"Sprites/mage_idle.png"`)
    - `frame_count`: int
    - `columns`: int
    - `rows`: int
    - `cell_size`: `{ "width": int, "height": int }`
    - `loop`: bool
    - `ppu`: int
  - `generation_info`:
    - `grok_model`: string (model used for image/video generation)
    - `total_cost`: float (accumulated API cost in USD)
    - `generation_date`: ISO 8601 date string
    - `inspiration_game`: string or null (user-provided game reference)
  - `pipeline_info`:
    - `phases_completed`: list of int (e.g., `[0, 1, 2, 3, 4, 5, 6, 7]`)
    - `refinement_profile`: string or null (e.g., `"platformer_2d"`)
    - `session_id`: string
    - `animation_forge_version`: string (from package `__version__`)
  - Output path: `export/metadata.json`
- **IMPORT_GUIDE.md template-based generation**:
  - Step-by-step Unity import instructions:
    1. Create a folder in Unity's Assets directory for the character
    2. Copy all files from the ZIP into the folder
    3. How to slice spritesheets in Sprite Editor: set Sprite Mode to "Multiple", open Sprite Editor, choose "Grid By Cell Size", enter cell width and cell height from metadata
    4. Set pivot to Bottom Center (standard for platformer/RPG characters)
    5. How to import the AnimatorController JSON (reference the C# helper script)
    6. How to create an Animator Controller from the JSON scaffold
    7. How to attach Animator component to a game object and assign the controller
    8. PPU settings: explain what PPU means and the recommended value per game type
  - **Genre-specific tips section**:
    - Platformer: "Set Filter Mode to Point (no filter) for crisp pixel art at low resolution"
    - Top-Down RPG: "Set Compression to None for pixel art. Direction sheets use row-based layout: Down, Left, Right, Up"
    - Card/Battler: "Set Filter Mode to Bilinear for smooth high-res card art. Consider adding a material with Unlit/Transparent shader"
  - Include a quick-reference table: animation name → spritesheet file → frame count → loop
  - Output path: `export/IMPORT_GUIDE.md`

## Implementation Notes
- Use `json.dumps(metadata, indent=2)` for readable metadata output
- IMPORT_GUIDE.md uses a template string with `str.format_map` and `SafeDict` — same pattern as T004's prompt templates
- The animation quick-reference table should be generated dynamically from the spritesheet manifest
- `generation_date` uses `datetime.now(timezone.utc).isoformat()`
- Relative paths in metadata should use forward slashes (POSIX-style) for cross-platform compatibility
- All paths via `pathlib.Path` — no `os.path`
- The guide should be readable by a Unity developer who has never used AnimationForge — no assumptions about pipeline knowledge

## Acceptance Criteria
- `metadata.json` is valid JSON and contains all required fields
- Per-animation metadata matches the spritesheet manifest values
- `generation_info` includes cost, model, and date
- `pipeline_info` accurately reflects the session state
- `IMPORT_GUIDE.md` is well-formatted Markdown with numbered steps
- Genre-specific tips section matches the character's game type
- Quick-reference table lists all animations with correct spritesheet paths and frame counts
- Paths in metadata use forward slashes regardless of OS
- Both files are written to `export/` directory

## Files
- `animation_forge/phases/metadata_export.py` (create)
- `animation_forge/templates/import_guide.py` — IMPORT_GUIDE.md template builder (create)
- `tests/phases/test_metadata_export.py` (create)
