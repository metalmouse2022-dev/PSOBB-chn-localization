# Environment and Minimal Reproduction

[简体中文](quickstart.md) | **English**

## Environment and Inputs

Prepared on Windows with Python 3.12. The launcher depends on `winreg`, `ctypes`, and `tkinter` (Windows-only). Core QST/PRS/`unitxt` tools use only the Python standard library.

Point `PSOBB_GAME_ROOT` at a **copy** of your legally obtained game directory—never operate directly on your only backup or active save folder.

Known matching reference hashes (not included in repo):

| Input | SHA-256 / Constraint |
| --- | --- |
| `Client/PsoBB.exe` | `cd82b56e04468bd2270330fbce19f7cbf5586e8957f25b8342608f2507a6dfe6` (MTethVer12513 only for native patch) |
| `Client/data/PlyLevelTbl.bin.default` | `59d29b9c510a39965074c45c29b4a1a0f5f7d78d5b156e9d32798aeb9a8386d6` (29,184 B known layout) |
| `Server/ship_server.exe` | `9c49eb910a1f39ce5de847c47d23186be4fa91958ea0cc3c936adf9bf4a1f84e` |

## Quest Text Pipeline

```powershell
$env:PSOBB_GAME_ROOT = 'D:\PSOBB-work'
python tools/psobb_quest_tool.py --export --output tools/quest_translations/all_quests_text.json
python tools/psobb_batch_tool.py --split
```

Entries are keyed by relative quest path with stable `id`, `raw_offset`, `raw_len`, `max_chars` (UTF-16 code units), `en`, and `cn`. Place translated batches in `tools/quest_translations/translated_batches/`, then:

```powershell
python tools/psobb_batch_tool.py --merge
python tools/psobb_quest_tool.py --check tools/quest_translations/all_quests_text.json
python tools/psobb_quest_tool.py --import-json tools/quest_translations/all_quests_text.json
```

Importing edits QST files in place. The extractor uses heuristic ASCII UTF-16 scanning rather than full bytecode disassembly, so always review warnings manually.

## `unitxt` Text Table

```powershell
python tools/psobb_unitxt_tool.py export D:\PSOBB-work\Client\data\unitxt_j.prs unitxt-work.txt
python tools/psobb_unitxt_tool.py import unitxt-work.txt unitxt-rebuilt.prs
```

Uses `[table:entry]` and `[/entry]` delimiters. Preserve table/entry indices and line-break structure.

## Optional Dependencies & Launcher Packaging

```powershell
python -m pip install -r requirements-optional.txt
```

Optional API scripts read `GEMINI_API_KEY` from the environment or untracked `tools/.env` using the `x-goog-api-key` header (per [Gemini API reference](https://ai.google.dev/api)). Packaging the launcher requires PyInstaller:

```powershell
python -m PyInstaller --clean PSOBB一键单机启动器.spec
```

For the native 4:3 display patch, see [native/README.en.md](../native/README.en.md).

## Existing Regression Tests

Tests in `tools/test_*.py` covering growth tables, `ItemPT.gsl`, and drop tables require local game inputs (`Server/param/ItemPT.gsl`, `Client/data/PlyLevelTbl.bin.default`, `Server/drop/`) and do not run against an empty checkout.
