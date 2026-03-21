# T004 — Configuration System

## Metadata
- **Phase**: 1 — Foundation
- **Complexity**: High
- **Agent**: pipeline
- **Depends On**: T001
- **Blocks**: T006, T024, T025
- **Branch**: feat/T004-configuration-system

## Objective
Build the configuration system with JSON config files for game types, refinement profiles, animation requirements, and prompt templates, plus a validated config loader with merge semantics.

## Requirements
- Create config directory structure:
  ```
  config/
  ├── game_types/
  │   ├── platformer_2d.json
  │   ├── top_down_rpg.json
  │   └── card_battler.json
  ├── refinement_profiles/
  │   ├── platformer_2d.json
  │   ├── top_down_rpg.json
  │   └── card_battler.json
  ├── animation_requirements/
  │   ├── platformer_2d.json
  │   ├── top_down_rpg.json
  │   └── card_battler.json
  └── prompt_templates/
      ├── image_character_sheet.txt
      ├── image_pose_reference.txt
      ├── video_animation.txt
      └── video_transition.txt
  ```
- **Game type config schema** (`game_types/*.json`):
  ```json
  {
    "id": "platformer_2d",
    "name": "2D Platformer",
    "canvas": { "width": 128, "height": 256 },
    "fps": 12,
    "perspective": "side_view",
    "alignment": "bottom",
    "art_style": "pixel-art friendly, clean silhouette, high contrast",
    "refinement_profile": "platformer_2d",
    "default_animations": ["idle", "run", "jump", "fall", "attack", "hurt", "death", "crouch", "dash", "wall_slide", "climb", "land"]
  }
  ```
- **Refinement profile schema** (`refinement_profiles/*.json`):
  ```json
  {
    "id": "platformer_2d",
    "canvas": { "width": 128, "height": 256 },
    "normalize_resolution": true,
    "fps": 12,
    "animations": {
      "idle": {
        "target_frames": 6,
        "action_start": 0.0,
        "action_end": 1.0,
        "loop": true,
        "white_kill": true,
        "alpha_thresh": 100,
        "trim_pct": { "top": 0.15, "bottom": 0.05, "left": 0.15, "right": 0.15 }
      }
    }
  }
  ```
- **Animation requirements schema** (`animation_requirements/*.json`):
  ```json
  {
    "game_type": "platformer_2d",
    "animations": [
      {
        "id": "idle",
        "name": "Idle",
        "category": "locomotion",
        "frames": 6,
        "loop": true,
        "type": "subtle_motion",
        "motion_description": "Slight breathing motion, weight shifts",
        "video_duration": 2.0,
        "priority": "required"
      }
    ]
  }
  ```
- **Prompt templates** (`prompt_templates/*.txt`):
  - `image_character_sheet.txt` — template for generating character reference sheets (front, side, back views)
  - `image_pose_reference.txt` — template for generating specific pose references
  - `video_animation.txt` — template for generating animation videos from character + pose
  - `video_transition.txt` — template for generating transition animations (e.g., idle→run)
  - Templates use `{variable}` placeholders: `{character_name}`, `{character_description}`, `{art_style}`, `{animation_name}`, `{motion_description}`, `{frame_count}`, `{duration}`, `{perspective}`, `{canvas_width}`, `{canvas_height}`
- **Config loader** (`animation_forge/config/loader.py`):
  - `load_game_type(game_type_id: str) -> GameTypeConfig`
  - `load_refinement_profile(profile_id: str) -> RefinementProfile`
  - `load_animation_requirements(game_type_id: str) -> AnimationRequirements`
  - `load_prompt_template(template_name: str) -> str`
  - `render_prompt(template_name: str, **variables) -> str` — loads template and fills placeholders
  - `merge_configs(base: dict, override: dict) -> dict` — deep merge with override semantics
  - `validate_config(data: dict, schema_name: str) -> list[str]` — returns list of validation errors
- **Config dataclasses** (`animation_forge/config/schemas.py`):
  - `GameTypeConfig`, `RefinementProfile`, `AnimationSpec`, `AnimationRequirements`, `CanvasSize`, `TrimPercentages`
  - All with `from_dict()` classmethods and `to_dict()` methods

## Implementation Notes
- Config files are bundled with the package — use `importlib.resources` or `Path(__file__).parent` to locate them
- Deep merge: for nested dicts, recurse; for lists, override entirely (don't append)
- Validation should check: required keys present, value types correct, numeric values in valid ranges (fps 1-60, canvas 16-1024, trim_pct 0.0-0.5)
- Prompt templates should use Python's `str.format_map()` with a `SafeDict` that leaves unknown placeholders intact (no KeyError)
- The `merge_configs` function is critical for the game research → game plan merge in Phase 2
- Refinement profiles for v2 should include `white_kill` (boolean, kills white/near-white backgrounds) and `alpha_thresh` (integer 0-255, binary alpha threshold) per animation — learned from v1
- `trim_pct` values are percentages of the frame to cut from each edge — aggressive trimming (15-20%) prevents floating-border artifacts from v1
- Card battler has larger canvas (256x384) because cards need full-body art with more detail
- Top-down RPG needs 4 directional variants per animation — the config should make this explicit with a `directions` field

## Acceptance Criteria
- All 3 game type configs load without errors
- All 3 refinement profiles load without errors
- All 3 animation requirement files load without errors
- All 4 prompt templates load and render with test variables
- `render_prompt("video_animation", character_name="Mage", ...)` returns a filled prompt string
- `merge_configs(base, override)` correctly deep-merges nested dicts
- `merge_configs(base, override)` replaces (not appends) list values
- `validate_config()` catches missing required keys and returns error messages
- `validate_config()` catches out-of-range numeric values
- Config dataclasses round-trip: `GameTypeConfig.from_dict(config.to_dict()) == config`
- Unknown placeholder in template does not raise an error (left as `{unknown}`)

## Files
- `config/game_types/platformer_2d.json` (create)
- `config/game_types/top_down_rpg.json` (create)
- `config/game_types/card_battler.json` (create)
- `config/refinement_profiles/platformer_2d.json` (create)
- `config/refinement_profiles/top_down_rpg.json` (create)
- `config/refinement_profiles/card_battler.json` (create)
- `config/animation_requirements/platformer_2d.json` (create)
- `config/animation_requirements/top_down_rpg.json` (create)
- `config/animation_requirements/card_battler.json` (create)
- `config/prompt_templates/image_character_sheet.txt` (create)
- `config/prompt_templates/image_pose_reference.txt` (create)
- `config/prompt_templates/video_animation.txt` (create)
- `config/prompt_templates/video_transition.txt` (create)
- `animation_forge/config/loader.py` (create)
- `animation_forge/config/schemas.py` (create)
