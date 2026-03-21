# T005 — Rich UI Utilities

## Metadata
- **Phase**: 1 — Foundation
- **Complexity**: Low
- **Agent**: scaffold
- **Depends On**: T001
- **Blocks**: T009, T013, T016, T020
- **Branch**: feat/T005-rich-ui-utilities

## Objective
Create a Rich-based UI utility layer providing consistent styled output, progress tracking, and interactive prompts used by all pipeline phases.

## Requirements
- **Console singleton** (`animation_forge/utils/ui.py`):
  - `console = Console(highlight=False)` — single shared instance
  - `get_console() -> Console` — accessor for the singleton
- **Styled print helpers**:
  - `info(message: str) -> None` — blue `[i]` prefix
  - `success(message: str) -> None` — green `[+]` prefix with checkmark
  - `warning(message: str) -> None` — yellow `[!]` prefix
  - `error(message: str) -> None` — red `[x]` prefix, prints to stderr
  - `debug(message: str) -> None` — dim gray, only prints when verbose mode is active
  - `header(title: str) -> None` — bold white with horizontal rule above and below
  - `step(number: int, total: int, message: str) -> None` — formatted `[2/8]` step indicator
- **Progress bar factory**:
  - `create_progress(description: str, total: int) -> Progress` — returns configured Rich Progress with spinner, description, bar, percentage, time elapsed
  - `phase_progress(phase_name: str, steps: list[str]) -> PhaseTracker` — context manager that tracks named steps within a phase, auto-advancing on `tracker.advance(step_name)`
- **Table builder**:
  - `build_table(title: str, columns: list[str], rows: list[list[str]], styles: dict | None = None) -> Table` — creates a styled Rich Table
  - `comparison_table(left_title: str, right_title: str, rows: list[tuple[str, str, str]]) -> Table` — two-column comparison with row labels (for game plan vs research results)
  - `animation_table(animations: list[dict]) -> Table` — purpose-built table for animation specs (name, frames, loop, type, duration)
- **Panel builder**:
  - `info_panel(title: str, content: str) -> Panel` — bordered panel with title
  - `session_panel(session: dict) -> Panel` — formatted session status display
  - `cost_panel(estimated_cost: float, breakdown: dict) -> Panel` — cost estimate with per-API breakdown
- **Confirmation prompts**:
  - `confirm(message: str, default: bool = True) -> bool` — yes/no with default
  - `choose(message: str, choices: list[str], default: str | None = None) -> str` — numbered choice menu
  - `text_input(message: str, default: str = "") -> str` — free text with optional default
- **Quiet mode support**:
  - All print helpers check a module-level `_quiet: bool` flag
  - `set_quiet(quiet: bool) -> None` — toggle quiet mode
  - In quiet mode: `info`, `debug`, `step` are suppressed; `success`, `warning`, `error` still print
  - Confirmation prompts use defaults in quiet mode without prompting

## Implementation Notes
- Use Rich markup for styling: `[bold blue]`, `[green]`, `[yellow]`, `[red]`, `[dim]`
- The console singleton pattern avoids multiple Console instances fighting over the terminal
- `PhaseTracker` should be a context manager (`__enter__`/`__exit__`) that handles cleanup on error
- All prompt functions should handle `KeyboardInterrupt` gracefully — return default or raise `SystemExit(1)`
- Keep this module dependency-free beyond `rich` — no imports from other animation_forge modules
- Table column styles: first column bold, numeric columns right-aligned
- The `animation_table` helper will be used heavily in the game definition and export phases — include columns for: `#`, `Name`, `Frames`, `Loop`, `Type`, `Duration (s)`, `Status`
- Use `rich.text.Text` for cells that need mixed styling (e.g., status badges: green "DONE", yellow "PENDING")

## Acceptance Criteria
- `info("test")` prints `[i] test` in blue to stdout
- `error("test")` prints `[x] test` in red to stderr
- `set_quiet(True)` suppresses `info()` output but not `error()` output
- `create_progress("Processing", 10)` returns a functional Rich Progress instance
- `phase_progress("extraction", ["extract", "cleanup"])` tracks two steps with auto-advancing
- `build_table("Test", ["A", "B"], [["1", "2"]])` returns a renderable Rich Table
- `comparison_table()` produces a two-column layout with row labels
- `confirm("Continue?")` returns True on Enter (default) and False on "n"
- `choose("Pick:", ["A", "B", "C"])` returns the selected string
- All prompt functions return defaults when quiet mode is enabled
- `KeyboardInterrupt` during any prompt exits cleanly (no traceback)

## Files
- `animation_forge/utils/ui.py` (create)
