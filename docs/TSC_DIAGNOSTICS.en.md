# TSC diagnostics and inspection API

[中文](TSC_DIAGNOSTICS.zh.md) | [English](TSC_DIAGNOSTICS.en.md) | [Русский](TSC_DIAGNOSTICS.ru.md) | [日本語](TSC_DIAGNOSTICS.ja.md)

[Back to documentation index](README.en.md) · [TSC opcode reference](GSC_OPCODE_REFERENCE.en.md)

Reference for editor and tooling developers integrating with LiarsoftTool's compiler-backed validation and structured document parsing. External tools should not re-implement a separate TSC parser or compiler. Run `liarsofttool -h` for user-facing CLI flags.

## Validation (`--check-tsc`)

`--check-tsc` invokes the built-in TSC compiler in memory without writing `.gsc` output:

- Accepts one or more files; currently reports the first error per file.
- Requires an explicit target encoding via `-e` (`auto` is rejected) and cannot be combined with output paths, conversion options, or update checks.
- **Exit codes**: `0` when all inputs pass; `1` on diagnostics or CLI invocation errors. Invocation errors are written to stderr and do not guarantee JSON output.

### JSON diagnostics (`--diagnostics=json`)

Writes diagnostics to stdout (`diagnostics` is an empty array when valid):

```json
{"diagnostics":[{"file":"scene.tsc","severity":"error","message":"line 3: unknown command: missing","line":3,"column":null}]}
```

| Field | Type | Description |
| --- | --- | --- |
| `file` | `string` | Input file path |
| `severity` | `string` | Diagnostic severity (for example `"error"`) |
| `message` | `string` | Full diagnostic message |
| `line` | `number \| null` | 1-based source line, or `null` for whole-file / unlocated errors |
| `column` | `null` | Exact column is not currently reported; editors should highlight the entire line |

### C++ API

Call `liarsoft::checkTsc(text, encoding)` in [include/gsc_decompiler.h](../include/gsc_decompiler.h), returning `std::vector<TscDiagnostic>` (`line == 0` denotes a whole-file diagnostic).

## Structured inspection (`--inspect-tsc`)

`--inspect-tsc` takes a single file path or `-` to read UTF-8 text from stdin and always emits JSON (protocol `version: 1`):

- Reuses compiler syntax validation without target-encoding restrictions and writes no `.gsc` file.
- **Exit codes**: `0` on success, `1` on error.
- On syntax errors, only partial line records may be returned; callers must preserve the original source text and disable visual edits.
- Older LiarsoftTool versions do not implement this protocol; editors should prompt users to upgrade rather than falling back to a custom parser.

### Response structure

| Level | Fields | Description |
| --- | --- | --- |
| Root | `version` | Protocol version (`1`) |
| Root | `byteFormat`, `schema` | Detected container byte format and instruction schema |
| Root | `lines` | Ordered array of parsed source lines |
| Root | `diagnostics` | Array of syntax diagnostics |
| Line (`lines[]`) | `kind`, `line`, `start`, `end`, `opcode`, `tokens` | Line range includes the original line break; known layouts with unknown semantics retain `opcode` |
| Token (`tokens[]`) | `value`, `quoted`, `role`, `start`, `end` | `value` is decoded; `role` distinguishes commands, labels, target references, strings, expressions, and numbers |

### Offset convention

Every `start` / `end` pair is a **zero-based, half-open UTF-8 byte offset** in the source (including quotes)—**not** a UTF-16 code unit or column index.

### C++ API

Call `liarsoft::inspectTsc(text)` in [include/gsc_decompiler.h](../include/gsc_decompiler.h), returning `TscDocument`.
