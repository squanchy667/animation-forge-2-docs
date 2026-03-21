# T015 — Video Generation Orchestrator

## Metadata
- **Phase**: 4 — Animation Video Generation
- **Complexity**: High
- **Agent**: api agent
- **Depends On**: T010, T014
- **Blocks**: T016
- **Branch**: feat/T015-video-generation-orchestrator

## Objective
Build the video generation orchestrator that takes a list of `AnimationPrompt` objects, generates all animation videos via the Grok API using image-to-video mode with the character reference image, manages concurrent async polling, handles failures with retries, and tracks costs throughout.

## Requirements
- **Input**: list of `AnimationPrompt` objects from the prompt engine + primary reference image path
- **Image-to-video mode**: upload character reference image along with each animation prompt to maintain visual consistency
- **Async polling manager**: track multiple pending video generation jobs simultaneously
- **Batch strategy**:
  - Submit up to 10 videos concurrently (staying within the 60 RPM video rate limit)
  - Poll all active jobs at configured interval
  - Download completed videos as they finish, submit next batch
- **Progress tracking**: Rich progress bar with per-video status columns:
  - Video name | Status (pending / generating / downloading / done / failed) | Duration | Cost
- **Retry logic**:
  - On generation failure, retry up to 2 times with exponential backoff
  - After 3 total failures (1 original + 2 retries), mark as failed and skip
  - Log failure reason for each attempt
- **Cost tracking**: accumulate video costs at `duration * $0.05/sec` per video
- **Download**: save completed videos to `session/videos/{anim_id}.mp4`
- **Manifest**: save `video_manifest.json` mapping each `anim_id` to:
  - `video_path`: local file path
  - `prompt_used`: the prompt text sent to Grok
  - `duration`: video duration in seconds
  - `cost`: cost for this video
  - `status`: done / failed
  - `attempts`: number of generation attempts
  - `failure_reason`: null or error message
- **Completion summary**: display total videos generated, failed count, total cost

## Implementation Notes
- Use `asyncio` for concurrent polling — submit a batch of jobs, then `asyncio.gather` their polling coroutines
- The Grok client (T010) handles individual API calls; this orchestrator manages the batch workflow on top
- Batch size of 10 with 60 RPM limit means each batch takes ~10 seconds minimum before the next can start — add a safety margin
- For top-down RPG characters, the prompt count can be 4x the animation count (one per direction) — the orchestrator must handle 30+ videos gracefully
- Download videos immediately when polling shows completion — Grok video URLs are temporary
- `video_manifest.json` should be written incrementally (after each video completes) so progress is not lost on crash
- Consider a `--dry-run` mode that shows what would be generated without making API calls (useful for cost estimation)
- The Rich progress display should show: overall progress bar + a live table of individual video statuses
- On keyboard interrupt (Ctrl+C), save manifest with current progress and exit gracefully

## Acceptance Criteria
- [ ] Generates videos using image-to-video mode with reference image
- [ ] Respects 60 RPM rate limit — no more than 60 submissions per minute
- [ ] Batches up to 10 concurrent video generations
- [ ] Rich progress bar shows per-video status in real time
- [ ] Failed videos are retried up to 2 times with exponential backoff
- [ ] After 3 failures, video is marked failed and skipped
- [ ] Videos downloaded to `session/videos/{anim_id}.mp4`
- [ ] `video_manifest.json` written incrementally with all specified fields
- [ ] Cost tracking accumulates correctly (duration * $0.05/sec)
- [ ] Total summary shows success/fail counts and total cost
- [ ] Graceful handling of keyboard interrupt (saves progress)

## Files
- `animation_forge/generation/orchestrator.py` — Main `VideoGenerationOrchestrator` class
- `animation_forge/generation/__init__.py` — Package exports
- `animation_forge/generation/polling.py` — Async polling manager for tracking job states
- `animation_forge/generation/manifest.py` — `VideoManifest` read/write with incremental updates
- `tests/generation/test_orchestrator.py` — Unit tests with mocked Grok client
- `tests/generation/test_polling.py` — Unit tests for polling state machine
