# Building and packaging

[中文](BUILDING.zh.md) | [English](BUILDING.en.md) | [Русский](BUILDING.ru.md) | [日本語](BUILDING.ja.md)

[Back to documentation index](README.en.md) · [Main README](../README.en.md)

Run all commands from the repository root. Build dependencies are required only on the build host; release users do not need a development environment installed.

## Prerequisites and CMake options

| Scope | Required dependencies |
| --- | --- |
| Core / CLI | CMake 3.10+, C++17 compiler, WebP, Vorbis/Ogg, static `uchardet`, `libcurl` 7.85+; Unix also requires `iconv` |
| GUI (additional) | GTK4 4.10+, libadwaita 1.5+, `gettext`, `pkg-config` |
| Audio preview (additional) | GTK media backend, GStreamer `base` and `good` plugins |
| Tests (additional) | `libvorbisenc`; headless Linux GUI tests also use `xvfb-run`, `xgettext`, and `msgcmp` |

| CMake option | Default | Description |
| --- | --- | --- |
| `BUILD_GUI` | `ON` | Build the GTK4/libadwaita GUI; set to `OFF` for CLI-only builds without GUI dependencies |
| `BUILD_TESTING` | `ON` | Build and register CTest targets |
| `BUILD_RUNTIME` | `OFF` | Enable shared RScript Runtime modules and tests inside the main build |

## Linux

Debian / Ubuntu (with repositories meeting the minimum versions above):

```bash
sudo apt install build-essential cmake pkg-config libwebp-dev libvorbis-dev libogg-dev libuchardet-dev libcurl4-openssl-dev libgtk-4-dev libadwaita-1-dev gettext gstreamer1.0-plugins-base gstreamer1.0-plugins-good
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j2
ctest --test-dir build --output-on-failure
```

Output binaries are `build/liarsofttool` and `build/liarsofttool-gui`. Pass `-DBUILD_GUI=OFF` during configuration for a CLI-only build.

## Windows (MSYS2 UCRT64)

Install dependencies in an MSYS2 **UCRT64** shell and run from the repository root:

```bash
pacman -S mingw-w64-ucrt-x86_64-{gcc,cmake,make,pkgconf,libadwaita,gettext-tools,libwebp,libvorbis,libogg,uchardet,curl,gstreamer,gst-plugins-base,gst-plugins-good}
cmake -S . -B build -G "Unix Makefiles" -DCMAKE_BUILD_TYPE=Release
cmake --build build -j2
bash tools/bundle_windows.sh build build/windows-bundle /ucrt64
```

- The target directory `build/windows-bundle` must not already exist.
- `windows-bundle` is an intermediate runtime directory; run `build/windows-bundle/bin/liarsofttool-gui.exe` directly to verify the build.
- Keep the GStreamer plugins and plugin scanner alongside GTK for audio previews.
- For CLI-only builds, pass `-DBUILD_GUI=OFF`; GTK4/libadwaita and `bundle_windows.sh` are not required.

## Single-file Windows releases

Use [Enigma Virtual Box](https://www.enigmaprotector.com/en/downloads.html), Python 3.9+, and GNU `objdump` to pack the intermediate bundle into separate CLI and GUI single-file EXEs (end users do not need Enigma installed):

```bash
python tools/pack_windows.py build/windows-bundle build/windows-single "C:/Program Files/Enigma Virtual Box/enigmavbconsole.exe"
python tests/test_windows_pack.py
```

- The output directory `build/windows-single` must not already exist.
- Publish `liarsofttool.exe` and `liarsofttool-gui.exe` separately rather than combining them into a ZIP.
- Compression and GUI media subprocess support are enabled; the CLI executable includes only its own runtime DLLs.
- After packing, verify conversion, all four UI languages, image previews, and audio playback—do not stop at checking that the EXEs were produced.
- Linux build hosts can run the same script with Wine installed; paths are translated through `winepath`.

## Cross-building Windows from Linux

Prepare Windows-target WebP, Vorbis/Ogg, a static `uchardet` library, `libcurl` 7.85+, and a MinGW toolchain. Point CMake at those target libraries via `CMAKE_PREFIX_PATH` or individual library variables so host Linux libraries are never linked.

CLI example:

```bash
cmake -S . -B build/win -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_SYSTEM_NAME=Windows -DBUILD_GUI=OFF \
    -DCMAKE_CXX_COMPILER=x86_64-w64-mingw32-g++-posix \
    -DCMAKE_PREFIX_PATH=/path/to/windows-dependencies
cmake --build build/win -j2
```

- Cross-building the GUI also requires matching Windows-target GTK4/libadwaita development libraries and `pkg-config` files.
- Keep the compiler, target architecture, runtime, and thread model consistent across all libraries; never mix UCRT64 and MINGW64 libraries.

## Optional: RScript Runtime

RScript Runtime is maintained alongside the converter on the main branch and excluded from default builds:

- Add `-DBUILD_RUNTIME=ON` to the main CMake configuration to build shared runtime components and tests.
- The 32-bit Windows loader and feature DLLs can also be built standalone without GTK or libcurl; see [RScript Runtime: Building and validation](../runtime/README.en.md#building-and-validation).

## Automated builds (CI)

[GitHub Actions](../.github/workflows/ci.yml) builds and tests on pushes, pull requests, and manual runs:

- Linux x64 CLI, GUI, and shared runtime;
- Windows x64 CLI and GUI (MSYS2 UCRT64);
- Windows x86 (32-bit) runtime across both enabled and disabled game-module builds.

Tests use generated fixtures only; they never launch real games or upload game assets, and the workflow does not publish releases automatically. See the repository Actions tab for logs.
