# Technical Release Log · 2026-11-07

[简体中文](publication.md) | **English**

## Scope and Method

Published cleanly to `metalmouse2022-dev/PSOBB-chn-localization` (`main`) from a separate staging folder without copying old Git history or modifying local originals (~10,230 files / 7.75 GB audited; 6 inaccessible temp folders skipped).

Included: current launcher, PRS/QST/`unitxt` tools, batch & optional API scripts, existing regression tests, three dated troubleshooting logs, and the incremental native 4:3 patch. Excluded: game/server binaries, assets, bundled packs, saves, personal configs, logs, SDKs/textures, caches, and full extracted/translated scripts.

## Public Export Adaptations

- Tools placed under `tools/` (source SHA-256 and export manifest recorded in [export-manifest.json](export-manifest.json)).
- Added `project_paths.py` requiring explicit `PSOBB_GAME_ROOT` (defaults to repo root or frozen EXE directory—no upward directory crawling).
- Added `--game-root` to quest CLI and aligned batch/map/EP2 helpers.
- Switched PyInstaller spec to default icon (removed game-derived icon).
- Updated optional API scripts to send keys via HTTP headers and suppress response-body logging.
- Generated clean incremental native patch removing the hardcoded Debug post-build copy step.
- Removed outdated widescreen/60 FPS/100%-complete wording.

## Verification Performed

Ran `python -B tools/smoke_check.py` (3/3 passing on synthetic fixtures: PRS round-trip, QST multi-member chunking & fixed-length injection/overflow rejection, and `unitxt` multi-table round-trip) plus syntax compilation checks. Native patch application verified against pinned upstream blob SHA-1 and final SHA-256 across 9 files ([verification.json](../native/verification.json)).

Did **not** recompile DLLs or EXE, invoke translation APIs, or launch the game during publishing prep. Static scans checked for secrets, private keys, user paths, binaries, and oversized files against [GitHub large file limits](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github). See [provenance.en.md](provenance.en.md) for licensing boundaries.
