# RScript Runtime (experimental)

[中文](README.zh.md) | [English](README.en.md) | [Русский](README.ru.md) | [日本語](README.ja.md)

[Documentation index](../docs/README.en.md) · [DLL development guide](SDK.en.md) · [Engine audit](ENGINE_AUDIT.en.md)

Experimental 32-bit Windows DLL extension set for running loose override resources and UTF-8 scripts directly on original CodeX RScript executables—without modifying EXEs on disk, replacing official `RsComp.dll`, or re-implementing the engine.

- Uses PE import names and shared machine-code patterns rather than game names, EXE hash allowlists, or hardcoded addresses.
- `Forest` and `SevenBridge` serve as regression samples, not an allowlist.

## Components

Place the built `RScriptLauncher.exe`, `RScriptHost.dll`, `kinsoku.json`, and feature DLLs in one directory; you do not need to copy them into the game directory.

| File | Purpose | Dependencies and notes |
| --- | --- | --- |
| `RScriptLauncher.exe` | GUI/CLI launcher and pre-launch checker | Selects game, override directory, DLLs, and runs `--check` |
| `RScriptHost.dll` | Plugin host | Loaded on demand by the launcher; not toggled manually |
| `RScriptFiles.dll` | Hooks synchronous file reading by import name | Required by Resources and Unicode |
| `RScriptResources.dll` | Loads loose override resources and current-format TSC first | Enabling automatically checks Files |
| `RScriptUnicode.dll` | Renders characters beyond CP932 in UTF-8 overrides and hooks kinsoku | Enabling automatically checks Files |

- Unchecking `RScriptFiles.dll` also unchecks `RScriptResources.dll` and `RScriptUnicode.dll`. When all DLLs are unchecked, the original game launches directly with no injection. Changes take effect on the next launch.
- Use **Add DLL...** to register third-party extensions (disabled by default; see [DLL development guide](SDK.en.md)). **Load trusted DLLs only**: the launcher provides no sandbox, and any DLL can read or modify the entire game process.
- No Wiki DLL is bundled, and runtime unloading is not supported. Always keep files from a single build together; do not mix generic DLLs with earlier Forest-only builds.

## Quick start

> [!IMPORTANT]
> Test on a copy of the game first. Even though the runtime never modifies original resource files, the game itself may still write saves or settings.

1. Launch `RScriptLauncher.exe` and select the game executable under **Game executable**.
2. Choose an **Override resources** directory (leave empty to use the game directory).
3. Enable the desired DLLs, click **Check compatibility**, and click **Start game** once checks pass.

## Pre-launch compatibility check

Clicking **Check compatibility** (or running `RScriptLauncher --check`; see `RScriptLauncher --help` for full CLI flags) inspects the game, DLLs, and override scripts read-only in the background:

- Does not launch the game, load extension DLLs, or create/modify glyph dictionaries; supports cancellation via **Cancel check**.
- Changing the game path, override directory, or DLL selection invalidates prior results.
- Each script is diagnosed independently so one corrupt file does not hide errors in others. Glyph accounting separates original reservations, historical mappings, newly required mappings, and remaining slots (characters lossless in CP932 consume no new slots).

| Status | Meaning | Blocks launch? |
| --- | --- | --- |
| **ERROR** | Confirmed error that must be fixed | Yes (CLI exits non-zero) |
| **PENDING** | Cannot be fully verified statically; deferred to DLL initialization | No (CLI exits `0` when only warnings/pending items exist) |
| **INCOMPLETE** / **CANCELLED** | Check did not finish or was cancelled; not a pass | CLI exits non-zero |

- `--check` cannot be combined with `--wait`. Normal launches repeat only lightweight checks without recompiling the whole patch.
- Standalone builds without built-in game modules run basic checks only. Static checks cannot confirm every font glyph, runtime import target, or hook conflict with other DLLs; real playthrough testing is still required.

## Loose-resource overrides

The override directory mirrors the game's relative layout (for example `scr/2100.tsc`, `grpe/9001.webp`, `voice/0001.ogg`, `grps/tbox01/.meta.xml`); you do not need to duplicate the entire game. Assets are converted on demand in memory without altering original files.

| Resource type | Same-name priority (high → low) |
| --- | --- |
| Audio | `ogg > wav` |
| Scripts | `tsc > gsc` |
| Images | `webp > png > lim > wcg` |
| Composite images | Directory containing `.meta.xml` `> lwg` |

- Keep `.meta.xml` together with its referenced component images to preserve coordinates, dimensions, and entry names.
- Original game paths are used only when an override does not exist. If a selected override is corrupt or incomplete, an error is reported instead of silently falling back to a lower-priority file.
- Override `TSC` files must be exported by the current LiarsoftTool and saved as UTF-8 with generated labels and metadata intact (high-level official compiler features such as `#include` and macros are unsupported).
- `TSC` preserves its container format and verifies header length against any matching loose or XFL original `GSC`, failing on mismatch; new scenes with no reference are never guessed.

