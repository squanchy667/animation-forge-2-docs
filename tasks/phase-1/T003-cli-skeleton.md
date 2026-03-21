# T003 — CLI Skeleton

## Metadata
- **Phase**: 1 — Foundation
- **Complexity**: Medium
- **Agent**: cli
- **Depends On**: T001
- **Blocks**: T009, T013, T016, T020, T029
- **Branch**: feat/T003-cli-skeleton

## Objective
Build the Click-based CLI with all top-level commands and options, providing the user-facing entry points for the full pipeline, session resume, and quick preview workflows.

## Requirements
- Implement Click CLI group in `animation_forge/main.py`:
  - **`run`** command — full pipeline execution from scratch
    - `--character` / `-c` (required): character name
    - `--genre` / `-g` (optional): game type override (platformer, top_down_rpg, card_battler)
    - `--profile` / `-p` (optional): path to custom refinement profile JSON
    - `--skip-research` (flag): skip game research, use genre defaults only
    - `--skip-questionnaire` (flag): skip interactive character questionnaire, use defaults
    - `--skip-analysis` (flag): skip frame analysis phase
    - `--skip-refinement` (flag): skip game-specific refinement phase
    - `--phases` (optional): comma-separated phase list to run (e.g., "1,2,3" or "extraction,refinement")
    - `--output-dir` / `-o` (optional, default: `./output`): output root directory
    - `--inspiration` / `-i` (optional): inspiration game name for research
    - `--dry-run` (flag): show plan without executing
  - **`resume`** command — resume from an existing session
    - `--session` / `-s` (optional): path to session directory (default: latest session)
    - `--from-phase` (optional): restart from a specific phase
    - `--output-dir` / `-o` (optional, default: `./output`): output root directory
  - **`preview`** command — quick analysis without full pipeline
    - `--video` / `-v` (required): path to a video file
    - `--frames` / `-f` (optional, default: 8): number of frames to extract for preview
  - **`version`** command — print version and exit
- Top-level group options:
  - `--verbose` / `-V` (flag): enable debug logging
  - `--quiet` / `-q` (flag): suppress non-essential output
- Each command should be a stub that prints its received options (actual logic wired in later tasks)

## Implementation Notes
- Use `@click.group()` with `invoke_without_command=True` to show help by default
- Use `click.Context` to pass shared state (verbose, quiet, output_dir) to subcommands
- Validate mutually exclusive flags: `--verbose` and `--quiet` cannot both be set
- Validate `--phases` input: parse comma-separated values, reject unknown phase names
- Use `click.Path(exists=True)` for file/directory path options that must exist
- Use `click.Choice()` for `--genre` to restrict to known game types
- Import version from `animation_forge.__init__.__version__`
- Keep `main.py` thin — commands should delegate to handler functions in separate modules
- Handler stubs go in `animation_forge/commands/` with one file per command: `run.py`, `resume.py`, `preview.py`
- Each handler receives a typed `RunOptions` / `ResumeOptions` / `PreviewOptions` dataclass (not raw kwargs)

## Acceptance Criteria
- `animation-forge --help` shows all three commands with descriptions
- `animation-forge run --help` shows all options with help text
- `animation-forge resume --help` shows session and from-phase options
- `animation-forge preview --help` shows video and frames options
- `animation-forge version` prints the version string
- `animation-forge run -c "test_char" --dry-run` runs without errors (prints options)
- `animation-forge run --verbose --quiet` produces a clear error (mutually exclusive)
- `animation-forge run -c "test" --genre invalid_type` produces a Click error with valid choices
- `animation-forge run -c "test" --phases "extraction,refinement"` parses phase list correctly
- All commands return exit code 0 on valid input

## Files
- `animation_forge/main.py` (modify — add Click group and commands)
- `animation_forge/commands/__init__.py` (create)
- `animation_forge/commands/run.py` (create)
- `animation_forge/commands/resume.py` (create)
- `animation_forge/commands/preview.py` (create)
- `animation_forge/commands/options.py` (create — option dataclasses)
