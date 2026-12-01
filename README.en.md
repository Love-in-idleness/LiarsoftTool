# LiarsoftTool

[中文](README.zh.md) | [English](README.en.md) | [Русский](README.ru.md) | [日本語](README.ja.md)

![LiarsoftTool](image.png)

A resource tool for CodeX RScript games, targeting works by Liar-soft, raiL-soft, and related creators. Actual compatibility varies by game and engine version.

To generate Ren'Py projects, use the separate [rscript2renpy](https://github.com/Love-in-idleness/rscript2renpy) project.

## Overview

| Area | Description | Status |
| --- | --- | --- |
| Archives and media | Pack and unpack `XFL`/`LWG`; convert `WCG`, `LIM`, `WAV`/`OGG`, and CodeX `BMP` | Standard |
| Script extraction and rebuild | `GSC ↔ TSC` (default) and dialogue-only `GSC ↔ TXT` | `TSC` is experimental |
| Resource browser and preview | Inspect folders, archives, and nested archives without unpacking: images, audio, text, read-only TSC, and hex | Standard |
| [EXE editor](docs/EXE_EDITOR.en.md) | Edit verified font charsets, embedded strings, and line-break rules into a separate EXE | Experimental (off by default) |
| [RScript Runtime](runtime/README.en.md) | Windows loader and optional DLLs for loose-resource overrides and UTF-8 support | Experimental (not built by default) |

## Installation and requirements

Download binaries for your platform from [Releases](https://github.com/Love-in-idleness/LiarsoftTool/releases). GUI and CLI are distributed separately:

- **Windows**: Compressed single-file EXEs. The GUI bundles the required media runtimes.
- **Linux**: Standalone binaries; grant execute permission after download. The GUI requires **GTK4 4.10+** and **libadwaita 1.5+**; audio previews also require a GTK media backend and GStreamer Ogg/Vorbis plugins.

For building from source, see [Building and packaging](docs/BUILDING.en.md).

## Quick start

> [!IMPORTANT]
> Always work on copies of your game files. Output defaults to the input directory and may overwrite existing files with the same name.

### Graphical interface (GUI)

1. Add files or folders in **Conversion tasks**, or drag them into the window.
2. Check encoding, output location, and optional recursion, pack-only, or unpack-only switches on the right panel.
3. Start conversion. If warnings or errors occur, copy the full error details.

### Command line (CLI)

Program help is the single source of truth for options, supported formats, and conversion examples:

```bash
liarsofttool -h
```

## Encoding rules

- **Automatic detection**: Resource encoding defaults to `auto`, which detects input GSC encoding. Short text or mixed encodings may require manual selection.
- **Typical encodings**: Original Japanese titles usually use `CP932`; Chinese patches usually use `GBK`.
- **Explicit encoding required**: Compiling GSC, packing directories, and encoding checks do not accept `auto`; choose an explicit encoding.
- **Archives and legacy text**: `auto` does not detect archive filenames or other legacy text, which remain `CP932`.
- **UTF-8 boundary**: UTF-8 is not offered as a resource encoding. Text formats such as `TSC` and the runtime Unicode module retain UTF-8 support.

## Features

### Resource browser and preview

- Open folders, `XFL`, `LWG`, and nested archives directly in **Resources** without unpacking first. File and folder pickers start in your home directory.
- Select an entry to view images (zoom and transparent background), play audio (pause, seek, volume), read text, display `GSC` as read-only `TSC`, or inspect paged hexadecimal bytes.
- Switch encoding if text appears garbled; `TSC` always uses UTF-8.
- Browsing is read-only and never modifies inputs. **Export raw bytes** performs no format conversion; to convert an archive entry, export it first and add it to Conversion tasks.

### Editing scripts (TXT / TSC)

- **TXT**: Dialogue-only workflow. Enter translations after `>`. Select **GSC→TXT** in the GUI to extract; rebuilding automatically uses the same-name `.gsc` beside the TXT (for example, `scene.gsc` for `scene.txt`).
- **TSC**: Default GSC export format for both GUI and CLI. Stores complete commands and text as UTF-8 and compiles back into the target game's encoding. Because `GSC→TSC` is experimental, keep the original `.gsc` along with generated labels and metadata; successful conversion does not guarantee compatibility with every engine version. See the [TSC opcode reference](docs/GSC_OPCODE_REFERENCE.en.md).

### Interface and settings

- Conversion options stay visible on the right side of the **Conversion tasks** page.
- **Settings** provides system/light/dark themes, UI language (Chinese, English, Russian, Japanese; follows the system language by default; manual changes apply after restart), a separate **Experimental features** group, and shortcuts for update checks, issue reporting, and the user guide.
- Update checks are triggered manually and only open the release page; nothing is downloaded or installed automatically.

### Experimental features

- **EXE editor**: Enable it under Settings → Experimental features to unlock a dedicated page for font charsets, window titles, control prompts, scene captions, and line-break rules. Long translations are relocated into a separate output EXE; unverified entries stay read-only. Changing font charsets does not change the Windows system locale. See the [EXE editor guide](docs/EXE_EDITOR.en.md); CLI options are listed in `liarsofttool -h`.
- **RScript Runtime**: Maintained on the main branch alongside the converter and disabled in default builds. Provides a Windows loader, optional DLLs, loose-resource overrides, and UTF-8 adaptation. See the [RScript Runtime guide](runtime/README.en.md).

## Documentation and feedback

- [Documentation](docs/README.en.md) · [Building and packaging](docs/BUILDING.en.md) · [Roadmap](docs/ROADMAP.en.md)
- When reporting issues, include the program version, input type, selected encoding, and complete error details.
- Use legally owned resources only and do not upload game files publicly.

## License and credits

LiarsoftTool is licensed under **GPLv3** (see [COPYING](COPYING)). Third-party components retain their own licenses:

- [RaiLTools](https://github.com/EusthEnoptEron/RaiLTools) — archive and script format research.
- [arc_unpacker](https://github.com/vn-tools/arc_unpacker) — GPLv3 image decompression code.
- [GARbro](https://github.com/crskycode/GARbro) — WCG encoder reference.
- [stb](https://github.com/nothings/stb) — image loading and writing.
- [WebP](https://chromium.googlesource.com/webm/libwebp/) — lossless WebP support.
- [Ogg / Vorbis](https://xiph.org/vorbis/) — audio support; [license notices](docs/THIRD_PARTY_AUDIO_LICENSES.md).
- [GTK4 / libadwaita](https://www.gtk.org/) — shared desktop interface.
- [GStreamer](https://gstreamer.freedesktop.org/) — audio previews through GTK's media backend.
- [libcurl](https://curl.se/libcurl/) — HTTPS update checks.
- [uchardet](https://www.freedesktop.org/wiki/Software/uchardet/) — GSC encoding detection; [license notices](docs/THIRD_PARTY_UCHARDET_LICENSES.md). Statically linked, unmodified 0.0.8 [source](https://deb.debian.org/debian/pool/main/u/uchardet/uchardet_0.0.8.orig.tar.xz), used under GPLv2 or later.
- [HDE32](https://github.com/TsudaKageyu/minhook/tree/v1.3.4/src/hde) — x86 instruction decoding for EXE editing; [license](third_party/hde32/LICENSE.txt).
