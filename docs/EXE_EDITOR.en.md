# EXE editor (experimental)

[中文](EXE_EDITOR.zh.md) | [English](EXE_EDITOR.en.md) | [Русский](EXE_EDITOR.ru.md) | [日本語](EXE_EDITOR.ja.md)

[Back to documentation index](README.en.md) · [Main README](../README.en.md)

Edits font charsets, embedded strings, and line-break rules in recognized CodeX RScript PE32/x86 game executables. Disabled by default; always writes a separate output EXE and never modifies the source file.

## Enabling and workflow

### Graphical interface (GUI)

Enable **EXE editor (experimental)** under **Settings → Experimental features** to unlock the dedicated **EXE editor** page:

1. **Open and verify source encoding**: Open an EXE and verify its original text encoding. If text is garbled or cannot be confirmed automatically, choose the original encoding explicitly and re-inspect; neither `gbk` in a filename nor the font charset proves embedded strings were transcoded.
2. **Choose target encoding and edit text**: Window titles, control prompts, error messages, and recognized scene captions appear side by side as original vs. translated text. Entries whose references cannot be verified stay read-only.
3. **Optional target-encoding defaults**: Click **Use target-encoding defaults** to populate line-break rules, standard translations for recognized stock prompts, and standard font names. Manually edited translations are preserved; game-specific titles and scene names still require manual translation.
4. **Review line-break rules and save**: Edit rule characters directly or import a JSON file, then click **Save As** to write a new EXE. Output cannot target the input file or any hard-link/symlink alias of it.

- Switching files, closing the window, or disabling the experimental switch with unsaved edits prompts to save, discard, or cancel.
- Analysis and generation run in the background; cancelling discards stale results, and if saving already completed before cancel took effect, the UI reports that explicitly.

### Command line (CLI)

The CLI supports read-only inspection, editing strings by entry ID, and applying target-encoding defaults; run `liarsofttool -h` for flags and examples. Regular resource conversion and recursive directory modes ignore EXE files.

## Supported encodings and defaults

- **Target encodings**: `CP932`, `GBK`, `CP950`, `CP949`, `CP1250`–`CP1258`.
- **Encoding boundaries**: `UTF-8` is not offered as a resource encoding, and the EXE editor does not accept `GB18030` (TSC, JSON, UI, paths, and the Unicode runtime retain UTF-8). Complex text shaping (such as Arabic) is not implemented.
- **System locale note**: Font charset, source text encoding, and the Windows system locale are independent; displaying the text at runtime still requires a matching ANSI code page and font.

| Target encoding | Default language for stock prompts |
| --- | --- |
| `CP932` | Japanese |
| `GBK` | Simplified Chinese |
| `CP950` | Traditional Chinese |
| `CP949` | Korean |
| `CP1251` | Russian |
| Other `CP125x` | English |

- Defaults only match known stock strings or their standard translations; game-specific strings and custom edits are left untouched.
- Recognized strings are transcoded; characters unrepresentable in the target encoding must be translated first.

### Line-break rule JSON

Rule files use the [runtime format](../runtime/kinsoku.json) (`version: 1` with `no_line_start` and `no_line_end` character sets):

- The two sets must be disjoint and must not contain `NUL` or characters unrepresentable in the target encoding.
- Rule counts are not limited by the original EXE's built-in table capacity.

## Editable scope and safety limits

| Category | Rules and limits |
| --- | --- |
| Verified confirmation prompts | Supports translations longer than the original by relocating strings and updating references; game dialogs do not auto-reflow, so verify line breaks in-game |
| APINI window title, scene table, fixed fields | Displays available byte limits; oversized text fails with an error instead of truncating. External `RsInit.cfg` or `RsInit.dll` may override embedded titles |
| Other code-referenced strings | Edited within verified safe capacity; format placeholders must be preserved. Resource keys, file paths, and control strings are not treated as translatable text |
| Image menus and out-of-scope items | Image-based menus belong to image assets; generic Windows resource editing, unpacking obfuscated/packed EXEs, signed binaries, and unsupported code layouts are out of scope |

- Generated EXEs can be reopened for further editing.
- Analysis never executes the game or loads target DLLs; the source file is re-verified before writing, and failed saves leave any existing output untouched.

## Statically verified samples and boundaries

Recognition relies on PE structures, x86 instructions, and data layouts rather than game names or hardcoded addresses. Statically verified samples include:

| Sample | SHA-256 | Notes |
| --- | --- | --- |
| SevenBridge `SBridge.gbk.exe` | `ca0b635abe9861652182df0ed2ccc6854b580b1c8b41aa8ccf4368390944b74d` | No standard menu/string resources; font charset is GBK, while embedded stock prompts remain CP932 |
| Kagerou `kagerou.exe` | `f02998fae350945f4de4dc7eab47997e1e2d9b8aa43d49740a80aad893dcde9b` | No standard menu/string resources; contains an APINI title and 12 scene captions |

Both samples use images for menus, which must be translated separately. Automated tests and static checks do not constitute complete localization or replace real playthrough testing on native Windows.
