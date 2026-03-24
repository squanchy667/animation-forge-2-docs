# T011 — Character Bible Builder

## Metadata
- **Phase**: 3 — Character Designer
- **Complexity**: Medium
- **Agent**: pipeline agent
- **Depends On**: T001
- **Blocks**: T012, T013
- **Branch**: feat/T011-character-bible-builder

## Objective
Build an interactive character concept builder that produces a `CharacterBible` dataclass — the single source of truth for all character attributes — with a bible-to-prompt method that converts the bible into a verbatim description string reused across ALL image and video prompts for visual consistency. The output prompts are displayed for the user to copy into Grok's web UI manually.

## Requirements
- `CharacterBible` dataclass with fields:
  - `name`: character name
  - `role_class`: role or class (e.g., "warrior", "mage", "rogue")
  - `physical_description`: nested dataclass with `height`, `build`, `skin_tone`, `hair` (style + color), `eyes` (color + shape), `distinguishing_marks` (scars, tattoos, etc.)
  - `wardrobe`: nested dataclass with `outfit_description`, `armor` (type + material), `weapons` (list), `accessories` (list), `color_palette` (primary + secondary + accent colors)
  - `art_style`: string matching game type — "pixel art", "HD sprites", "painted", etc.
  - `personality_keywords`: list of strings for pose/expression guidance (e.g., "fierce", "calm", "playful")
- `to_prompt()` method: converts `CharacterBible` into a flat, verbatim description string optimized for image generation prompts
  - Example output: "a tall muscular male warrior with tan skin, short black hair, brown eyes, a scar across left cheek, wearing silver plate armor with red cape, wielding a broadsword, pixel art style"
  - This string is inserted verbatim into every Grok prompt for consistency
- Genre-aware defaults:
  - **Platformer**: emphasize visible silhouette, distinct outline, readable at small scale
  - **Top-Down RPG**: distinguishable from above, clear head/shoulder shape, directional clarity
  - **Card/Battler**: expressive face and pose, detailed upper body, dramatic features
- Serialize to / deserialize from `character_bible.json` in session directory
- Validation: required fields must be non-empty, color values should be descriptive strings

## Implementation Notes
- Use Python `dataclasses` with `@dataclass` decorator, not Pydantic (keep dependencies light)
- `to_prompt()` should concatenate fields in a deliberate order: physical → wardrobe → weapons → style — this order matters for prompt coherence
- Genre defaults should be a dict mapping game type to suggested `art_style` and `personality_keywords` defaults
- JSON serialization: use `dataclasses.asdict()` for export, custom `from_dict()` classmethod for import
- Keep the prompt string under ~200 words to leave room for animation/view-specific suffixes
- Distinguishing marks are optional but improve cross-prompt consistency significantly
- The bible is used purely as input to the prompt generator engine (T010) — no API calls originate from this module

## Acceptance Criteria
- [ ] `CharacterBible` dataclass contains all specified fields with type hints
- [ ] `to_prompt()` produces a coherent, flat description string under 200 words
- [ ] Genre-aware defaults are applied based on game type input
- [ ] Serialization round-trips: `from_dict(asdict(bible))` produces equivalent object
- [ ] `character_bible.json` is saved to and loaded from session directory correctly
- [ ] Required field validation raises clear errors on empty/missing values
- [ ] No API calls, no network dependencies anywhere in this module

## Files
- `animation_forge/character/bible.py` — `CharacterBible` and nested dataclasses
- `animation_forge/character/__init__.py` — Package exports
- `animation_forge/character/genre_defaults.py` — Genre-to-defaults mapping
- `tests/character/test_bible.py` — Unit tests for dataclass, serialization, prompt generation
