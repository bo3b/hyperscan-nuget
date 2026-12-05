# hyperscan.redist.win

Prebuilt Windows static libraries and headers for **Intel Hyperscan 5.4.2** and **Chimera** ([intel/hyperscan](https://github.com/intel/hyperscan)), built via GitHub Actions in [bo3b/hyperscan-nuget](https://github.com/bo3b/hyperscan-nuget).

## Requirements

- **CPU:** Requires an **AVX2-capable CPU** (Intel Haswell 2013+ / AMD Excavator or Zen 2015+). Hyperscan's runtime ISA dispatch (`FAT_RUNTIME`) is Linux-only, so this Windows build targets the single AVX2 instruction set.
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

Installing this NuGet package requires zero manual project configuration — its MSBuild `.targets` file automatically:
1. Adds `build/native/include/` to your project's include directories (`#include <hs.h>` / `#include <ch.h>` or `#include <hs/hs.h>` / `#include <hs/ch.h>`).
2. Selects the matching `build/native/lib/<arch>_<crt>/` directory from your project's **C/C++ → Code Generation → Runtime Library** setting (`/MT`, `/MTd`, `/MD`, or `/MDd`).
3. Links `chimera.lib;hs.lib;pcre.lib` via `AdditionalDependencies` (MSVC's linker only pulls `.obj` members whose symbols your code actually calls, so Hyperscan-only projects do not pull in Chimera or PCRE code).

Optional MSBuild property overrides in your `.vcxproj`:
- `<_Runtime>` — set to `MT`, `MTd`, `MD`, or `MDd` to override automatic CRT detection.
- `<Hyperscan_Libraries>` — set to `hs_runtime.lib` for runtime-only scanning of precompiled databases, `hs.lib`, or `none` to manage `AdditionalDependencies` manually.

*(If you are using the standalone `hyperscan-5.4.2-win-avx2-sdk.zip` archive instead of NuGet, import the included `hyperscan.props` in your `.vcxproj` for the same automatic include/link configuration + on-demand `lib/<arch>_<crt>.zip` unpacking, or extract the matching `.zip` manually for CMake/other build systems.)*

## Technical Notes

- **CPU runtime check:** Upstream `hs_valid_platform()` only checks for SSSE3, not AVX2. If your software may run on pre-2013/2015 CPUs without AVX2, check `IsProcessorFeaturePresent(PF_AVX2_INSTRUCTIONS_AVAILABLE)` before calling into Hyperscan to avoid `STATUS_ILLEGAL_INSTRUCTION`.
- **Callbacks:** Mark match and custom allocator callbacks with `HS_CDECL` (`__cdecl`), especially when targeting `Win32` (`x86`).
- **Chimera & `pcre.lib`:** Chimera's bundled PCRE 8.45 static library is compiled with `/Gv` (`__vectorcall`); always link the `pcre.lib` included in this package rather than an external PCRE 8.x library.

