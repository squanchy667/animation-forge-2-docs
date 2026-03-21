# T006 — Game Type Registry

## Metadata
- **Phase**: 2 — Game Definition
- **Complexity**: Medium
- **Agent**: pipeline
- **Depends On**: T004
- **Blocks**: T008, T014
- **Branch**: feat/T006-game-type-registry

## Objective
Implement a registry class that loads, indexes, and serves game type configurations from `config/game_types/`, providing the authoritative source for game-specific defaults used by the game plan generator and refinement pipeline.

## Requirements
- **GameTypeRegistry class** (`animation_forge/config/registry.py`):
  - `__init__()` — auto-discovers and loads all JSON files in `config/game_types/`
  - `get_game_type(game_type_id: str) -> GameTypeConfig` — returns config or raises `UnknownGameTypeError`
  - `list_game_types() -> list[GameTypeConfig]` — returns all registered game types, sorted by name
  - `get_default_animations(game_type_id: str) -> list[AnimationSpec]` — returns the full animation spec list for a game type by joining `game_types/*.json` with `animation_requirements/*.json`
  - `get_refinement_profile(game_type_id: str) -> RefinementProfile` — loads the linked refinement profile
  - `has_game_type(game_type_id: str) -> bool` — existence check
  - `register_custom(config_path: Path) -> None` — register a user-provided game type config at runtime
- **Game type definitions** (3 built-in types):
  - **Platformer 2D** (`platformer_2d`):
    - Canvas: 128x256, FPS: 12, Perspective: side_view, Alignment: bottom
    - 12 default animations: idle (6f), run (8f), jump (4f), fall (4f), attack (6f), hurt (3f), death (8f), crouch (4f), dash (4f), wall_slide (4f), climb (6f), land (3f)
    - Art style: "Clean silhouette, high contrast edges, distinct from background, side-facing"
  - **Top-Down RPG** (`top_down_rpg`):
    - Canvas: 64x64, FPS: 10, Perspective: top_down, Alignment: center
    - 6 animations x 4 directions (down, up, left, right) = 24 total variants: idle (4f), walk (6f), attack (4f), cast (6f), hurt (2f), death (6f)
    - `directions: ["down", "up", "left", "right"]` — directional variant field
    - Art style: "Chibi proportions, readable at small scale, distinct directional silhouettes"
  - **Card/Battler** (`card_battler`):
    - Canvas: 256x384, FPS: 12, Perspective: front_facing, Alignment: bottom
    - 7 default animations: idle (8f), attack (8f), special (10f), hurt (4f), death (10f), victory (8f), summon (10f)
    - Art style: "Detailed full-body art, dramatic poses, VFX-friendly with clean edges"
- **Custom `UnknownGameTypeError`** exception for clear error messages

## Implementation Notes
- The registry is a singleton — only one instance should exist per process, lazy-initialized on first access
- Use `@functools.lru_cache` on the module-level `get_registry()` function for singleton behavior (simpler than metaclass)
- Animation specs come from two sources: `game_types/*.json` has the animation ID list, `animation_requirements/*.json` has the detailed specs (frames, loop, category, etc.) — the registry joins them
- For top-down RPG, the `get_default_animations()` method should expand directional variants: `walk` becomes `walk_down`, `walk_up`, `walk_left`, `walk_right` — each as a separate `AnimationSpec` with a `direction` field
- The `register_custom()` method enables user-provided game types without modifying package files — validate the JSON against the schema before accepting
- Sort animations by priority (required first, then optional) then alphabetically within each priority group
- The registry should log which configs it loaded on initialization (using `debug()` from T005)

## Acceptance Criteria
- `get_registry().list_game_types()` returns exactly 3 game types
- `get_registry().get_game_type("platformer_2d")` returns a valid `GameTypeConfig` with canvas 128x256
- `get_registry().get_game_type("nonexistent")` raises `UnknownGameTypeError`
- `get_registry().get_default_animations("platformer_2d")` returns 12 `AnimationSpec` objects
- `get_registry().get_default_animations("top_down_rpg")` returns 24 directional animation specs
- `get_registry().get_default_animations("card_battler")` returns 7 `AnimationSpec` objects
- `get_registry().get_refinement_profile("platformer_2d")` returns the linked refinement profile
- `register_custom(path_to_valid_json)` adds a 4th game type to the registry
- `register_custom(path_to_invalid_json)` raises `ValueError` with validation details
- `has_game_type("platformer_2d")` returns `True`
- Multiple calls to `get_registry()` return the same instance (singleton)

## Files
- `animation_forge/config/registry.py` (create)
- `animation_forge/config/exceptions.py` (create)
