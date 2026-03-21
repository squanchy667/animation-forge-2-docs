# Setup Guide

## Prerequisites

- Python 3.10+
- ffmpeg + ffprobe (system install)
- Grok API key (XAI_API_KEY)
- Anthropic API key (ANTHROPIC_API_KEY) — optional, for game research + vision

## Installation

```bash
cd animation-forge-2
python -m venv .venv
source .venv/bin/activate
pip install -e .
```

## Environment Variables

```bash
export XAI_API_KEY="your-xai-api-key"        # Required for image/video generation
export ANTHROPIC_API_KEY="your-anthropic-key"  # Optional for game research
```

## System Dependencies

```bash
# macOS
brew install ffmpeg

# Ubuntu/Debian
sudo apt install ffmpeg
```

## Quick Start

```bash
# Full pipeline — interactive
python main.py run --character warrior --genre platformer

# With pre-existing videos
python main.py run --character warrior --genre platformer --videos ./my_videos/

# Resume interrupted session
python main.py resume --session ./output/session_warrior/session_config.json
```
