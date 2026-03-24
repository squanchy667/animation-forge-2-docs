# T014 — Animation Prompt Engine

## Metadata
- **Phase**: 4 — Animation Video Generation
- **Complexity**: High
- **Agent**: pipeline agent
- **Depends On**: T010, T008
- **Blocks**: T016
- **Branch**: feat/T014-animation-prompt-engine

## Objective
Build the animation prompt engine that takes a `GamePlan` and `CharacterBible` and generates optimized Grok video prompts for every animation, incorporating v1 learnings about motion descriptions, genre-specific camera angles, and duration recommendations. Prompts are displayed for the user to copy into Grok's web UI manually — no API calls are made.

## Requirements
- **Prompt template structure**: `"[Character bible description], [animation motion description], [view] view, solid bright green background, smooth motion, no camera movement, fixed camera angle"`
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
- **Video duration recommendations** (guidance for user, not API parameters):
  - Simple animations (idle, walk, hurt, block): 5 seconds
  - Medium animations (run, attack_1, cast, dodge): 8 seconds
  - Complex animations (death, attack_2, special): 10 seconds
- **Prompt display**: all prompts displayed in Rich table/panels for user to copy:
  - Each prompt shows: animation name, prompt text, recommended duration, camera angle, motion tips
  - Group by animation for top-down RPG (show 4 directional variants together)
- **Output**: list of `AnimationPrompt` dataclass objects with fields: `anim_id`, `prompt_text`, `duration_recommendation`, `view`, `direction` (for top-down only), `notes_for_user`
- **Persistence**: save `prompt_plan.json` to session directory in human-readable (indented) format

## Implementation Notes
- The `[Character bible description]` portion comes from `CharacterBible.to_prompt()` — always inserted verbatim for consistency
- Motion descriptions are the most critical part — they were refined from v1 experience where vague prompts produced unusable video
- For top-down RPG: each animation generates 4 prompts (4 directions), so a plan with 8 animations produces 32 video prompts — display the multiplier clearly in the prompt plan summary
- The motion description registry should be a dict mapping `animation_type` → description string, making it easy to add new animation types without code changes
- Duration recommendations are guidance for the user when setting the duration slider in Grok's UI — they are not API parameters
- "solid bright green background" must appear in every prompt — essential for background removal pipeline
- "smooth motion" suffix helps reduce jittery AI video artifacts
- "no camera movement, fixed camera angle" prevents unwanted camera pans in generated video
- `prompt_plan.json` should be human-readable (indented JSON) so users can manually edit prompts before generation if desired
- Key Grok rule: negative prompts do NOT work — always describe what you want, never what you don't want
- Uses the prompt generator engine (T010) for core prompt construction, adds animation-specific motion descriptions and display formatting on top

## Acceptance Criteria
- [ ] Generates correct prompt for each animation type with bible description + motion description
- [ ] Genre-specific view/camera angle is applied correctly per game type
- [ ] Top-down RPG generates 4 directional variants per animation
- [ ] Duration recommendations are correct per animation complexity tier
- [ ] All prompts include "solid bright green background" and "smooth motion"
- [ ] All prompts include "no camera movement, fixed camera angle"
- [ ] No negative prompts appear in any generated prompt text
- [ ] Returns `list[AnimationPrompt]` with all fields populated including `notes_for_user`
- [ ] `prompt_plan.json` saved to session directory in human-readable format
- [ ] Motion description registry is extensible (add new types without code changes)
- [ ] Prompt text stays under reasonable length (~100 words per prompt)
- [ ] No API calls, no `xai_sdk`, no network dependencies anywhere in this module

## Files
- `animation_forge/prompts/animation_engine.py` — Main `AnimationPromptEngine` class
- `animation_forge/prompts/__init__.py` — Package exports
- `animation_forge/prompts/motion_descriptions.py` — Motion description registry
- `animation_forge/prompts/duration.py` — Duration recommendation mapping
- `animation_forge/prompts/models.py` — `AnimationPrompt` dataclass (shared with T010)
- `tests/prompts/test_animation_engine.py` — Unit tests for prompt generation across all genres
- `tests/prompts/test_duration.py` — Unit tests for duration recommendations
