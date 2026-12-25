# Provenance, Licenses, and Publishing Boundaries

[简体中文](provenance.md) | **English**

Public visibility does not grant a unified open-source license; original project files have no umbrella license declared, and third-party components retain their own terms.

## Project Tools & Docs

Python launcher, data utilities, translation scripts, regression tests, and technical notes were selectively exported from the local workspace without carrying over old Git history. All tools assume user-supplied matching game files.

## Native Display Patch

Based on [anzz1/psobb_patches](https://github.com/anzz1/psobb_patches) commit `3d487ba5323b66d8795874f4edb0c82991cfbab6` (`psobb_widescreen`). `d3d8to9` files retain Patrick Mours' copyright and [crosire/d3d8to9](https://github.com/crosire/d3d8to9#license) license ([`native/LICENSE.md`](../native/LICENSE.md)). `WideScreen.c` retains credit to tofuman. DirectX SDK libs, NVAPI, SMAA shaders, and lookup textures are excluded and must be obtained separately from upstream/official SDKs.

## Server Layout & Drop Rate References

References [DaanVandenBosch/tethealla](https://github.com/DaanVandenBosch/tethealla) and [fuzziqersoftware/newserv](https://github.com/fuzziqersoftware/newserv) for drop-rate encoding and container layouts. No third-party server snapshots or binaries are redistributed.

## Audio Compatibility Layer

DSOAL originates from [kcat/dsoal](https://github.com/kcat/dsoal) (r697 Win32 locally). Only the isolation/restore script and reference hash are published—no audio DLLs. Error reference: [Microsoft NTSTATUS codes](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-erref/596a1078-e883-4972-9bbc-49e60bebca55).

## Optional Translation API Scripts

`psobb_api_translator.py` uses `requests` to call the Gemini API when invoked manually. No API calls were executed during release preparation; keys must be supplied via env vars or untracked `tools/.env`.

## Excluded Material

- Game clients, servers, original/localized assets, installers, DLLs, and runtimes.
- Official game icons/artwork (original `psobb.ico` came from the EXE and is excluded).
- Real `.qst`, `.prs`, growth tables, drop tables, `unitxt` files, full extracted scripts, and unreviewed translation memories.
- Accounts, characters, keys, personal configs, logs, saves, backups, build caches, and compiled executables.
