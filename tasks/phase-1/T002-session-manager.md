# T002 — Session Manager

## Metadata
- **Phase**: 1 — Foundation
- **Complexity**: Medium
- **Agent**: pipeline
- **Depends On**: T001
- **Blocks**: T009, T013, T016, T030
- **Branch**: feat/T002-session-manager

## Objective
Implement the v2 session management system with atomic JSON persistence, supporting full pipeline interrupt/resume at any phase boundary.

## Requirements
- Define `SessionV2` dataclass with all fields:
  - `session_id: str` — UUID4
  - `version: str` — always `"2.0"`
  - `created_at: str` — ISO 8601 timestamp
  - `updated_at: str` — ISO 8601 timestamp
  - `character_name: str` — user-provided character name
  - `game_plan: dict | None` — serialized GamePlan (populated in Phase 2)
  - `character_bible: dict | None` — serialized CharacterBible (populated in Phase 3)
  - `videos: list[dict]` — list of video metadata (path, animation_id, status, duration)
  - `animation_map: dict` — maps animation_id → list of frame paths
  - `game_profile: dict | None` — game type config snapshot
  - `refined_frames: dict` — maps animation_id → list of refined frame paths
  - `global_bbox: dict | None` — {x, y, width, height} for cross-animation normalization
  - `refinement_canvas: dict | None` — {width, height} final output canvas
  - `phases_completed: list[str]` — ordered list of completed phase names
  - `current_phase: str | None` — phase in progress (None if idle)
  - `errors: list[dict]` — logged errors with phase, message, timestamp
- Implement core functions:
  - `new_session(character_name: str, output_dir: Path) -> SessionV2` — creates session dir, writes initial JSON
  - `load_session(session_dir: Path) -> SessionV2` — loads and validates from `session.json`
  - `save_session(session: SessionV2, session_dir: Path) -> None` — atomic write (write to `.tmp`, then rename)
  - `mark_phase_complete(session: SessionV2, phase: str) -> None` — appends to `phases_completed`, clears `current_phase`
  - `mark_phase_started(session: SessionV2, phase: str) -> None` — sets `current_phase`
  - `find_latest_session(output_dir: Path) -> Path | None` — finds most recent session dir
  - `get_session_summary(session: SessionV2) -> dict` — returns human-readable status summary
- Session directory layout:
  ```
  output/{character_name}_{session_id[:8]}/
  ├── session.json
  ├── videos/
  ├── frames/
  ├── refined/
  ├── spritesheets/
  └── logs/
  ```

## Implementation Notes
- **Atomic writes are critical**: always write to `session.json.tmp` then `Path.rename()` — prevents corruption on crash
- Use `dataclasses.asdict()` for serialization, custom `from_dict()` classmethod for deserialization
- Validate session version on load — reject v1 sessions with a clear error message
- `phases_completed` order matters: `["game_definition", "character_design", "video_generation", "extraction", "refinement", "export"]`
- Session directory name format: `{character_name}_{session_id[:8]}` (e.g., `purple_mage_a1b2c3d4`)
- All paths stored in session JSON should be relative to the session directory — enables session portability
- Use `json.dumps(indent=2)` for human-readable session files
- Log errors non-fatally: `session.errors.append({"phase": phase, "message": str(e), "timestamp": now_iso()})` then save
- Thread safety is not required (single-process CLI), but atomic writes protect against Ctrl+C interrupts

## Acceptance Criteria
- `new_session()` creates the session directory with all subdirectories
- `session.json` is valid JSON and contains all schema fields
- `load_session()` round-trips correctly: `load(save(session)) == session`
- Atomic write: if process is killed during `save_session()`, the previous `session.json` remains intact
- `mark_phase_complete()` appends exactly once (idempotent — no duplicates)
- `find_latest_session()` returns the most recently modified session directory
- Loading a v1 session raises `ValueError` with migration guidance
- All paths in session JSON are relative, not absolute

## Files
- `animation_forge/session.py` (create)
- `animation_forge/utils/paths.py` (create — path helper utilities)
