# hyperscan-nuget

Builds [intel/hyperscan](https://github.com/intel/hyperscan) (submodule at **`v5.4.2`**) for Windows via GitHub Actions and packages it as the [`hyperscan.redist.win`](https://www.nuget.org/packages/hyperscan.redist.win) NuGet package (plus ready-to-drop `.7z` SDK archives).

Specifically does not update to v5.4.2.1 to which has hard link requirements that break static-link usage.

## Build Configuration

This project just packages the Intel/Hyperscan into a nuget package for convenience. There are no windows binaries or other easy ways to use this package on windows, and the build process for hyperscan is completely bizarre, so this encapsulates all that into a Github Action which generates a simple Nuget download and a matching 7z archive.

- **GitHub Actions runner:** `windows-2022` (parallel `Win32` and `x64` build matrix + `package` job)
- **Toolchain:** Visual Studio 2022 (`-G "Visual Studio 17 2022" -T v143`) + Cygwin (`make`, `gcc-core`, `gcc-g++`) to build Ragel 6.10
- **Optimization & ISA:** `Release` (`/O2`) with `/arch:AVX2` (enables AVX2, SSE4.2, POPCNT, BMI/BMI2, and `teddy_avx2`)
- **CRT variants (8 total):** `x86` and `x64` × `/MT`, `/MTd`, `/MD`, `/MDd`
- **CPU Requirement:** Built binaries require an **AVX2-capable CPU** (Intel Haswell 2013+ / AMD Excavator or Zen 2015+). Users needing older SSSE3 CPU support should use the **`5.4.0-rc1`** prerelease.

The `upload_results` directory is packed via `upload_results/hyperscan.redist.win.nuspec` using the standard native C++ NuGet layout (`build/native/`). Its `hyperscan.redist.win.targets` file automatically adds `build/native/include/` and selects the matching `build/native/lib/<arch>_<crt>/` directory based on the consuming project's `RuntimeLibrary` setting.

To run a dry-run build without pushing to nuget.org, trigger the **hyperscan-build** workflow manually from the Actions tab with `publish_nuget` left unchecked (the default), inspect/download the uploaded `.nupkg` and `.7z` SDK artifacts, and check `publish_nuget` when ready to publish.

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
