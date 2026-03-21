# Known Issues

## Active

None yet — project in planning phase.

## From v1 (to watch for)

- Grok video generation has no native green screen — relying on prompt + rembg post-process
- Grok image URLs are temporary — must download immediately after generation
- rembg model downloads can silently fail — always need numpy fallback active
- AI video first 4 frames are junk (dark/purple) — skip in extraction
