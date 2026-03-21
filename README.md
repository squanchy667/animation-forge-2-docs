# AnimationForge v2

End-to-end AI-powered game animation studio that converts a game concept into Unity-ready 2D sprite animation packages.

## Vision

AnimationForge v2 takes you from "I'm making a platformer inspired by Hollow Knight" to a complete set of Unity-ready spritesheets — automatically. It orchestrates Grok's image and video generation APIs with an intelligent processing pipeline built on battle-tested techniques from v1.

## How It Works

1. **Describe your game** — Pick a genre, name an inspiration game, the system researches animation specs
2. **Design your character** — Interactive concept builder generates Grok image prompts, produces reference art
3. **Generate animations** — For each required animation, generates optimized video prompts and calls Grok
4. **Process & refine** — Extracts frames, removes backgrounds, selects keyposes, applies game-specific refinement
5. **Export for Unity** — Produces spritesheets, AnimatorController, C# helpers, and a ZIP package

## Supported Game Types

| Type | Canvas | FPS | Animations | Perspective |
|------|--------|-----|------------|-------------|
| 2D Platformer / Roguelite | 128×256 | 12 | 12 (idle, walk, run, jump, fall, land, dash, attack×2, block, hurt, death) | Side view |
| Top-Down RPG | 64×64 | 10 | 6×4 dirs (idle, walk, attack, cast, hurt, death) | Top down |
| Card / Battler | 256×384 | 12 | 7 (idle, attack×2, special, block, hurt, death) | Front facing |

## Tech Stack

- **Language**: Python 3.10+
- **CLI**: Click + Rich
- **AI Generation**: Grok API (xai_sdk) — images + video
- **AI Analysis**: Anthropic Claude API — game research + vision
- **Image Processing**: Pillow, numpy, scipy, rembg
- **Video Processing**: ffmpeg / ffprobe
- **Export Target**: Unity (AnimatorController JSON + C# helpers)

## Repository Structure

```
AnimationForge2/
├── animation-forge-2/          ← Code repository
│   ├── main.py                 ← CLI entry point
│   ├── config/                 ← Game types, refinement profiles, animation requirements
│   ├── phases/                 ← Pipeline phases (0-7)
│   ├── utils/                  ← Shared utilities
│   ├── templates/              ← Unity export templates
│   └── .claude/                ← Agent configs, commands, skills
└── animation-forge-2-docs/     ← This documentation repository
```
