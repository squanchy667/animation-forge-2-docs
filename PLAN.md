# AnimationForge v2 — Master Plan

## Vision

Transform AnimationForge from a video-processing pipeline into a **complete game animation studio**. v2 starts at the concept stage (game type, inspiration, character idea) and delivers Unity-ready sprite packages — orchestrating AI generation, intelligent processing, and game-specific refinement.

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    CLI (Click + Rich)                     │
├─────────┬─────────┬─────────┬─────────┬─────────────────┤
│ Phase 0 │ Phase 1 │ Phase 2 │ Phase 3 │ Phases 4-7      │
│ Game    │ Char    │ Video   │ Frame   │ BG Removal →     │
│ Def     │ Design  │ Gen     │ Extract │ Segment →        │
│         │         │         │         │ Refine → Export  │
├─────────┴─────────┴─────────┴─────────┴─────────────────┤
│                    Shared Infrastructure                  │
│  session.py │ prompts/    │ motion.py │ game_research.py │
├──────────────────────────────────────────────────────────┤
│                    Configuration Layer                    │
│  game_types/ │ refinement_profiles/ │ prompt_templates/  │
└──────────────────────────────────────────────────────────┘
```

## Tech Stack

| Category | Technology | Purpose |
|----------|-----------|---------|
| Language | Python 3.10+ | Type hints, pathlib, dataclasses |
| CLI | Click 8.1+ | Commands, options, argument parsing |
| Terminal UI | Rich 13+ | Progress bars, tables, panels, styled output |
| AI Images | Grok (via web UI) | Character reference image generation (user copies prompts) |
| AI Video | Grok (via web UI) | Animation video generation (user copies prompts) |
| AI Research | Anthropic Claude API | Game research, vision analysis |
| BG Removal | rembg 2.0+ (isnet-anime) | Subject isolation from AI video |
| Image | Pillow 10+, numpy, scipy | Frame processing, cleanup, packing |
| Video | ffmpeg/ffprobe (system) | Frame extraction |
| Export | Unity AnimatorController JSON + C# | Game engine integration |

## Game Types

### 2D Platformer / Roguelite / Metroidvania
**References**: Hollow Knight (12fps, 6-frame idles), Celeste (4-frame idles, programmatic juice), Dead Cells (24fps, 10+ frame runs), Shovel Knight (NES-economical 2-4 frames)

| Animation | Frames | Type | Motion Description |
|-----------|--------|------|--------------------|
| idle | 6 | loop | Subtle breathing, weight shift |
| walk | 8 | loop | Full step cycle, arm swing |
| run | 8 | loop | Full stride, lean forward |
| jump | 4 | one-shot | Crouch → launch → peak |
| fall | 3 | loop | Descent pose, limbs spread |
| land | 3 | one-shot | Impact → recovery squat |
| dash | 4 | one-shot | Blur → travel → stop |
| attack_1 | 6 | one-shot | Light/fast slash or punch |
| attack_2 | 6 | one-shot | Heavy swing or combo |
| block | 4 | one-shot | Shield/guard raise |
| hurt | 3 | one-shot | Flinch backward |
| death | 8 | one-shot | Collapse sequence |

**Canvas**: 128×256, **FPS**: 12, **Perspective**: side view, **Alignment**: bottom

### Top-Down RPG
**References**: Stardew Valley (1-frame idle, 4-frame walk), Zelda ALttP (8-frame walk, 3-frame attack), Pokemon Gen V (12-30 frame battle sprites), Minish Cap (8-frame walk)

| Animation | Frames/Dir | Type | Directions |
|-----------|-----------|------|------------|
| idle | 2 | loop | 4 (up/down/left/right) |
| walk | 6 | loop | 4 |
| attack | 4 | one-shot | 4 |
| cast | 5 | one-shot | 4 |
| hurt | 2 | one-shot | 1 (front) |
| death | 5 | one-shot | 1 (front) |

**Canvas**: 64×64, **FPS**: 10, **Perspective**: top down, **Alignment**: center

### Card / Battler
**References**: Slay the Spire (12-20 frame Spine idles), Darkest Dungeon (8-12 frame puppet anims), Monster Train (8-12 keyframe units)

| Animation | Frames | Type | Notes |
|-----------|--------|------|-------|
| idle | 10 | loop | Breathing, sway — viewer stares at this |
| attack_1 | 8 | one-shot | Primary strike |
| attack_2 | 10 | one-shot | Heavy / special |
| special | 12 | one-shot | Ultimate ability |
| block | 5 | one-shot | Defensive stance |
| hurt | 5 | one-shot | Damage reaction |
| death | 10 | one-shot | Dramatic collapse |

**Canvas**: 256×384, **FPS**: 12, **Perspective**: front facing, **Alignment**: bottom

## Phase Overview

| Phase | Theme | Tasks | Key Deliverable |
|-------|-------|-------|-----------------|
| 1 | Foundation | T001-T005 | Project scaffold, session, CLI, config, Rich UI |
| 2 | Game Definition | T006-T009 | Game type registry, research module, GamePlan generator |
| 3 | Character Designer | T010-T013 | Prompt generator, character bible, image prompts + import |
| 4 | Video Generation | T014-T016 | Animation prompt engine, video import manager |
| 5 | Processing Pipeline | T017-T020 | Frame extraction, BG removal, segmentation |
| 6 | Game Refinement | T021-T024 | BBox, keypose selection, cleanup, refinement profiles |
| 7 | Export & Package | T025-T028 | Spritesheets, Unity export, metadata, ZIP |
| 8 | Integration & Polish | T029-T032 | E2E orchestration, resume, error recovery, validation |

**Total**: 32 tasks, 8 phases

## v1 Lessons Encoded

These are not aspirational — they are **proven patterns** from AnimationForge v1 production runs:

1. **rembg > chroma key** — AI video has non-green scene elements; rembg isolates subject entirely
2. **Skip first 4 frames** — Every AI green screen video has dark/purple frames before green stabilizes
3. **Three-layer cleanup** — Green kill → low-saturation smoke kill → outer edge band (3px erosion)
4. **Motion-aware keypose selection** — Cumulative motion milestones beat even time-based subsampling
5. **Global bounding box** — Scan ALL animations to find max character extent; ensures consistent scale
6. **Binary alpha threshold** — alpha > 100 → 255, else → 0; crisp sprite edges at game scale
7. **Sharpen after resize** — UnsharpMask(radius=1, percent=40, threshold=2) after LANCZOS downscale
8. **Aggressive trim** — Cut 15% (locomotion) or 20% (combat) from each edge beyond auto-trim
9. **Bottom-align** — Feet anchored to canvas bottom for ground-based characters
10. **Consistent canvas** — Same size across all characters and animations
11. **1 video = 1 animation** — Simplest mapping wins; multi-segment adds complexity for little gain
12. **Session persistence** — JSON state file enables interrupt/resume at any phase
13. **Never-crash pipeline** — Per-phase try/catch with meaningful fallbacks; always produce output
14. **pathlib.Path everywhere** — Never string concatenation for file paths

## Grok Integration (Manual via Web UI)

AnimationForge v2 does NOT call the Grok API directly. Instead, it generates optimized prompts that the user copies into Grok's web UI to generate images and videos manually. The user then provides the resulting files back to the pipeline.

### Workflow
1. **Prompt Generation**: The tool builds optimized prompts based on CharacterBible and GamePlan
2. **Display**: Prompts are shown in copy-friendly Rich panels
3. **Manual Generation**: User copies prompts into Grok's web UI and generates images/videos
4. **File Import**: User provides the resulting files back to the pipeline via file paths or directory

### Image Prompts
- For character reference images (front, side, action poses)
- Character consistency via Character Bible (verbatim description reuse)
- Always include "solid bright green background" for background removal pipeline

### Video Prompts
- For animation videos (one per animation type)
- Duration recommendations: 5s (simple), 8s (medium), 10s (complex)
- Always include "solid bright green background" and "no camera movement, fixed camera angle"

### Prompt Best Practices
- Structure: `Medium > Subject > Wardrobe > Environment > Lighting > Camera`
- Negative prompts do NOT work in Grok — always describe what you want, never what you don't want
- Character bible description inserted verbatim in every prompt for visual consistency
- Genre-aware templates: platformer (side view), top-down RPG (3/4 view), card/battler (front facing)
