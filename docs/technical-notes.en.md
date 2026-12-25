# PSOBB Localization & Single-Player Tools Technical Notes

[简体中文](technical-notes.md) | **English**

Summarizes the engineering implementation and troubleshooting logs from 2026-10-28 and 2026-10-29. Historical tests reflect the original workspace; see [publication.en.md](publication.en.md) for what was re-run during release preparation.

## 4:3 Display, Mode Enumeration, and Input Tester

Key files: `launcher.py`, `launcher_display.py`, `launcher_input.py`, and native `WideScreen.c`, `display_modes.hpp`, `presentation_window.h`, `presentation.hpp`, `d3d8to9_base.cpp`, `d3d8to9_device.cpp`.

The client stays in windowed mode while `borderless` and `fullscreen` render into a borderless centered 4:3 rectangle over the primary monitor with black letterbox sub-windows, avoiding native exclusive-fullscreen focus-loss exits.

**Key pitfall**: Replacing the client resolution table alone is insufficient—the client also enumerates modes through Direct3D8 and exits with `Can't find DisplayMode` if the chosen size is missing. The patch validates formats via `CheckDeviceType(..., windowed=TRUE)` and appends missing `X8R8G8B8`/`A8R8G8B8` entries without duplicates. Destination-rect presentation uses `D3DSWAPEFFECT_COPY`, single backbuffer, and disabled MSAA; default-pool resources are released before `Reset` and recreated afterward.

Input testing reads XInput and WinMM states (WinMM is not full DirectInput and may list a device twice). See [history/display-input-update.md](history/display-input-update.md) (Chinese) for dated notes.

## Level-Up Growth Table: Placeholder Record & REL Pointers

Key files: `ConfigManager.scale_ply_level_tbl`, `ConfigManager.apply_stats_multipliers`, `test_level_table_scaling.py`.

Each of the 12 classes has 200 entries where row 0 is a Level-1 placeholder. Older code started at row 1 (`0xE4`) yet still processed 200 rows, overflowing into the class pointer array at `0x7158` and causing the client to heal HP on level-up without refreshing the displayed level until relogging.

The fix preserves the 200-row stride and scales only the 199 real level-up records from the verified `.default` baseline (`29,184 B`), validating class pointer arrays and the REL root pointer first. A `1x` multiplier returns original bytes verbatim. See [history/2026-10-29-levelup-growth-table-fix.md](history/2026-10-29-levelup-growth-table-fix.md) (Chinese).

## Red-Box Drop Rates & Section IDs

Key files: `launcher_data.py` (`rare_probability`, `adjust_rare_table`, `apply_drop_profile`), `launcher.py`.

Encoded per Tethealla's `ExpandDropRate` (`0` = disabled):

```text
P(code) = ((2 << max(0, (code >> 3) - 4)) * ((code & 7) + 7)) / 2^32
```

The backend supports tiers `0..30` (`0` restores baseline; never lowers entries already above target; box regions scale pooled area probability). The current launcher saves tier `20` and supports picking one of 10 Section IDs or randomizing on launch across 240 tables (EP1/2/4 × monster/box × 4 difficulties × 10 IDs) while keeping a `drop/redbox-original` baseline and hash guard against external edits.

## `0xc0000142` and Optional Audio Isolation

Key file: `audio_compat_toggle.ps1`.

`0xc0000142` (`STATUS_DLL_INIT_FAILED`) does not identify the failing DLL. The helper safely isolates a known local DSOAL `dsound.dll` (SHA-256 `c304c7c822e885d35d016ef2667ed98bd3c3f688d16c35ce5e412d61749542cf`) into `audio-compat/disabled/` for single-variable testing without touching system folders. See [history/2026-10-29-startup-0142-audio-isolation.md](history/2026-10-29-startup-0142-audio-isolation.md) (Chinese).

## QST, PRS, and Fixed-Length In-Place Injection

Key files: `psobb_quest_tool.py` (`QSTArchive`, `QuestBytecodeTool`, `prs_compress`, `prs_decompress`), `psobb_batch_tool.py`.

QST uses 1,056-byte chunks carrying up to 1,024 bytes of payload; repacking updates member lengths and per-chunk sizes. Quest headers hold UTF-16LE fixed regions: title `0x18–0x58` (31 units), brief `0x58–0x158` (127 units), description `0x158–0x39C` (289 units) plus 2-byte NUL terminator. Dialogue injection validates actual UTF-16LE byte budgets (not just Python `len()`), writes double-zero terminators, and zero-pads remaining bytes to preserve bytecode length.

The extractor uses heuristic ASCII UTF-16 regex scanning rather than full bytecode disassembly—always inspect control-code and line-width warnings manually.

## `unitxt`: Rebuilding Pointer Tables & Keeping IDs

Key file: `psobb_unitxt_tool.py`.

Uncompressed `unitxt` consists of little-endian `u32` table counts, entry counts, string pointer tables, and a UTF-16LE pool. Exports use UTF-8 BOM TXT with `[table:entry]` / `[/entry]` tags. Never renumber entries; verify table counts, ID uniqueness, and round-trip text readback before replacing working copies.
