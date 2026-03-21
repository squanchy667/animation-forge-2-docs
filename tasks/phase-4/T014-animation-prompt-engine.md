# T014 — Animation Prompt Engine

## Metadata
- **Phase**: 4 — Animation Video Generation
- **Complexity**: High
- **Agent**: pipeline agent
- **Depends On**: T006, T008
- **Blocks**: T015
- **Branch**: feat/T014-animation-prompt-engine

## Objective
Build the animation prompt engine that takes a `GamePlan` and `CharacterBible` and generates optimized Grok video prompts for every animation, incorporating v1 learnings about motion descriptions, genre-specific camera angles, and duration calibration.

## Requirements
- **Prompt template structure**: `"[Character bible description], [animation motion description], [view] view, solid bright green background, smooth motion, [duration]s"`
- **Genre-specific prompt variations**:
  - **Platformer**: side view camera, emphasize horizontal/vertical motion, green screen background
  - **Top-Down RPG**: overhead / 3/4 view camera, generate 4 separate prompts per animation (one per cardinal direction: down, up, left, right)
  - **Card/Battler**: front view camera, emphasize upper body expressiveness, dramatic lighting
- **Per-animation motion descriptions** (encoding v1 learnings):
  - `idle`: "character standing still, subtle breathing motion, slight weight shift, relaxed pose"
  - `walk`: "character walking forward, full step cycle, natural arm swing, steady pace"
  - `run`: "character running forward, full stride cycle, leaning forward, arms pumping"
  - `jump`: "character crouching then launching upward into a jump, explosive push from ground to peak"
  - `attack_1`: "character performing a quick slashing attack with weapon, wind up then fast strike"
  - `attack_2`: "character performing a heavy overhead strike, slow windup then powerful downward slam"
  - `hurt`: "character flinching backward from impact, head snapping back, brief stagger"
  - `death`: "character collapsing to the ground, losing balance, dramatic fall"
  - `cast`: "character raising hands and channeling magical energy, glowing effect, focused stance"
  - `block`: "character raising shield or arms in defensive stance, bracing for impact"
  - `dodge`: "character dashing quickly to the side, evasive roll or sidestep"
  - Additional animation types should be extensible via a motion description registry
- **Video duration calculator**:
  - Simple animations (idle, walk, hurt, block): 5 seconds
  - Medium animations (run, attack_1, cast, dodge): 8 seconds
  - Complex animations (death, attack_2, special): 10 seconds
- **Output**: list of `AnimationPrompt` dataclass objects with fields: `anim_id`, `prompt_text`, `duration`, `view`, `reference_image_path`, `direction` (for top-down only)
- **Persistence**: save `prompt_plan.json` to session directory

## Implementation Notes
- The `[Character bible description]` portion comes from `CharacterBible.to_prompt()` — always inserted verbatim for consistency
- Motion descriptions are the most critical part — they were refined from v1 experience where vague prompts produced unusable video
- For top-down RPG: each animation generates 4 prompts (4 directions), so a plan with 8 animations produces 32 video prompts — this significantly affects cost. Display the multiplier clearly.
- The motion description registry should be a dict mapping `animation_type` → description string, making it easy to add new animation types without code changes
- Duration calculator should also be a simple dict mapping, not complex logic
- "solid bright green background" must appear in every prompt — this is essential for the background removal pipeline
- "smooth motion" suffix helps reduce jittery AI video artifacts
- Consider adding "no camera movement, fixed camera angle" to prevent unwanted camera pans in generated video
- `prompt_plan.json` should be human-readable (indented JSON) so users can manually edit prompts before generation if desired

## Acceptance Criteria
- [ ] Generates correct prompt for each animation type with bible description + motion description
- [ ] Genre-specific view/camera angle is applied correctly per game type
- [ ] Top-down RPG generates 4 directional variants per animation
- [ ] Duration calculator assigns correct duration per animation complexity tier
- [ ] All prompts include "solid bright green background" and "smooth motion"
- [ ] Returns `list[AnimationPrompt]` with all fields populated
- [ ] `prompt_plan.json` saved to session directory in human-readable format
- [ ] Motion description registry is extensible (add new types without code changes)
- [ ] Prompt text stays under reasonable token length (~100 words per prompt)

## Files
- `animation_forge/prompts/engine.py` — Main `AnimationPromptEngine` class
- `animation_forge/prompts/__init__.py` — Package exports
- `animation_forge/prompts/motion_descriptions.py` — Motion description registry
- `animation_forge/prompts/duration.py` — Duration calculator mapping
- `animation_forge/prompts/models.py` — `AnimationPrompt` dataclass
- `tests/prompts/test_engine.py` — Unit tests for prompt generation across all genres
- `tests/prompts/test_duration.py` — Unit tests for duration calculator
