# Repository guidelines

[中文](AGENTS.zh.md) | [English](AGENTS.en.md) | [Русский](AGENTS.ru.md) | [日本語](AGENTS.ja.md)

[Documentation index](docs/README.en.md) · [Main README](README.en.md)

## Repository layout and scope

| Path | Responsibility |
| --- | --- |
| `include/`, `src/` | Shared core library `liarsofttool_core` (archives, GSC/TSC, encodings, images, audio, previews, PE/kinsoku/EXE editing), CLI, and GTK4/libadwaita GUI |
| `runtime/` | Experimental 32-bit Windows loader and optional DLLs (loose-resource overrides, UTF-8, kinsoku); off by default |
| `po/` | GUI translation catalogs (`zh_CN.po`, `ru.po`, `ja.po`) |
| `tests/`, `runtime/tests/` | Unit tests, I/O fault injection, CLI/GUI regressions, and packaging rule tests |
| `tools/` | Windows runtime bundling and single-file packaging scripts |
| `docs/` | Build guide, command/API references, roadmap, and reverse-engineering audits |

- This repository owns resource conversion and browsing, GSC/TSC tooling, experimental EXE editing, and the experimental RScript Runtime. Ren'Py project generation and execution belong in the separate `rscript2renpy` repository.

## Change and safety principles

- **Start cleanly**: Check `git status` and preserve existing edits; read the relevant `README`, `CMakeLists.txt`, and affected modules before editing.
- **Single core path**: CLI, Linux/Windows GUI, and `runtime/` share `liarsofttool_core`; do not maintain duplicate conversion or parser paths.
- **Evidence first**: Establish unknown formats, opcodes, pixel algorithms, PE layouts, and engine behavior from original files, EXEs, or reproducible static analysis—never guess.
- **Data and original-file protection**: Keep original game files read-only; run conversions and tests on copies or temporary directories. Preserve bounds checks, strict encoding errors, warnings, and atomic/safe file writes; simplification must not weaken data protection.
- **Keep GUI translations in sync**: When adding or editing user-visible GUI strings, update catalogs under `po/` and verify translation checks pass.
- **Repository and branch hygiene**: Never delete or commit private assets, build outputs, or personal configuration. Branch documentation must describe only features present in that branch; never merge feature code while syncing docs.

## Documentation rules

- **Clear separation**: Keep `README` user-facing, build/packaging steps in [Building and packaging](docs/BUILDING.en.md), and developer APIs or binary evidence in `docs/` or `runtime/` technical references.
- **Single source for CLI help**: Maintain CLI flags, supported formats, and conversion examples in program help only; point docs to `liarsofttool -h`.
- **Four-language parity**: Maintain `.zh.md`, `.en.md`, `.ru.md`, and `.ja.md` with aligned structure and facts; unsuffixed `.md` files serve solely as language selectors.
- **Concise, durable content**: Use replaceable paths without maintainer-specific setup. Omit task diaries, chat decisions, commit histories, and stale counts; retain current behavior, practical limits, and reproducible evidence.
- **Attribution and links**: Preserve original licenses, copyright notices, provenance, and necessary unknowns; remove or update links whenever documents are deleted or renamed.

## Verification and reporting

See [Building and packaging](docs/BUILDING.en.md) for configuration. Run standard checks from the repository root:

```bash
cmake --build build -j2
ctest --test-dir build --output-on-failure
git diff --check
```

- **Reusing build directories**: Check source path and generator in `CMakeCache.txt` first; never mutate an existing directory's toolchain in place.
- **Scope checks to the change**:
  - Shared conversion changes: verify CLI and available GUI; run `gui_translations` when touching GUI strings or `po/`.
  - `runtime/` changes: run runtime tests via `-DBUILD_RUNTIME=ON` or a standalone `runtime/` build.
  - Cross-platform changes: verify Windows builds and available Wine regressions when supported in the environment.
  - Output-format changes: when downstream `rscript2renpy` is available locally, verify reading, generation, and lint; otherwise note it explicitly as unverified.
  - Documentation-only changes: verify relative links, anchors, balanced code fences, four-language structure, actual `liarsofttool -h`, and `git diff --check`—no rebuild or game launch required.
- **Separate reporting**: Report automated tests, static analysis, and real-device validation separately without conflating them; never re-download release packages for verification.

## Git and permissions

- Keep commits focused on independently verified tasks and include only relevant files.
- Pushes, tags, releases, and version bumps require an explicit user request. Feature branches intended to trigger CI can use `codex/<topic>` (see [.github/workflows/ci.yml](.github/workflows/ci.yml)).
- Never execute unknown EXEs, perform administrator operations, install globally, or bypass file permissions without explicit authorization.
