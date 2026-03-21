# Coding Standards

## Python

- Python 3.10+ with type hints on all functions
- Use `dataclasses` for structured data, not dicts
- Use `pathlib.Path` for all file paths — never string concatenation
- Use `from __future__ import annotations` for forward references

## File Naming

- Modules: `snake_case.py`
- Phase files: `pN_name.py` (e.g., `p0_game_def.py`)
- Config files: `snake_case.json`
- Frame files: `frame_0001.png` (1-indexed, 4-digit)

## Error Handling

- Never crash silently — use `rich.console.Console().print_exception()`
- Per-phase try/except with meaningful fallback behavior
- Optional deps (`rembg`, `anthropic`, `xai_sdk`) always in try/except import
- Log errors to `error_log.json` in session directory

## Imports

```python
# Standard library
from pathlib import Path
from dataclasses import dataclass

# Third party
import click
from rich.console import Console
from rich.progress import Progress

# Local
from utils.session import load_session, save_session
from utils.ui import console, info, success, error
```

## Output

- All output paths must be absolute
- Use `Path.mkdir(parents=True, exist_ok=True)` for directory creation
- Atomic JSON writes via session manager (write to temp, rename)
- Rich progress bars on every long-running operation
