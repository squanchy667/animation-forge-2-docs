# T026 — Unity Export

## Metadata
- **Phase**: 7 — Export & Package
- **Complexity**: Medium
- **Agent**: unity
- **Depends On**: T001
- **Blocks**: T028
- **Branch**: feat/T026-unity-export

## Objective
Generate an AnimatorController JSON scaffold and a C# AnimatorParams helper class, providing a ready-to-import Unity animation setup tailored to the character's game type and available animations.

## Requirements
- **AnimatorController JSON scaffold** (`{character}_controller.json`):
  - States for each animation that actually exists in the character's set
  - Default state: `idle`
  - Transitions based on genre conventions (see genre-specific rules below)
  - Parameters — only include parameters for animations that exist:
    - `Speed` (Float) — if walk/run exist
    - `IsGrounded` (Bool) — if jump/fall/land exist
    - `AttackTrigger` (Trigger) — if attack exists
    - `HurtTrigger` (Trigger) — if hurt exists
    - `DeathTrigger` (Trigger) — if death exists
    - `CastTrigger` (Trigger) — if cast exists
    - `BlockTrigger` (Trigger) — if block exists
    - `SpecialTrigger` (Trigger) — if special exists
  - Per-state metadata: animation clip name, speed multiplier (1.0 default), loop flag from refinement profile
- **C# AnimatorParams helper class** (`{character}AnimatorParams.cs`):
  - Namespace: `AnimationForge.{CharacterName}` (PascalCase character name)
  - Static readonly string constants for all parameter names (e.g., `public static readonly string Speed = "Speed";`)
  - Static methods for each parameter: `SetSpeed(Animator anim, float value)`, `SetGrounded(Animator anim, bool value)`, `TriggerAttack(Animator anim)`, etc.
  - Only generate methods for parameters that exist in the controller
- **Template-based generation**: use simple Python string templates (f-strings or `str.format_map`) — no Jinja2 dependency needed
- **Genre-aware state machine rules**:
  - **Platformer**: idle↔walk↔run speed blend tree (Speed thresholds: 0→idle, 0.1→walk, 0.6→run), jump/fall/land chain (IsGrounded transitions), attack combo triggers, any-state→hurt, any-state→death
  - **Top-Down RPG**: idle↔walk with direction blending (Speed threshold: 0→idle, 0.1→walk), attack/cast triggers from any locomotion state, any-state→hurt, any-state→death
  - **Card/Battler**: idle as default, attack/special/block triggers from idle, hurt/death as any-state transitions, return-to-idle after each action
- Output paths:
  - `export/Animator/{character}_controller.json`
  - `export/Animator/{character}AnimatorParams.cs`

## Implementation Notes
- The JSON scaffold is NOT a native Unity `.controller` asset (binary) — it's a structured JSON that maps cleanly to Unity's Animator structure for manual or scripted import
- Template strings for the C# file should be stored as a multi-line constant in the module — no external template files needed for this simple case
- PascalCase conversion: `blue_warrior` → `BlueWarrior` — split on underscores, capitalize each segment
- Transition conditions use `AnimatorConditionMode` equivalents: `Greater`, `Less`, `Equals`, `If`, `IfNot`
- The controller JSON schema should match this structure:
  ```json
  {
    "name": "{character}_controller",
    "parameters": [...],
    "layers": [{
      "name": "Base Layer",
      "states": [...],
      "transitions": [...],
      "defaultState": "idle"
    }]
  }
  ```
- Speed blend thresholds are configurable per game type — store defaults in the controller template, allow override via game type config
- All paths via `pathlib.Path` — no `os.path`

## Acceptance Criteria
- AnimatorController JSON contains only states for animations that exist in the character's set
- Parameters list only includes parameters relevant to existing animations
- Transition rules follow genre-specific conventions (platformer speed blend, RPG direction blend, card/battler trigger-based)
- C# helper class compiles (valid C# syntax) with correct namespace
- C# helper class only contains methods for parameters present in the controller
- Default state is `idle` for all game types
- Any-state transitions to `hurt` and `death` exist when those animations are present
- Template generation produces deterministic output (same input → same output)
- Output files are written to `export/Animator/` directory

## Files
- `animation_forge/phases/unity_export.py` (create)
- `animation_forge/templates/animator_controller.py` — Controller JSON template builder (create)
- `animation_forge/templates/animator_params.py` — C# class template builder (create)
- `tests/phases/test_unity_export.py` (create)
