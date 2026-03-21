# T010 — Grok API Client

## Metadata
- **Phase**: 3 — Character Designer
- **Complexity**: High
- **Agent**: api agent
- **Depends On**: T001
- **Blocks**: T012, T015
- **Branch**: feat/T010-grok-api-client

## Objective
Build a unified Grok API client wrapping `xai_sdk` that handles both image generation (grok-imagine-image-pro) and video generation (grok-imagine-video) with rate limiting, retry logic, cost tracking, and automatic download of temporary URLs.

## Requirements
- Unified `GrokClient` class wrapping `xai_sdk` for image and video generation
- **Image generation**:
  - Model: `grok-imagine-image-pro`
  - Resolution: 2k
  - Configurable aspect ratio (default 3:4)
  - `n=4` per request for selection variety
  - `response_format=url`
  - Download generated images to local files immediately (URLs are temporary)
- **Video generation**:
  - Model: `grok-imagine-video`
  - Resolution: 720p
  - Configurable duration (1–15 seconds)
  - Async polling with configurable timeout (default 10 minutes) and poll interval
- **Error handling**:
  - Rate limit detection (300 RPM for images, 60 RPM for video)
  - Retry with exponential backoff (configurable max retries)
  - Timeout handling with clear error messages
- **Download helper**: fetch and save temporary URLs to local paths immediately after generation
- **Cost tracking**: accumulate per-session cost ($0.07/image for pro, $0.05/sec for video)
- **Environment**: `XAI_API_KEY` from environment variable, validated on client init
- Type hints throughout, dataclass results (`GrokImageResult`, `GrokVideoResult`)

## Implementation Notes
- Use `httpx` for async downloads of temporary image/video URLs
- Keep rate limit state internal to the client — callers should not need to manage it
- Exponential backoff formula: `min(base_delay * 2^attempt, max_delay)` with jitter
- Video polling: submit generation request, receive job ID, poll status endpoint at interval until complete or timeout
- Cost tracking should be a simple accumulator on the client instance with a `total_cost` property and `reset_cost()` method
- All downloaded files go to caller-specified directories; client does not decide directory structure
- Validate API key format/presence on `__init__`, raise `ConfigurationError` if missing
- Return dataclasses, not raw API responses — isolate callers from API shape changes

## Acceptance Criteria
- [ ] `GrokClient` initializes with API key from env var and raises on missing key
- [ ] `generate_images()` returns `list[GrokImageResult]` with local file paths
- [ ] `generate_video()` returns `GrokVideoResult` with local file path after polling completes
- [ ] Rate limit (300 RPM image, 60 RPM video) is respected — client sleeps when limit approached
- [ ] Retry with exponential backoff on transient failures (up to configurable max)
- [ ] Timeout raises `TimeoutError` with elapsed time in message
- [ ] Cost tracking accumulates correctly across multiple calls
- [ ] All temporary URLs are downloaded before returning results
- [ ] Type hints on all public methods and dataclass fields

## Files
- `animation_forge/api/grok_client.py` — Main client class
- `animation_forge/api/__init__.py` — Package exports
- `animation_forge/api/models.py` — `GrokImageResult`, `GrokVideoResult` dataclasses
- `animation_forge/api/exceptions.py` — `ConfigurationError`, `RateLimitError`, `GenerationError`
- `tests/api/test_grok_client.py` — Unit tests with mocked API responses
