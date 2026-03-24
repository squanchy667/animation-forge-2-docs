# Setup Guide

## Prerequisites

- Python 3.10+
- ffmpeg + ffprobe (system install)
- Anthropic API key (ANTHROPIC_API_KEY) — optional, for game research + vision
- Grok account (web UI) — for manually generating character images and animation videos

## Installation

```bash
cd animation-forge-2
python -m venv .venv
source .venv/bin/activate
pip install -e .
```

## Environment Variables

```bash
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
