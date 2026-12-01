# Documentation index

[中文](README.zh.md) | [English](README.en.md) | [Русский](README.ru.md) | [日本語](README.ja.md)

[Back to main README](../README.en.md)

## User guides

| Document | Scope |
| --- | --- |
| [Project overview and quick start](../README.en.md) | Capabilities, installation, encoding rules, and GUI usage; run `liarsofttool -h` for CLI options |
| [TSC opcode reference](GSC_OPCODE_REFERENCE.en.md) | TSC commands, opcode mappings, VM instruction families, and metadata lines |
| [EXE editor (experimental)](EXE_EDITOR.en.md) | Editing verified PE32/x86 font charsets, embedded strings, and line-break rules |
| [RScript Runtime](../runtime/README.en.md) | Experimental Windows loader, loose-resource overrides, UTF-8 adaptation, and standalone build |

## Building, roadmap, and conventions

| Document | Scope |
| --- | --- |
| [Building and packaging](BUILDING.en.md) | Linux, MSYS2 UCRT64, cross-compilation, single-file Windows packaging, and CI overview |
| [Roadmap and experimental branches](ROADMAP.en.md) | Current scope, experimental branches, and long-term direction |
| [Working conventions](../AGENTS.en.md) | Change boundaries, documentation rules, and verification commands |

## Developer and integration reference

| Document | Scope |
| --- | --- |
| [TSC diagnostics and inspection API](TSC_DIAGNOSTICS.en.md) | Machine-readable `--check-tsc --diagnostics=json` and `--inspect-tsc` protocols plus C++ entry points |
| [Runtime DLL development guide](../runtime/SDK.en.md) | RScript Runtime C ABI exports, host context layout, lifecycle, and safety rules |
| [Runtime engine audit](../runtime/ENGINE_AUDIT.en.md) | Binary evidence for file imports, GDI glyph paths, Unicode mapping, and kinsoku bridging |

## Engine and format audits

The documents below record static-analysis evidence for specific builds and samples. Regular users do not need them; addresses and conclusions apply only to the builds identified in each document.

| Document | Scope |
| --- | --- |
| [Audio container audit](AUDIO_PROCESSING_AUDIT.en.md) | WAV/OGG extraction and wrapping rules, plus CannonBall ACM path evidence |
| [RsComp.dll and media commands](RSCOMP_MEDIA_AUDIT.en.md) | Media command layouts across two `RsComp.dll` builds and MP3 preview resource check |
| [CannonBall engine audit](CANNONBALL_ENGINE_AUDIT.en.md) | LIM, XFL/LWG ordering and bounds, Windows encoding API, and current feature boundaries |
| [Evermaiden engine audit](EVERMAIDEN_ENGINE_AUDIT.en.md) | Vorbis mode 3 WAV, optimized kinsoku tables, font call shapes, and official GSC trailer verification |
| [Khime / Albatross engine audit](KHIME_ALBATROSS_ENGINE_AUDIT.en.md) | Font call shapes, LIM/WCG channel dispatch, archive, and audio verification |
| [Jeanne / Kagerou engine audit](JEANNE_KAGEROU_ENGINE_AUDIT.en.md) | `CreateFontA` variants, XML escaping for special LWG layer names, and media paths |
| [CNMI trial audit](CNMI_TRIAL_ENGINE_AUDIT.en.md) | Preserving empty LWG entries and verifying the LWG payload-length field |

## Licenses

- [GPLv3 license](../COPYING)
- [Audio dependency licenses (Ogg / Vorbis)](THIRD_PARTY_AUDIO_LICENSES.md)
- [uchardet licenses](THIRD_PARTY_UCHARDET_LICENSES.md)
- [HDE32 license](../third_party/hde32/LICENSE.txt)
