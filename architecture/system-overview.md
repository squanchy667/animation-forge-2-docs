# System Overview

## Architecture Diagram

```
┌──────────────────────────────────────────────────────────────────┐
│                         CLI Layer (Click)                         │
│  main.py: run | resume | preview                                 │
├──────────┬──────────┬──────────┬──────────┬──────────────────────┤
│ Phase 0  │ Phase 1  │ Phase 2  │ Phases   │ Phase 7              │
│ Game     │ Char     │ Video    │ 3-6      │ Export               │
│ Def      │ Design   │ Gen      │ Process  │ & Package            │
│          │          │          │ Pipeline │                      │
├──────────┴──────────┴──────────┴──────────┴──────────────────────┤
│                      Shared Infrastructure                        │
│                                                                   │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌────────────┐ │
│  │ prompts/    │ │ vision.py   │ │ motion.py   │ │ session.py │ │
│  │ PromptGen   │ │ Claude API  │ │ Pose+Motion │ │ Persistence│ │
│  └─────────────┘ └─────────────┘ └─────────────┘ └────────────┘ │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌────────────┐ │
│  │ research.py │ │spritesheet  │ │unity_export │ │ ui.py      │ │
│  │ Game Lookup │ │ .py Packer  │ │ .py C#+JSON │ │ Rich Utils │ │
│  └─────────────┘ └─────────────┘ └─────────────┘ └────────────┘ │
├──────────────────────────────────────────────────────────────────┤
│                      Configuration Layer                          │
│                                                                   │
│  config/game_types/        → 3 game type presets                 │
│  config/refinement_profiles/ → Per-game-type cleanup configs     │
│  config/animation_requirements/ → Default animation specs        │
│  config/prompt_templates/  → Grok image+video prompt templates   │
└──────────────────────────────────────────────────────────────────┘
```

## Module Responsibilities

| Module | File | Purpose |
|--------|------|---------|
| CLI | `main.py` | Click commands, pipeline orchestration, Rich output |
| Game Definition | `phases/p0_game_def.py` | Genre selection, research, GamePlan generation |
| Character Designer | `phases/p1_character.py` | Bible builder, image prompt display + import |
| Video Generator | `phases/p2_video_gen.py` | Animation prompt display + video import |
| Frame Extraction | `phases/p3_extract.py` | ffmpeg frame extraction |
| BG Removal | `phases/p4_bg_removal.py` | rembg + fallback + 3-layer cleanup |
| Segmentation | `phases/p5_segment.py` | Video→animation mapping, action range detection |
| Refinement | `phases/p6_refine.py` | BBox, keypose selection, cleanup, alignment |
| Export | `phases/p7_export.py` | Spritesheets, Unity files, metadata, ZIP |
| Prompt Engine | `prompts/engine.py` | Optimized Grok prompt generation (no API calls) |
| Vision | `utils/vision.py` | Claude API for research + frame analysis |
| Motion | `utils/motion.py` | Pose signatures, motion scoring, action detection |
| Session | `utils/session.py` | JSON persistence, interrupt/resume |
| Research | `utils/research.py` | Web search + Claude for game animation specs |
| Spritesheet | `utils/spritesheet.py` | Grid packing, resize, PPU calculation |
| Unity Export | `utils/unity_export.py` | AnimatorController + C# generation |
| UI | `utils/ui.py` | Rich console, progress bars, styled output |
| Config | `utils/config.py` | Config loader with validation |

## Data Flow

```
User Input → Game Definition → GamePlan (JSON)
                                    ↓
User Input → Character Bible → Image Prompts → [User generates in Grok] → Reference Image
                                    ↓
GamePlan + Reference → Video Prompts → [User generates in Grok] → Videos (.mp4)
                                    ↓
Videos → ffmpeg → Raw Frames → rembg → NoBG Frames
                                    ↓
NoBG → Segmentation → Per-Animation Frames
                                    ↓
Segmented → Global BBox → Keypose Selection → Cleanup → Refined Frames
                                    ↓
Refined → Spritesheets + AnimatorController + Metadata → ZIP Package
```

## Key Design Decisions

1. **Config-driven everything** — Game types, refinement profiles, prompt templates are JSON configs, not hardcoded
2. **Session persistence** — Every phase saves state; interrupt anywhere, resume from last completed phase
3. **Never-crash pipeline** — Per-phase try/catch; partial results are still useful
4. **1 video = 1 animation** — Simplest mapping, proven in v1
5. **Separate spritesheet per animation** — Easier Unity import than atlas
6. **Fixed-cell grid** — Unity Sprite Editor auto-slices without manual intervention
7. **Bottom-align** — Standard for ground-based 2D characters (platformer, card/battler)
8. **Motion-aware selection** — Proven superior to time-based subsampling in v1