## UTF-8 and line-break rules

To use UTF-8 translations, enable **Files**, **Resources**, and **Unicode** together. With Resources alone, TSC text must still be representable in CP932; original GSC scripts always remain CP932.

### Character range and glyph mapping

- Covers Basic Multilingual Plane (BMP) scripts such as common Chinese, Japanese, and Russian; supplementary-plane characters (such as emoji) and general complex shaping are unsupported.
- Up to **1880** distinct characters outside CP932 can be mapped (reduced by slots already used by the original game). Installed fonts must still contain glyphs for those characters.
- Slot reservations follow override priority: a loose GSC in the override directory shadowed by a same-name TSC no longer reserves original slots, while original game scripts, static EXE data, and historical dictionaries keep their reservations and never reclaim old glyphs.

### Line-start and line-end rules (`kinsoku.json`)

- When Unicode is enabled, the launcher reads [kinsoku.json](kinsoku.json) from its own directory, or a custom file via `--kinsoku "custom.json"` (explicitly passed files are always validated; no file is required when Unicode is off and the flag is omitted).
- `no_line_start` lists characters forbidden at line start (such as `。）」`); `no_line_end` lists characters forbidden at line end (such as `（「`). The bundled file covers common CJK punctuation, small kana, ASCII punctuation, and directional quotes.
- Validation requires valid UTF-8, size ≤ 64 KiB, BMP characters only, and disjoint sets; missing or invalid files block launch.
- Rules hook directly into the engine's line-break classifier without inserting hard line breaks into script text and do not implement full Unicode UAX #14.

### User data and log paths

Logs and glyph dictionaries are stored under user local data and never written into the game directory:

| Artifact | Path | Notes |
| --- | --- | --- |
| Glyph dictionary | `%LOCALAPPDATA%\LiarsoftTool\RScriptRuntime\<key>\glyphs.bin` | Do not delete when keeping old saves or backlog; back it up alongside saves and keep game/override paths unchanged. Changing paths or EXE contents selects a different dictionary; one dictionary cannot be shared concurrently by multiple game instances; old experimental dictionaries are not migrated automatically |
| Host log | `%LOCALAPPDATA%\LiarsoftTool\RScriptRuntime\host-<pid>.log` | Detailed initialization and runtime diagnostics for the host and plugins |

## Compatibility scope and limits

- **Supported hooks**: `CreateFileA`, `ReadFile`, `SetFilePointer`, `GetFileSize`, and `CloseHandle` in the PE standard import table; ANSI GDI glyph/text/extent APIs plus module-scoped CP932 classification (without changing Windows system locale); full comparison groups of the shared kinsoku classifier (the 32-bit bridge requires SSE).
- **Known limits**: Missing imports, corrupt import tables, existing hook conflicts, or unrecognized kinsoku classifiers block loading with an error. Delay-loaded imports, dynamically resolved functions, file reads inside other DLLs, directory enumeration, memory-mapped or async I/O, and MCI video playback are not intercepted.
- Successful DLL initialization alone does not guarantee compatibility across all scenes, saves, fonts, or plugin combinations.

## Building and validation

Build the runtime standalone from the repository root (no GTK or `libcurl` required) using **CMake 3.16+**, a 32-bit Windows MinGW toolchain, and matching static WebP, Vorbis/Ogg, and `uchardet` libraries:

```bash
cmake -S runtime -B build/runtime-win32 \
  -DCMAKE_SYSTEM_NAME=Windows \
  -DCMAKE_C_COMPILER=i686-w64-mingw32-gcc-posix \
  -DCMAKE_CXX_COMPILER=i686-w64-mingw32-g++-posix \
  -DCMAKE_FIND_ROOT_PATH=/path/to/windows-x86-dependencies \
  -DCMAKE_FIND_ROOT_PATH_MODE_INCLUDE=ONLY \
  -DCMAKE_FIND_ROOT_PATH_MODE_LIBRARY=ONLY \
  -DCMAKE_FIND_ROOT_PATH_MODE_PROGRAM=NEVER \
  -DBUILD_TESTING=OFF
cmake --build build/runtime-win32 -j2
```

- Outputs are placed in `build/runtime-win32/`, including the sample plugin `RScriptLogExample.dll`. Never mix Linux and Windows libraries or different runtimes.
- Only Windows builds produce the launcher and feature DLLs; passing `-DBUILD_RUNTIME=ON` to the main CMake build enables shared resource and Unicode tests on any host.
- Full Windows test suites also require Python 3 and the Vorbis encoder library; cross-built tests accept `-DRSCRIPT_WINE=...`.
- Automated tests, Wine checks, and full native Windows playthroughs are distinct levels of verification; obtain game files legally.

For licensing and third-party notices, see the [main README](../README.en.md#license-and-credits) and [uchardet license notices](../docs/THIRD_PARTY_UCHARDET_LICENSES.md).
