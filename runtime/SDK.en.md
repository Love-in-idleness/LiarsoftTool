# DLL development guide

[中文](SDK.zh.md) | [English](SDK.en.md) | [Русский](SDK.ru.md) | [日本語](SDK.ja.md)

[Usage guide](README.en.md) · [Engine audit](ENGINE_AUDIT.en.md) · [Documentation index](../docs/README.en.md)

Defines the minimal C ABI extension interface for RScript Runtime. It is an entry point for add-on DLLs, not a general-purpose game engine SDK.

- Public header: [rscript_plugin.h](include/rscript_plugin.h)
- Minimal complete example: [log_plugin.cpp](examples/log_plugin.cpp)

## Export and descriptor

Build shared libraries with the same **32-bit Windows** toolchain as the host and game, exporting the unmangled symbol `RScriptPlugin_GetDescriptor` (using `RSCRIPT_EXPORT` and `extern "C"` in C++):

```c
RSCRIPT_EXPORT const RScriptPluginDescriptor* RSCRIPT_CALL
RScriptPlugin_GetDescriptor(uint32_t host_abi);
```

- Current ABI is `RSCRIPT_PLUGIN_ABI == 1`; return `NULL` if `host_abi` is unsupported.
- The returned `RScriptPluginDescriptor` and its `id` and `name` strings must remain valid for the lifetime of the process.

### Descriptor fields

| Field | Requirement |
| --- | --- |
| `size` | Set to `sizeof(RScriptPluginDescriptor)` |
| `abi_version` | Set to `RSCRIPT_PLUGIN_ABI` (`1`) |
| `id` | Globally unique, non-empty UTF-8 identifier; duplicates block launch |
| `name` | Non-empty UTF-8 display name |
| `features` | Set to `0` for ordinary extensions; built-in bits (`ENGINE`, `RESOURCES`, `UNICODE`) cannot be duplicated |
| `initialize` | Required; return `0` on success, non-zero on failure, logging details via `context->log` |
| `shutdown` | Optional; invoked only on initialization rollback or explicit shutdown—not guaranteed on normal `ExitProcess` |

### Initialization order

The host initializes plugins in fixed order: `ENGINE` (file hooks) → `RESOURCES` → `UNICODE` → additional extensions (in launcher selection order; no general dependency solver). Duplicate IDs, conflicting built-in feature bits, or ABI mismatches abort launch.

## Host context (`RScriptHostContext`)

`initialize(context)` should validate `context->abi_version` and check that `context->size` covers all fields it reads (**do not** require exact size equality so later ABI-compatible trailing fields remain accepted).

| Field | Encoding / Notes |
| --- | --- |
| `game_module`, `host_module` | Module handles for the game and runtime host |
| `game_exe`, `override_root` | Borrowed UTF-16 paths; copy if needed after `initialize` returns |
| `enabled_features` | Bitmask of active built-in features |
| `log(level, message)` | UTF-8 logging callback (`RSCRIPT_LOG_INFO`, `WARNING`, `ERROR`) |
| `set_engine_api`, `get_engine_api` | **Private internal bridge** for built-in modules only; third-party plugins must not depend on it |
| `kinsoku_json` | Optional validated UTF-8 JSON appended to ABI 1 (`NULL` when not loaded; format in [kinsoku.json](kinsoku.json)). Guard access with `context->size >= offsetof(RScriptHostContext, kinsoku_json) + sizeof(context->kinsoku_json)` and copy if retained |

All strings and paths passed in the context are borrowed for the duration of the call; never retain raw pointers past initialization.

## Lifecycle, ABI, and safety rules

- **Timing**: `initialize` runs before the game's entry point. Keep `DllMain` minimal—do not install complex hooks, wait on threads, or load resources there. Note that `DllMain` runs before ABI checks, so ABI validation is not a security sandbox.
- **Rollback**: A failing plugin must undo its own partial changes before returning non-zero. The host then calls `shutdown()` in reverse order on previously initialized plugins. Never rely on `shutdown()` to persist essential data.
- **No runtime unloading**: Modules are not guaranteed to be unmapped after shutdown. Future toggleable extensions (such as a Wiki overlay) should manage on/off state internally rather than relying on unloading the DLL.
- **Cross-module isolation**: Use the C ABI and `RSCRIPT_CALL` exclusively. Never pass STL objects, propagate C++ exceptions, or transfer memory ownership across DLL boundaries; catch all internal exceptions inside callbacks.
- **Hook coordination**: Extensions installing custom hooks must verify the target build first and coordinate conflicts with other DLLs.

## Building and testing checklist

- `runtime/CMakeLists.txt` already provides the `RScriptLogExample` target. Standalone plugins only need `rscript_plugin.h` and a 32-bit DLL build—no need to link the full converter core.
- Register via **Add DLL...** in the launcher and check it to enable (log paths are listed in the [usage guide](README.en.md#user-data-and-log-paths)).
- Recommended test cases: ABI mismatch, initialization failure and rollback, duplicate ID, standalone loading, and combined loading with built-in modules.
- Only the plugin entry point and logging example are currently shipped; Wiki features, plugin downloads, and hot-reloading are not implemented.
