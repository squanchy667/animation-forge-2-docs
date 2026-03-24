# Features

## Core Features

- **Game Definition** — Pick genre, name inspiration game, auto-research animation specs
- **Character Designer** — Interactive concept builder with Character Bible for prompt consistency
- **Image Prompt Generation** — Optimized Grok prompts for character reference images, displayed for user to copy into Grok's web UI
- **Video Prompt Generation** — Optimized Grok prompts for animation videos, displayed for user to copy into Grok's web UI
- **File Import** — Validate and import user-generated images and videos back into the pipeline
- **Frame Extraction** — ffmpeg with 4-frame skip (AI artifact removal)
- **Background Removal** — rembg (isnet-anime) + 3-layer cleanup pipeline
- **Motion-Aware Refinement** — Keypose selection by motion milestones, not time
- **Game-Specific Refinement** — Per-game-type cleanup profiles (platformer, RPG, card)
- **Unity Export** — Spritesheets, AnimatorController, C# helpers, import guide
- **Session Persistence** — Interrupt/resume at any phase
- **Prompt Templates** — Genre-aware, configurable prompt templates for platformer, RPG, and card/battler

## Three Game Types

1. **2D Platformer / Roguelite** — 12 animations, side-view, 128×256 canvas
2. **Top-Down RPG** — 6 animations × 4 directions, 64×64 canvas
3. **Card / Battler** — 7 animations, front-facing, 256×384 canvas
