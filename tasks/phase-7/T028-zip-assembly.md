# T028 — ZIP Assembly

## Metadata
- **Phase**: 7 — Export & Package
- **Complexity**: Low
- **Agent**: pipeline
- **Depends On**: T025, T026, T027
- **Blocks**: T029
- **Branch**: feat/T028-zip-assembly

## Objective
Assemble all export artifacts into a final ZIP package with a clean directory structure, ready for delivery to the user.

## Requirements
- Assemble final ZIP: `{character}_animations.zip`
- ZIP internal structure:
  ```
  {character}_animations/
  ├── Sprites/{character}_{anim}.png       (all spritesheets from T025)
  ├── Animator/{character}_controller.json  (from T026)
  ├── Animator/{character}AnimatorParams.cs  (from T026)
  ├── metadata.json                         (from T027)
  └── IMPORT_GUIDE.md                       (from T027)
  ```
- Copy files from `export/` working directory into the ZIP with the correct internal paths
- Calculate and display ZIP file size (human-readable: KB/MB)
- Display file count and total uncompressed size
- Keep the unzipped `export/` directory intact for inspection
- Output path: `output/session_{character}/{character}_animations.zip`
- Ensure `output/session_{character}/` directory exists (create if needed)
- Use `ZIP_DEFLATED` compression for smaller file sizes
- Rich console output: table showing each file added, its compressed size, and compression ratio
- Save ZIP path and file size to session metadata

## Implementation Notes
- Use Python's `zipfile.ZipFile` with `ZIP_DEFLATED` compression
- Write files with `arcname` to control internal ZIP paths — e.g., `zipfile.write(src_path, arcname=f"{character}_animations/Sprites/{filename}")`
- Verify all expected files exist before starting ZIP creation — fail early with a clear message listing missing files
- Human-readable size: `< 1024` → `"X B"`, `< 1MB` → `"X.X KB"`, else `"X.X MB"`
- PNG spritesheets don't compress much (already compressed format) — expect ~5-15% reduction
- The `.cs` and `.json` and `.md` files will compress well — expect 50-70% reduction
- All paths via `pathlib.Path` — no `os.path`
- Log a warning if ZIP exceeds 10 MB — unusually large, may indicate an issue with frame counts or canvas size

## Acceptance Criteria
- ZIP file is created at `output/session_{character}/{character}_animations.zip`
- ZIP internal structure matches the spec (root folder named `{character}_animations/`)
- All expected files from T025, T026, T027 are present in the ZIP
- ZIP uses DEFLATED compression
- File size is displayed in human-readable format after creation
- Missing source files cause a clear error before ZIP creation begins
- The unzipped `export/` directory remains intact after ZIP creation
- ZIP path and size are saved to session metadata
- Rich table shows per-file compression details

## Files
- `animation_forge/phases/zip_assembly.py` (create)
- `tests/phases/test_zip_assembly.py` (create)
