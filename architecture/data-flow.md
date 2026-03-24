# Data Flow

## Session Directory Structure

```
output/session_{character}/
├── session_config.json              ← Full pipeline state (resumable)
├── game_plan.json                   ← Animation requirements
├── character_bible.json             ← Character description for consistency
├── references/                      ← User-provided character reference images
│   ├── front_001.png ... front_004.png
│   ├── action_001.png ... action_004.png
│   └── selected_reference.png       ← User's chosen reference
├── videos/                          ← User-provided animation videos (generated in Grok web UI)
│   ├── idle.mp4
│   ├── walk.mp4
│   └── ...
├── video_manifest.json              ← Prompt→video mappings
├── prompt_plan.json                 ← All generated prompts
├── frames/
│   ├── raw/{anim_id}/              ← Phase 3: extracted frames (RGB)
│   ├── nobg/{anim_id}/            ← Phase 4: background-removed (RGBA)
│   ├── segmented/{anim_id}/       ← Phase 5: action-range trimmed
│   └── refined/{anim_id}/         ← Phase 6: game-ready refined
├── export/Sprites/                 ← Phase 7: packed spritesheets
├── {character}_animations/         ← Final output package
│   ├── Sprites/*.png
│   ├── Animator/{character}_controller.json
│   ├── Animator/{character}AnimatorParams.cs
│   ├── metadata.json
│   └── IMPORT_GUIDE.md
├── {character}_animations.zip      ← Deliverable
└── error_log.json                  ← Error tracking (if any)
```

## Phase-by-Phase I/O

| Phase | Input | Output | Session Keys Updated |
|-------|-------|--------|---------------------|
| 0 — Game Def | User input (genre, inspiration) | `game_plan.json` | `game_plan`, `game_type` |
| 1 — Character | User input (concept) + imported images | `character_bible.json`, `references/`, `prompts/image_prompts.json` | `character_bible`, `primary_reference` |
| 2 — Video Gen | GamePlan + user-imported videos | `videos/`, `video_manifest.json`, `prompt_plan.json` | `videos`, `video_manifest` |
| 3 — Extract | Videos (.mp4) | `frames/raw/{anim}/` | `raw_frames`, `extraction_meta` |
| 4 — BG Remove | Raw frames | `frames/nobg/{anim}/` | `nobg_frames`, `bg_method_used` |
| 5 — Segment | NoBG frames + GamePlan | `frames/segmented/{anim}/` | `animation_map` |
| 6 — Refine | Segmented frames | `frames/refined/{anim}/` | `refined_frames`, `global_bbox`, `refinement_canvas` |
| 7 — Export | Refined frames | ZIP package | `export_manifest` |

## Frame Naming Convention

All frames: `frame_0001.png` (1-indexed, 4-digit zero-padded)

## External Generation Workflow

Image and video generation happens outside the pipeline:
1. Tool generates optimized prompts and displays them in Rich panels
2. User copies prompts into Grok's web UI and generates images/videos
3. User provides file paths back to the pipeline for import and validation
4. Pipeline processes imported files through the remaining phases
