# Test Plan

## Strategy

- **Dry-run mode** (`--dry-run`): Uses test fixture videos instead of requiring user-provided files
- **Per-phase validation**: Each phase verifies its own output before proceeding
- **E2E validation suite**: Tests all 3 game types end-to-end (T032)

## Test Types

| Type | Scope | When |
|------|-------|------|
| Config validation | Game types, refinement profiles load correctly | Phase 1 |
| Prompt generation tests | Image + video prompt correctness per genre | Phase 3-4 |
| Pipeline tests | Frame extraction, BG removal, segmentation with fixture videos | Phase 5 |
| Refinement tests | Frame counts match targets, canvas dimensions correct | Phase 6 |
| Export tests | Spritesheet grid valid, ZIP contains all files | Phase 7 |
| E2E validation | Full pipeline per game type with dry-run | Phase 8 |

## Validation Checks

1. All refined frames are exact canvas dimensions
2. Frame counts match refinement profile targets
3. Spritesheet grid has correct cell count
4. AnimatorController references only existing animations
5. ZIP contains all expected files
6. Session persistence: interrupt + resume produces same output
7. Prompt generation produces correct templates per genre
8. Error recovery: partial failure produces partial output
9. All 3 game types produce valid output

## Test Fixtures

- `tests/fixtures/platformer_idle.mp4` — 5s side-view idle on green screen
- `tests/fixtures/rpg_walk_down.mp4` — 5s top-down walk on green screen
- `tests/fixtures/battler_attack.mp4` — 5s front-facing attack on green screen
