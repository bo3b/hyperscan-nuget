# hyperscan.redist.win

Prebuilt Windows static libraries and headers for **Intel Hyperscan 5.4.2** and **Chimera** ([intel/hyperscan](https://github.com/intel/hyperscan)), built via GitHub Actions in [bo3b/hyperscan-nuget](https://github.com/bo3b/hyperscan-nuget).

## Requirements

- **CPU:** Requires an **AVX2-capable CPU** (Intel Haswell 2013+ / AMD Excavator or Zen 2015+). Hyperscan's runtime ISA dispatch (`FAT_RUNTIME`) is Linux-only, so Windows builds target a single instruction set.
  - **Need older non-AVX2 (SSSE3) CPU support?** Install the earlier prerelease **`5.4.0-rc1`** instead.
- **Compiler:** Built with **Visual Studio 2022 (`v143`)** without `/GL` (LTCG), compatible with VS 2022 and newer (`v143`+).

## What's Included

All libraries are built in **`Release` (`/O2`)** with **`/arch:AVX2`** under `build/native/` across **8 platform & CRT variants**:

| Platform | Static CRT | Dynamic CRT |
|---|---|---|
| `Win32` (`x86`) | `build/native/lib/x86_MT`, `build/native/lib/x86_MTd` | `build/native/lib/x86_MD`, `build/native/lib/x86_MDd` |
| `x64` | `build/native/lib/x64_MT`, `build/native/lib/x64_MTd` | `build/native/lib/x64_MD`, `build/native/lib/x64_MDd` |

Each variant includes the 4 public static libraries:
- `hs.lib`, `hs_runtime.lib` (Hyperscan)
- `chimera.lib`, `pcre.lib` (Chimera + PCRE)

Public headers are provided under `build/native/include/` (and `build/native/include/hs/`), so both `#include <hs.h>` / `#include <ch.h>` and `#include <hs/hs.h>` / `#include <hs/ch.h>` work out of the box.

## Usage in Visual Studio / MSBuild

Installing this NuGet package automatically adds `build/native/include/` to your project's include directories and selects the matching `build/native/lib/<arch>_<crt>/` directory at link time based on your project's **C/C++ → Code Generation → Runtime Library** setting (`/MT`, `/MTd`, `/MD`, or `/MDd`).

Add the libraries you use to **Linker → Input → Additional Dependencies**:
- **Hyperscan only:** `hs.lib` (or `hs_runtime.lib` for runtime-only scanning of precompiled databases)
- **Chimera (PCRE + Hyperscan):** `chimera.lib;hs.lib;pcre.lib`

If you ever need to override automatic CRT detection, set `<HyperscanRuntimeLibrary>` to `MT`, `MTd`, `MD`, or `MDd` in your `.vcxproj`.


This release was configured and built with Gemini Neon assistance.
