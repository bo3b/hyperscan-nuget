# hyperscan-nuget

Prebuilt Windows static libraries and headers for [intel/hyperscan](https://github.com/intel/hyperscan) (**`v5.4.2`**) and **Chimera**, available both as the [`hyperscan.redist.win`](https://www.nuget.org/packages/hyperscan.redist.win) NuGet package and as a standalone `.zip` SDK on [GitHub Releases](https://github.com/bo3b/hyperscan-nuget/releases).

Specifically does not update to v5.4.2.1, which has hard link requirements that break static-link usage.

## Requirements

- **CPU:** Requires an **AVX2-capable CPU** (Intel Haswell 2013+ / AMD Excavator or Zen 2015+). Hyperscan's runtime ISA dispatch (`FAT_RUNTIME`) is Linux-only, so this Windows build targets the single AVX2 instruction set.
  - **Need older non-AVX2 (SSSE3) CPU support?** Install the earlier prerelease **`5.4.0-rc1`** from NuGet.
- **Compiler:** Built with **Visual Studio 2022 (`v143`)** without `/GL` (LTCG), compatible with VS 2022 and newer (`v143`+).

## How to Use

### Option 1: Visual Studio / NuGet

1. Install **`hyperscan.redist.win`** via *Project → Manage NuGet Packages* (or `Install-Package hyperscan.redist.win`).
2. Include `<hs.h>` (or `<ch.h>` for Chimera, or `<hs/hs.h>` / `<hs/ch.h>`) and build. The package's MSBuild `.targets` file automatically adds `include/` to your include path, selects the matching `lib/<arch>_<crt>/` directory from your project's **Runtime Library** setting (`/MT`, `/MTd`, `/MD`, or `/MDd`), and links `chimera.lib;hs.lib;pcre.lib` (MSVC's linker only pulls objects whose symbols your code actually references).

Optional `.vcxproj` property overrides:
- `<_Runtime>` — `MT`, `MTd`, `MD`, or `MDd` to override automatic CRT detection.
- `<Hyperscan_Libraries>` — `hs_runtime.lib` (for runtime-only scanning of precompiled DBs), `hs.lib`, or `none` to configure `AdditionalDependencies` yourself.

### Option 2: Direct Download (MSBuild `.props`, CMake, Manual Projects)

1. Download **`hyperscan-5.4.2-win-avx2-sdk.zip`** from the [Releases](https://github.com/bo3b/hyperscan-nuget/releases) page and unzip it (for example into `ThirdParty/hyperscan/`). Each variant inside `lib/` is kept as a small (`<10 MB`) standard Deflate `.zip` so it can be checked into source control without triggering GitHub's 50 MB file-size warning.
2. **For Visual Studio / MSBuild without NuGet:** Import the bundled **`hyperscan.props`** in your `.vcxproj` (or `Directory.Build.props`):
   ```xml
   <Import Project="$(SolutionDir)ThirdParty\hyperscan\hyperscan.props" />
   ```
   `hyperscan.props` automatically adds `include/`, detects `Win32`/`x64` and `MT`/`MTd`/`MD`/`MDd`, unpacks `lib/<arch>_<crt>.zip` on demand via MSBuild's `<Unzip>` task, and links the Hyperscan/Chimera libraries automatically (overrideable via `<Hyperscan_Libraries>`).
3. **For CMake, Meson, or manual setups:** Inside `lib/`, extract only the `.zip` archive(s) matching your target architecture and MSVC Runtime Library into `lib/<arch>_<crt>/`:
   - `x64_MT.zip` / `x64_MTd.zip` — 64-bit static CRT (`/MT`, `/MTd`)
   - `x64_MD.zip` / `x64_MDd.zip` — 64-bit dynamic CRT (`/MD`, `/MDd`)
   - `x86_MT.zip` / `x86_MTd.zip` — 32-bit static CRT (`/MT`, `/MTd`)
   - `x86_MD.zip` / `x86_MDd.zip` — 32-bit dynamic CRT (`/MD`, `/MDd`)
4. Add `include/` to your compiler include directories (both `#include <hs.h>` / `#include <ch.h>` and `#include <hs/hs.h>` / `#include <hs/ch.h>` work) and link the `.lib` files from the extracted folder.

Minimal CMake example (after extracting `lib/x64_MD.zip` to `lib/x64_MD/` and `lib/x64_MDd.zip` to `lib/x64_MDd/`):

```cmake
set(HYPERSCAN_DIR "${CMAKE_SOURCE_DIR}/ThirdParty/hyperscan")
target_include_directories(my_app PRIVATE "${HYPERSCAN_DIR}/include")
target_link_libraries(my_app PRIVATE
  debug     "${HYPERSCAN_DIR}/lib/x64_MDd/hs.lib"
  optimized "${HYPERSCAN_DIR}/lib/x64_MD/hs.lib")
# For Chimera, link all three instead:
# target_link_libraries(my_app PRIVATE
#   debug     "${HYPERSCAN_DIR}/lib/x64_MDd/chimera.lib"
#   debug     "${HYPERSCAN_DIR}/lib/x64_MDd/hs.lib"
#   debug     "${HYPERSCAN_DIR}/lib/x64_MDd/pcre.lib"
#   optimized "${HYPERSCAN_DIR}/lib/x64_MD/chimera.lib"
#   optimized "${HYPERSCAN_DIR}/lib/x64_MD/hs.lib"
#   optimized "${HYPERSCAN_DIR}/lib/x64_MD/pcre.lib")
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

Triggering the **hyperscan-build** workflow manually from the Actions tab builds all 8 variants, stages `hyperscan.redist.win.5.4.2.nupkg` privately into **NuGet Staging Groups** (`dotnet package stage push`), and creates/updates `v5.4.2` as a GitHub **Pre-release**. 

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

---

## Technical Notes & Edge Cases

- **Do not rely on `hs_valid_platform()` to check for AVX2:** Upstream `hs_valid_platform()` was designed for Linux's multi-ISA `FAT_RUNTIME` and **only checks for SSSE3**. On an AVX2 build, calling `hs_valid_platform()` on a pre-Haswell CPU (with SSSE3 but no AVX2) returns `HS_SUCCESS` and then crashes on the first AVX2 instruction (`STATUS_ILLEGAL_INSTRUCTION`). If your app may run on older client hardware, check `IsProcessorFeaturePresent(PF_AVX2_INSTRUCTIONS_AVAILABLE)` before calling into Hyperscan.
- **Annotate callbacks with `HS_CDECL`:** Hyperscan and Chimera public functions and callback typedefs (`match_event_handler`, `ch_event_handler`, custom allocators) explicitly use `__cdecl` (`HS_CDECL`), while the libraries themselves are compiled with `/Gv` (`__vectorcall`). Always mark your match and allocator callbacks with `HS_CDECL` so `Win32` (`x86`) or `/Gz`/`/Gv` projects don't fail with calling-convention mismatches.
- **Chimera requires the bundled `pcre.lib`:** Because Hyperscan's CMake build compiles PCRE 8.45 with `/Gv` (`__vectorcall`), `chimera.lib` expects `__vectorcall` PCRE symbols and exports unprefixed PCRE 8.x globals (`_pcre_malloc`, `_pcre_free`). Always link the `pcre.lib` from the matching variant directory rather than substituting a standard `__cdecl` PCRE1 library (e.g., from vcpkg), and avoid linking a second copy of PCRE 8.x into the same binary (`pcre2` uses `pcre2_` prefixes and coexists without issue).
- **Windows on ARM (`ARM64`):** Intel Hyperscan 5.4.2 targets x86/x64 SIMD intrinsics only; building for `Platform=ARM64` raises an explicit MSBuild error rather than failing later with missing library symbols.

This release was configured and built with Gemini Neon assistance.
