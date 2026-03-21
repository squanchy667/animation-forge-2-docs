# T008 — GamePlan Schema & Generator

## Metadata
- **Phase**: 2 — Game Definition
- **Complexity**: High
- **Agent**: pipeline
- **Depends On**: T006
- **Blocks**: T009, T014, T017
- **Branch**: feat/T008-gameplan-schema

## Objective
Define the GamePlan data schema and implement the generator that merges game type defaults with research results to produce a complete, validated plan for the entire animation pipeline.

## Requirements
- **GamePlan dataclass** (`animation_forge/schemas/gameplan.py`):
  ```python
  @dataclass
  class GamePlan:
      game_type: str                          # e.g., "platformer_2d"
      inspiration_game: str | None            # e.g., "Hollow Knight"
      research_results: GameResearchResult | None
      animations: list[PlannedAnimation]      # full animation list
      canvas: CanvasSize                      # target output size
      fps: int                                # target playback FPS
      perspective: str                        # "side_view", "top_down", "front_facing"
      alignment: str                          # "bottom", "center"
      art_style: str                          # style description for image/video generation
      total_frames: int                       # sum of all animation frames
      estimated_videos: int                   # number of video generation calls needed
      estimated_cost: CostEstimate            # cost breakdown
      created_at: str                         # ISO 8601
      notes: str                              # any user overrides or research notes
  ```
- **PlannedAnimation dataclass**:
  ```python
  @dataclass
  class PlannedAnimation:
      id: str                     # e.g., "idle", "run", "attack_down"
      name: str                   # display name, e.g., "Idle", "Run"
      category: str               # "locomotion", "combat", "reaction", "special", "transition"
      frames: int                 # target frame count
      loop: bool                  # whether animation loops
      type: str                   # "subtle_motion", "full_body", "impact", "arc", "sequence"
      motion_description: str     # natural language description of the motion
      video_duration: float       # estimated video length in seconds
      prompt_hints: str           # additional prompt guidance for generation
      direction: str | None       # for directional variants: "down", "up", "left", "right"
      priority: str               # "required", "optional", "stretch"
      source: str                 # "default", "research", "user_override"
  ```
- **CostEstimate dataclass**:
  ```python
  @dataclass
  class CostEstimate:
      image_generation: float     # character sheet + pose references
      video_generation: float     # animation videos
      ai_analysis: float          # Claude API calls (research, analysis, refinement)
      total: float                # sum
      currency: str               # "USD"
      model_prices: dict          # per-model price assumptions used
  ```
- **GamePlanGenerator class** (`animation_forge/phases/gameplan.py`):
  - `generate(game_type_id: str, research: GameResearchResult | None = None, overrides: dict | None = None) -> GamePlan`
  - Merge strategy (per animation):
    1. Start with game type defaults from registry
    2. If research found the same animation: adopt research frame count if confidence > 0.5
    3. If research found animations not in defaults: add as "optional" priority with source="research"
    4. If user overrides specified: apply last (highest priority)
  - Calculate `video_duration` from frame count: `frames / fps * 1.5` (1.5x buffer for extraction)
  - Calculate `estimated_videos`: one video per animation (or one per direction for directional types)
  - Calculate `estimated_cost` using model price assumptions:
    - Image generation (xAI Grok): ~$0.07 per image, estimate 3-5 images (character sheet + poses)
    - Video generation (xAI Grok): ~$0.10 per video
    - Claude API (haiku for analysis): ~$0.001 per call, estimate 5-10 calls
    - Claude API (sonnet for refinement decisions): ~$0.01 per call, estimate 2-3 calls
- **Comparison output**:
  - `generate_comparison(plan: GamePlan) -> Table` — Rich table comparing defaults vs research vs final plan per animation
  - Columns: Animation, Default Frames, Research Frames, Final Frames, Source, Loop, Priority
  - Color coding: green for matches, yellow for research overrides, blue for user overrides
- **Serialization**:
  - `GamePlan.to_dict() -> dict` — JSON-serializable dict
  - `GamePlan.from_dict(data: dict) -> GamePlan` — reconstruct from JSON
  - Save to session as `game_plan.json`
- **Validation**:
  - Total frames must be > 0
  - All animation IDs must be unique
  - Canvas dimensions must be powers of 2 or common sprite sizes (16, 32, 48, 64, 96, 128, 192, 256, 384, 512)
  - FPS must be between 1 and 60
  - Video duration must be between 0.5 and 10.0 seconds

## Implementation Notes
- The merge strategy is the core logic — it must handle three data sources (defaults, research, user) cleanly
- Use `dataclasses.replace()` for creating modified copies of immutable specs
- For top-down RPG: expand directional animations during generation, not after — the GamePlan should contain all 24 variants explicitly (idle_down, idle_up, idle_left, idle_right, etc.)
- `prompt_hints` should be auto-generated from the motion description + perspective + art style — e.g., for a platformer run: "Side view running cycle, arms and legs in full stride, clean silhouette against transparent background"
- Cost estimates are rough — include a `model_prices` dict in `CostEstimate` so the user can see the assumptions
- The comparison table is critical for user trust — show exactly what was changed and why
- Animations from research that don't map to any default (e.g., a unique special move) should be flagged as "optional" with a note explaining the source
- `video_duration` = `frames / fps * 1.5` — the 1.5x buffer ensures enough raw frames for keyframe selection (learned from v1: extracting exactly N frames from an N-frame video yields near-identical frames)

## Acceptance Criteria
- `generate("platformer_2d")` with no research produces a GamePlan with 12 animations matching defaults
- `generate("platformer_2d", research=hollow_knight_research)` merges research frame counts where confidence > 0.5
- `generate("top_down_rpg")` produces a GamePlan with 24 directional animation variants
- All `PlannedAnimation` objects have non-empty `motion_description` and `prompt_hints`
- `estimated_cost.total` is a reasonable number (typically $1-5 for a full character)
- `generate_comparison(plan)` returns a Rich Table with color-coded source indicators
- `GamePlan.to_dict()` and `GamePlan.from_dict()` round-trip correctly
- Validation rejects duplicate animation IDs
- Validation rejects canvas size 100x100 (not a standard sprite size)
- Validation rejects FPS of 0 or 120
- User overrides (e.g., `{"idle": {"frames": 10}}`) are applied correctly and marked as source="user_override"
- GamePlan saves to `game_plan.json` in the session directory

## Files
- `animation_forge/schemas/__init__.py` (create)
- `animation_forge/schemas/gameplan.py` (create)
- `animation_forge/schemas/cost.py` (create)
- `animation_forge/phases/gameplan.py` (create)
