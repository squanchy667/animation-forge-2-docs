# T007 — Game Research Module

## Metadata
- **Phase**: 2 — Game Definition
- **Complexity**: High
- **Agent**: research (opus)
- **Depends On**: T001
- **Blocks**: T009
- **Branch**: feat/T007-game-research-module

## Objective
Build a module that researches an inspiration game's animation specifications by querying web sources and using Claude to analyze findings, returning structured sprite and animation data that informs the game plan.

## Requirements
- **GameResearcher class** (`animation_forge/phases/research.py`):
  - `__init__(anthropic_client: Anthropic, http_client: httpx.AsyncClient)` — injectable clients for testing
  - `async research_game(game_name: str, genre_hint: str | None = None) -> GameResearchResult` — main entry point
  - `async search_sprite_sources(game_name: str) -> list[WebSource]` — find sprite ripping sites, wikis, dev forums
  - `async analyze_sources(game_name: str, sources: list[WebSource]) -> AnalysisResult` — use Claude to extract structured data from source content
  - `build_research_result(game_name: str, analysis: AnalysisResult, genre_hint: str | None) -> GameResearchResult` — merge analysis with defaults
- **GameResearchResult dataclass**:
  ```python
  @dataclass
  class GameResearchResult:
      game_name: str
      genre: str
      sprite_size: tuple[int, int]  # width, height
      animations: list[ResearchedAnimation]  # name, frames, loop, type
      fps: int
      art_style: str
      source_urls: list[str]
      confidence: float  # 0.0-1.0, how confident the research is
      raw_notes: str  # freeform notes from Claude analysis
  ```
- **ResearchedAnimation dataclass**:
  ```python
  @dataclass
  class ResearchedAnimation:
      name: str
      frames: int
      loop: bool
      type: str  # "locomotion", "combat", "reaction", "special"
      notes: str  # e.g., "3-frame anticipation before strike"
  ```
- **Web search strategy** (in priority order):
  1. Search `"{game_name}" sprite sheet frames` on spriters-resource.com
  2. Search `"{game_name}" sprite animation` on game dev wikis
  3. Search `"{game_name}" character animation frames per second` general web
  4. Use httpx to fetch page content from top results
  5. Send page excerpts to Claude with a structured extraction prompt
- **Claude analysis prompt** should ask for:
  - Sprite sheet dimensions (individual frame size)
  - List of animations found with frame counts
  - Playback FPS if mentioned
  - Art style description (pixel art, hand-drawn, 3D rendered, etc.)
  - Any notable animation techniques (anticipation frames, smear frames, squash/stretch)
- **Fallback behavior**:
  - If web search returns no results: set `confidence = 0.0`, return genre defaults from registry
  - If Claude analysis is ambiguous: set `confidence` proportional to data quality (0.3-0.7)
  - If httpx request fails: skip that source, continue with remaining sources
  - Never let research failure block the pipeline — always return a usable `GameResearchResult`
- **Caching**:
  - Cache results in session directory as `research_{game_name_slug}.json`
  - On subsequent runs, load cache instead of re-researching
  - Cache includes timestamp — expire after 7 days

## Implementation Notes
- **Use `httpx.AsyncClient` (not `requests`)** — the pipeline will be async for video generation later, keep consistent
- The web search step should use a simple approach: construct search URLs and fetch results pages, parse with basic HTML extraction (no heavy scraping libraries like BeautifulSoup needed — just extract text content)
- **Learned from DiraFinder**: bot-protected sites need GitHub research for selectors — spriters-resource.com may have anti-bot measures, so implement retry with backoff and user-agent rotation
- Claude analysis should use `claude-3-5-haiku-20241022` to keep costs low — research analysis doesn't need opus-level reasoning
- The extraction prompt should output JSON — use Claude's structured output format with a clear schema in the prompt
- Confidence scoring heuristic:
  - Found on spriters-resource with frame counts → 0.9
  - Found on wiki with partial data → 0.6
  - Only general web results → 0.3
  - No results, using defaults → 0.0
- Rate limit web requests: max 3 concurrent, 1-second delay between requests to be respectful
- Sanitize game names for search queries: lowercase, remove special characters, handle common suffixes ("2", "II", "Remastered")
- The `genre_hint` parameter biases defaults when research confidence is low

## Acceptance Criteria
- `research_game("Hollow Knight")` returns a `GameResearchResult` with platformer-appropriate data
- `research_game("Nonexistent Game XYZ123")` returns a result with `confidence = 0.0` and genre defaults
- `search_sprite_sources()` returns a list of `WebSource` objects with URLs and content snippets
- `analyze_sources()` sends source content to Claude and returns structured `AnalysisResult`
- Research results are cached in the session directory as JSON
- Cached results are loaded on subsequent calls without hitting the network
- Cache expires after 7 days (re-researches if stale)
- HTTP failures (timeout, 403, 500) are caught and logged, not raised
- `confidence` field accurately reflects data quality (0.0 for no data, 0.9 for high-quality sources)
- Total research phase completes within 30 seconds for typical games
- API cost for a single research operation is under $0.01 (using haiku)

## Files
- `animation_forge/phases/research.py` (create)
- `animation_forge/phases/__init__.py` (modify — export research module)
- `animation_forge/utils/web.py` (create — HTTP helpers, search URL builders, HTML text extraction)
