# T024 — Refinement Orchestrator + Profiles

## Metadata
- **Phase**: 6 — Game Refinement
- **Complexity**: High
- **Agent**: pipeline
- **Depends On**: T004, T022, T023
- **Blocks**: T025, T029
- **Branch**: feat/T024-refinement-orchestrator

## Objective
Orchestrate the full 4-pass refinement pipeline per animation, loading game-type-specific refinement profiles that define per-animation parameters, and producing final game-ready sprite frames for all three supported game types.

## Requirements
- **4-pass refinement pipeline** (runs per animation):
  - **Pass 1 — Global bounding box normalization**: Apply the global bbox from T021 (computed once across all animations) to normalize spatial extent. Ensures consistent character scale.
  - **Pass 2 — Motion-aware keypose selection**: Run T022's keypose selection on the animation's segmented frames using `target_frames` from the refinement profile. Reduces frame count to the game-appropriate number.
  - **Pass 3 — Per-frame cleanup pipeline**: Run T023's 7-step cleanup on each selected keypose frame using per-animation parameters from the refinement profile.
  - **Pass 4 — Write refined frames**: Save cleaned frames to `frames/refined/{anim_id}/frame_0001.png` (1-indexed, 4-digit zero-padded).
- **Refinement profile loading**: Load from `config/refinement_profiles/{profile_name}.json` based on `game_plan.game_type`
- **Per-animation config** from the refinement profile:
  - `target_frames`: number of keyposes to select
  - `action_start` / `action_end`: optional manual override for action range (fraction 0.0-1.0)
  - `loop`: whether this animation loops (affects keypose selection)
  - `white_kill`: `[sat_threshold, val_threshold]` for smoke removal
  - `alpha_thresh`: binary alpha threshold value
  - `trim_pct`: additional trim percentage for bbox crop padding
  - `category`: locomotion / combat / transition / utility (drives trim aggressiveness)
- **Create refinement profiles for ALL 3 game types**:
  - **`platformer_2d.json`**: Side-view, 12 animations (idle, walk, run, jump, fall, land, attack_1, attack_2, cast, hurt, death, block). Canvas 128x256, bottom-align. Side-view specific: horizontal motion weighted higher.
  - **`top_down_rpg.json`**: Top-down, 6 animations (idle, walk, attack, cast, hurt, death) each with 4 directions (down, left, right, up). Canvas 128x128, center-align. Per-direction configs with center alignment.
  - **`card_battler.json`**: Front-facing, 7 animations (idle, attack, cast, hurt, death, victory, entrance). Canvas 192x256, bottom-align. Larger canvas for front-facing detail. Fewer frames per animation (card games are slower-paced).
- **Auto-activation**: Refinement runs for ALL game types (unlike v1 where only platformer had refinement). Triggered based on `game_plan.game_type` which maps to the profile name.
- **Session persistence**:
  - Save `refined_frames` dict: `anim_id` → list of refined frame paths
  - Save `refinement_canvas: [width, height]` for downstream spritesheet packing
  - Save per-animation refinement metadata: keyposes selected, passes completed, parameters used
- **Rich progress**: Per-animation progress bar showing current pass (1-4) and frame progress within pass 3

## Implementation Notes
- The orchestrator should be a class `RefinementOrchestrator` that takes a session and refinement profile, then exposes `refine_all()` and `refine_animation(anim_id)` methods
- Profile JSON structure:
  ```json
  {
    "game_type": "platformer_2d",
    "canvas": [128, 256],
    "alignment": "bottom",
    "intermediate_resolution": [784, 1168],
    "sharpen": {"radius": 1, "percent": 40, "threshold": 2},
    "animations": {
      "idle": {"target_frames": 8, "loop": true, "category": "locomotion", "white_kill": [0.25, 0.7], "alpha_thresh": 100, "trim_pct": 0.05},
      "walk": {"target_frames": 10, "loop": true, "category": "locomotion", ...},
      ...
    }
  }
  ```
- For animations not found in the profile, use sensible defaults: `target_frames=8`, `loop=false`, `category="utility"`, standard thresholds
- Top-Down RPG profile nests directions: `animations.walk.down`, `animations.walk.left`, etc. Each direction can have different `target_frames` if needed.
- Pass 1 (global bbox) is computed once in T021 and passed in — the orchestrator does not recompute it
- Pass 3 is the most compute-intensive — log per-frame timing for performance profiling
- Card battler canvas (192x256) is intentionally larger than platformer (128x256) — front-facing characters need more horizontal resolution
- Validate that profile `game_type` matches `game_plan.game_type` on load — raise config error on mismatch

## Acceptance Criteria
- Refinement orchestrator runs all 4 passes per animation in correct order
- Refinement profile is loaded from the correct JSON file based on game type
- Per-animation parameters from the profile control keypose count, cleanup thresholds, and alignment
- `platformer_2d.json` profile exists with 12 animation configs, 128x256 canvas, bottom-align
- `top_down_rpg.json` profile exists with 6 animations x 4 directions, 128x128 canvas, center-align
- `card_battler.json` profile exists with 7 animation configs, 192x256 canvas, bottom-align
- Animations not in the profile fall back to sensible defaults without errors
- Refined frames are written to `frames/refined/{anim_id}/frame_0001.png` with correct numbering
- `refined_frames` dict and `refinement_canvas` are saved to session
- Rich progress bars show per-animation pass status and per-frame progress in pass 3
- All three game types trigger refinement automatically (no manual activation needed)

## Files
- `animation_forge/phases/refinement/orchestrator.py` — Refinement orchestrator class
- `animation_forge/config/refinement_profiles/platformer_2d.json` — Platformer refinement profile
- `animation_forge/config/refinement_profiles/top_down_rpg.json` — Top-Down RPG refinement profile
- `animation_forge/config/refinement_profiles/card_battler.json` — Card Battler refinement profile
- `tests/phases/refinement/test_orchestrator.py` — Unit tests for orchestration flow
- `tests/config/test_refinement_profiles.py` — Validation tests for profile JSON structure
