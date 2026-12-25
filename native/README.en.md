# PSOBB 4:3 Compatible Display Incremental Patch

[简体中文](README.md) | **English**

Publishes local source changes relative to upstream—no game EXE, DLL, SDK, DDS textures, embedded lookup arrays, or compiled binaries are included.

## Origin and Supported Build

- Upstream: [anzz1/psobb_patches](https://github.com/anzz1/psobb_patches), pinned commit [`3d487ba5323b66d8795874f4edb0c82991cfbab6`](https://github.com/anzz1/psobb_patches/tree/3d487ba5323b66d8795874f4edb0c82991cfbab6), subdirectory `psobb_widescreen`.
- Target client: MTethVer12513 / 1.25.13 (`PsoBB.exe` SHA-256 `cd82b56e04468bd2270330fbce19f7cbf5586e8957f25b8342608f2507a6dfe6`). Native address and signature checks are preserved; compatibility with other builds is not guaranteed.
- Upstream `d3d8to9` [LICENSE.md](LICENSE.md) is preserved; other upstream dependencies (DirectX SDK, NVAPI, SMAA) retain their own terms.

## Summary of Changes

`psobb-4x3-compat.patch` modifies/adds 9 files:
1. Reads display mode and internal resolution from `launcher_display.ini` next to `PsoBB.exe`, enforcing exact 4:3 between `640×480` and `7680×5760` (invalid values fall back to `1280×960`).
2. Populates missing Direct3D mode-cache entries for validated windowed formats so resizing avoids `Can't find DisplayMode`.
3. Routes `borderless` and `fullscreen` through windowed compatible presentation (borderless window centered with black letterbox bars; no exclusive display mode switch).
4. Uses `D3DSWAPEFFECT_COPY`, single backbuffer, and disabled MSAA for destination-rect presentation; releases and recreates default-pool resources across `Reset`.
5. Removes the upstream Debug `CustomBuildStep` that copied DLLs to a hardcoded machine path.

Added helpers: `display_modes.hpp`, `presentation.hpp`, `presentation_window.h`.

## Applying the Patch

```powershell
$patch = (Resolve-Path -LiteralPath '.\psobb-4x3-compat.patch').Path
git -c core.autocrlf=false clone --no-checkout https://github.com/anzz1/psobb_patches.git psobb_patches
git -C .\psobb_patches config core.autocrlf false
git -C .\psobb_patches checkout --detach 3d487ba5323b66d8795874f4edb0c82991cfbab6
git -C .\psobb_patches apply --directory=psobb_widescreen --check $patch
git -C .\psobb_patches apply --directory=psobb_widescreen $patch
```

Expected per-file SHA-256 hashes are recorded in [verification.json](verification.json).

## Release Build

Requires Visual Studio Build Tools 2022 (MSVC v143), Windows 10/11 SDK, and the dependencies included in the pinned upstream checkout:

```powershell
$msbuild = 'C:\Program Files (x86)\Microsoft Visual Studio\2022\BuildTools\MSBuild\Current\Bin\MSBuild.exe'
& $msbuild .\psobb_patches\psobb_widescreen\d3d8to9.vcxproj /p:Configuration=Release /p:Platform=Win32 /p:PlatformToolset=v143 /p:WindowsTargetPlatformVersion=10.0 /verbosity:minimal /nologo
```

Output: `psobb_patches/psobb_widescreen/bin/Release/d3d8.dll` (x86). Matching `launcher_display.ini` example (client itself must stay in windowed mode):

```ini
[Display]
Mode=borderless
Width=1440
Height=1080
```

## Verification and Limits

Verified byte-for-byte against the pinned upstream commit via `git apply --check`, patch apply, and SHA-256 comparison across all 9 files ([verification.json](verification.json)). Release prep did not recompile the DLL or launch the game. Does not implement widescreen FOV scaling.
