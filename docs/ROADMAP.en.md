# Roadmap and experimental branches

[中文](ROADMAP.zh.md) | [English](ROADMAP.en.md) | [Русский](ROADMAP.ru.md) | [日本語](ROADMAP.ja.md)

[Back to documentation index](README.en.md) · [Main README](../README.en.md)

## Main branch focus

The main LiarsoftTool application provides resource conversion, a GTK4/libadwaita GUI, and archive browsing/previews without prior extraction (see the [main README](../README.en.md) for usage). Ongoing priorities:

- Expanding format compatibility and bounds validation across CodeX RScript engine variants;
- Improving cross-platform usability;
- Maintaining clean, machine-readable public interfaces for external editors and tooling (such as the [TSC diagnostics and inspection API](TSC_DIAGNOSTICS.en.md)).

## Experimental components and branches

| Component / Branch | Location | Description |
| --- | --- | --- |
| [RScript Runtime](../runtime/README.en.md) | Main branch (not built by default) | Windows loader and optional DLLs for loose-resource overrides and UTF-8 adaptation |
| [EXE editor](EXE_EDITOR.en.md) | Main branch (disabled by default) | Verified PE32/x86 font charset, embedded string, and line-break rule editing |
| `codex/tsc-vscode` | Experimental branch | [VS Code extension and visual TSC authoring](https://github.com/Love-in-idleness/LiarsoftTool/blob/codex/tsc-vscode/tsc-vscode/README.en.md): highlighting, validation, compilation, and scenario editing for SevenBridge and Forest profiles |

Experimental branches are not merged into the main program and are not guaranteed to stay in sync with every main-branch feature or format. Read the branch documentation before use and verify against the target game.

## Scope boundaries and long-term direction

- Continue improving semantic TSC authoring and resource management workflows.
- Full engine emulation and a general-purpose game runner are outside the scope of LiarsoftTool.
- The native Ren'Py generation backend (`--pure-renpy`) is tracked separately in the [rscript2renpy roadmap](https://github.com/Love-in-idleness/rscript2renpy/blob/main/docs/ROADMAP.en.md) and is not yet implemented.
