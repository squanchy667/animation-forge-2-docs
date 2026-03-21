# T001 — Project Scaffold

## Metadata
- **Phase**: 1 — Foundation
- **Complexity**: Medium
- **Agent**: scaffold
- **Depends On**: —
- **Blocks**: T002, T003, T004, T005
- **Branch**: feat/T001-project-scaffold

## Objective
Create the AnimationForge v2 project skeleton with pyproject.toml, directory structure, and all foundational boilerplate so that subsequent tasks can immediately begin implementing modules.

## Requirements
- Create `pyproject.toml` with project metadata and all dependencies:
  - **Core**: `click>=8.1`, `rich>=13.0`, `pillow>=10.0`, `numpy>=1.24`, `scipy>=1.11`
  - **AI/ML**: `rembg[gpu]>=2.0`, `xai-sdk>=0.4`, `anthropic>=0.39`, `httpx>=0.27`
  - **Dev**: `pytest>=7.0`, `pytest-cov`, `ruff`, `mypy` (in `[project.optional-dependencies.dev]`)
  - Python requires `>=3.10`
  - Entry point: `animation-forge = "animation_forge.main:cli"`
- Create directory structure:
  ```
  animation_forge/
  ├── __init__.py          # Package version
  ├── main.py              # Click CLI entry point (stub)
  ├── config/              # Config loading utilities
  │   └── __init__.py
  ├── phases/              # Pipeline phase implementations
  │   └── __init__.py
  ├── utils/               # Shared utilities
  │   └── __init__.py
  ├── templates/           # Prompt templates, default configs
  │   └── __init__.py
  └── output/              # Default output directory (gitignored)
  ```
- Create `.gitignore` covering Python bytecode, venv, IDE files, `.env`, `output/`, `sessions/`, `__pycache__/`, `*.egg-info/`, `dist/`, `build/`, `.ruff_cache/`, `.mypy_cache/`
- Create `.python-version` set to `3.10`
- Create `animation_forge/__init__.py` with `__version__ = "2.0.0"`

## Implementation Notes
- Use `pathlib.Path` throughout — no `os.path` usage
- All modules must have type hints (enforced by mypy in strict mode later)
- `pyproject.toml` should use the `[project]` table (PEP 621), not legacy `setup.cfg`
- Build backend: `hatchling` (lightweight, modern)
- Pin minimum versions, not exact versions — allow flexibility for downstream
- The `output/` directory should have a `.gitkeep` inside so git tracks the empty dir
- Include a `py.typed` marker file in `animation_forge/` for PEP 561 compliance
- `ruff` config in `pyproject.toml`: target Python 3.10, line length 100, select `["E", "F", "I", "N", "W", "UP"]`

## Acceptance Criteria
- `pip install -e .` succeeds without errors
- `animation-forge --help` prints a help stub (even if empty)
- All `__init__.py` files exist and are importable
- `ruff check animation_forge/` passes with zero errors
- `mypy animation_forge/` runs without import errors (may have untyped warnings)
- `.gitignore` prevents `output/`, `__pycache__/`, and `*.egg-info` from being tracked
- Directory structure matches the spec above exactly

## Files
- `pyproject.toml` (create)
- `.gitignore` (create)
- `.python-version` (create)
- `animation_forge/__init__.py` (create)
- `animation_forge/main.py` (create)
- `animation_forge/py.typed` (create)
- `animation_forge/config/__init__.py` (create)
- `animation_forge/phases/__init__.py` (create)
- `animation_forge/utils/__init__.py` (create)
- `animation_forge/templates/__init__.py` (create)
- `animation_forge/output/.gitkeep` (create)
