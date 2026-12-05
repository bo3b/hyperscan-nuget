# hyperscan-nuget

Prebuilt Windows static libraries and headers for [intel/hyperscan](https://github.com/intel/hyperscan) (**`v5.4.2`**) and **Chimera**, available both as the [`hyperscan.redist.win`](https://www.nuget.org/packages/hyperscan.redist.win) NuGet package and as a standalone `.zip` SDK on [GitHub Releases](https://github.com/bo3b/hyperscan-nuget/releases).

Specifically does not update to v5.4.2.1, which has hard link requirements that break static-link usage.

## Requirements

- **CPU:** Requires an **AVX2-capable CPU** (Intel Haswell 2013+ / AMD Excavator or Zen 2015+). Hyperscan's runtime ISA dispatch (`FAT_RUNTIME`) is Linux-only, so Windows builds target a single instruction set.
  - **Need older non-AVX2 (SSSE3) CPU support?** Install the earlier prerelease **`5.4.0-rc1`** from NuGet.
- **Compiler:** Built with **Visual Studio 2022 (`v143`)** without `/GL` (LTCG), compatible with VS 2022 and newer (`v143`+).

## How to Use

### Option 1: Visual Studio / NuGet

1. Install **`hyperscan.redist.win`** via *Project → Manage NuGet Packages* (or `Install-Package hyperscan.redist.win`).
2. The package's MSBuild `.targets` file automatically adds `include/` to your include path and selects the matching `lib/<arch>_<crt>/` directory at link time based on your project's **C/C++ → Code Generation → Runtime Library** setting (`/MT`, `/MTd`, `/MD`, or `/MDd`).
3. Add the static libraries you use to **Linker → Input → Additional Dependencies**:
   - **Hyperscan (compile + scan):** `hs.lib`
   - **Hyperscan (runtime-only scanning of precompiled DBs):** `hs_runtime.lib`
   - **Chimera (PCRE + Hyperscan):** `chimera.lib;hs.lib;pcre.lib`

If you ever need to override automatic CRT detection, set `<HyperscanRuntimeLibrary>` to `MT`, `MTd`, `MD`, or `MDd` in your `.vcxproj`.

### Option 2: Direct Download Without NuGet (CMake, Meson, Manual Projects)

1. Download **`hyperscan-5.4.2-win-avx2-sdk.zip`** from the [Releases](https://github.com/bo3b/hyperscan-nuget/releases) page and unzip it (for example into `ThirdParty/hyperscan/`).
2. Inside `lib/`, extract only the `.7z` archive(s) matching your target architecture and MSVC Runtime Library using [7-Zip](https://www.7-zip.org/):
   - `x64_MT.7z` / `x64_MTd.7z` — 64-bit static CRT (`/MT`, `/MTd`)
   - `x64_MD.7z` / `x64_MDd.7z` — 64-bit dynamic CRT (`/MD`, `/MDd`)
   - `x86_MT.7z` / `x86_MTd.7z` — 32-bit static CRT (`/MT`, `/MTd`)
   - `x86_MD.7z` / `x86_MDd.7z` — 32-bit dynamic CRT (`/MD`, `/MDd`)
3. Add `include/` to your compiler include directories. Both `#include <hs.h>` / `#include <ch.h>` and `#include <hs/hs.h>` / `#include <hs/ch.h>` work out of the box.
4. Link against the `.lib` files from the extracted folder (`hs.lib`, `hs_runtime.lib`, or `chimera.lib` + `hs.lib` + `pcre.lib`), making sure your project's CRT (`/MT`, `/MTd`, `/MD`, or `/MDd`) matches the folder you extracted.

Minimal CMake example (after extracting `lib/x64_MD.7z` to `ThirdParty/hyperscan/lib/x64_MD/`):

```cmake
set(HYPERSCAN_DIR "${CMAKE_SOURCE_DIR}/ThirdParty/hyperscan")
target_include_directories(my_app PRIVATE "${HYPERSCAN_DIR}/include")
target_link_libraries(my_app PRIVATE "${HYPERSCAN_DIR}/lib/x64_MD/hs.lib")
# For Chimera, link all three instead:
# target_link_libraries(my_app PRIVATE
#   "${HYPERSCAN_DIR}/lib/x64_MD/chimera.lib"
#   "${HYPERSCAN_DIR}/lib/x64_MD/hs.lib"
#   "${HYPERSCAN_DIR}/lib/x64_MD/pcre.lib")
```

### What's Included

All libraries are compiled in **`Release` (`/O2`)** with **`/arch:AVX2`**:

| Library | Purpose |
|---|---|
| `hs.lib` | Full Hyperscan (pattern compiler + AVX2 scan runtime) |
| `hs_runtime.lib` | Lightweight runtime-only scanner for precompiled databases (do not link alongside `hs.lib`) |
| `chimera.lib` | Chimera hybrid engine (PCRE + Hyperscan; requires `hs.lib` and `pcre.lib`) |
| `pcre.lib` | Static PCRE 8.45 built for Chimera |

Headers included: `hs.h`, `hs_common.h`, `hs_compile.h`, `hs_runtime.h`, `ch.h`, `ch_common.h`, `ch_compile.h`, `ch_runtime.h` (provided in both `include/` and `include/hs/`).

---

## Build Configuration

This project just packages Intel Hyperscan for convenience. There are no official Windows binaries or other easy ways to use this library on Windows, and the build process for Hyperscan is completely bizarre, so this encapsulates all of that into a GitHub Action which generates a NuGet package and a matching standalone SDK archive on GitHub Releases.

- **GitHub Actions runner:** `windows-2022` (parallel `Win32` and `x64` build matrix + `package` job)
- **Toolchain:** Visual Studio 2022 (`-G "Visual Studio 17 2022" -T v143`) + Cygwin (`make`, `gcc-core`, `gcc-g++`) to build Ragel 6.10
- **Optimization & ISA:** `Release` (`/O2`) with `/arch:AVX2` (enables AVX2, SSE4.2, POPCNT, BMI/BMI2, and `teddy_avx2`)
- **CRT variants (8 total):** `x86` and `x64` × `/MT`, `/MTd`, `/MD`, `/MDd`

The `upload_results` directory is packed via `upload_results/hyperscan.redist.win.nuspec` using the standard native C++ NuGet layout (`build/native/`).

To run a dry-run build without pushing to nuget.org, trigger the **hyperscan-build** workflow manually from the Actions tab with `publish_release` left unchecked (the default) — this uploads the build artifacts and creates/updates a GitHub **Pre-release** (`v5.4.2`) so you can inspect the final download page and SDK zip. Check `publish_release` when ready to push the `.nupkg` to nuget.org and promote `v5.4.2` to a full GitHub Release.

---

## Manual Build Notes (Reference)

Developer reference from Intel: https://www.intel.com/content/www/us/en/developer/articles/guide/get-started-with-hyperscan-on-windows.html

Hyperscan on Windows requires:
- **Cygwin** (`make`, `gcc-core`, `gcc-g++`) to compile **Ragel 6.10**
- **Visual Studio 2022** CMake & MSBuild (`v143` toolset)
- **Boost 1.79.0**, **PCRE 8.45** (placed in `hyperscan/pcre-8.41` to satisfy Hyperscan's CMake check), and **SQLite amalgamation** (placed in `hyperscan/sqlite3`) — all archived in this repository so builds are self-contained.

### Key commands (inside Cygwin bash)

```bash
export VS2022_CMAKE="/cygdrive/c/Program Files/Microsoft Visual Studio/2022/Enterprise/Common7/IDE/CommonExtensions/Microsoft/CMake/CMake/bin"
export VS2022_MSBUILD="/cygdrive/c/Program Files/Microsoft Visual Studio/2022/Enterprise/MSBuild/Current/Bin"
export PATH="$PATH:$VS2022_MSBUILD:$VS2022_CMAKE"

# Build Ragel
cd ragel-6.10 && ./configure && make -j"$(nproc)" && make install

# Configure Hyperscan (repeat with -A Win32 -B build_x86 for x86)
cd ../hyperscan
cmake.exe -G "Visual Studio 17 2022" -A x64 -T v143 \
  -DCMAKE_POLICY_VERSION_MINIMUM=3.5 \
  -DBOOST_ROOT=boost_1_79_0 \
  -DCMAKE_C_FLAGS_INIT="/arch:AVX2" \
  -DCMAKE_CXX_FLAGS_INIT="/arch:AVX2" \
  -B build_x64

# Build each CRT variant (MT, MTd, MD, MDd)
cd build_x64
for crt in MT MTd MD MDd; do
  export _CL_="/${crt}"
  MSBuild.exe ALL_BUILD.vcxproj -t:Rebuild -p:Configuration=Release -p:Platform=x64 -p:PlatformToolset=v143 -m
done
```

This release was configured and built with Gemini Neon assistance.
