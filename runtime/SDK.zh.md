# DLL 开发说明

[中文](SDK.zh.md) | [English](SDK.en.md) | [Русский](SDK.ru.md) | [日本語](SDK.ja.md)

[使用说明](README.zh.md) · [逆向依据](ENGINE_AUDIT.zh.md) · [文档目录](../docs/README.zh.md)

本文定义 RScript Runtime 的最小 C ABI 扩展接口，用于编写附加 DLL，不构成通用游戏引擎 SDK。

- 公开头文件：[rscript_plugin.h](include/rscript_plugin.h)
- 最小完整示例：[log_plugin.cpp](examples/log_plugin.cpp)

## 导出函数与描述符

须使用与宿主和目标游戏一致的 **32 位 Windows** 工具链构建共享库，并导出无名字修饰的符号 `RScriptPlugin_GetDescriptor`（按头文件添加 `RSCRIPT_EXPORT`，C++ 中包在 `extern "C"` 内）：

```c
RSCRIPT_EXPORT const RScriptPluginDescriptor* RSCRIPT_CALL
RScriptPlugin_GetDescriptor(uint32_t host_abi);
```

- 当前 ABI 为 `RSCRIPT_PLUGIN_ABI == 1`；若不支持宿主传入的 `host_abi`，返回 `NULL`。
- 返回的 `RScriptPluginDescriptor` 及其 `id`、`name` 字符串必须在整个进程存续期间保持有效。

### 描述符字段约定

| 字段 | 要求 |
| --- | --- |
| `size` | 填 `sizeof(RScriptPluginDescriptor)` |
| `abi_version` | 填 `RSCRIPT_PLUGIN_ABI`（`1`） |
| `id` | 全局唯一的非空 UTF-8 标识；重复 ID 会阻止启动 |
| `name` | 非空 UTF-8 显示名 |
| `features` | 普通扩展填 `0`；内置位（`ENGINE` / `RESOURCES` / `UNICODE`）不可重复占用 |
| `initialize` | 必填；返回 `0` 表示成功，非零表示失败，错误详情经 `context->log` 输出 |
| `shutdown` | 可选；仅用于初始化回滚或显式关闭，正常 `ExitProcess` 不保证调用 |

### 初始化顺序

宿主按固定顺序初始化：`ENGINE`（文件接入）→ `RESOURCES` → `UNICODE` → 其他扩展（按用户在启动器中选择的顺序执行，不提供通用依赖解析）。重复 ID、内置功能位冲突或 ABI 不兼容都会阻止本次启动。

## 宿主上下文（`RScriptHostContext`）

`initialize(context)` 应先校验 `context->abi_version` 以及所需字段对应的最小 `context->size`（**不要**要求 `size` 精确相等，以便兼容同一 ABI 后续追加的字段）。

| 字段 | 编码 / 说明 |
| --- | --- |
| `game_module` / `host_module` | 游戏主模块与宿主模块句柄 |
| `game_exe` / `override_root` | 借用的 UTF-16 路径；需要在初始化后使用时自行复制 |
| `enabled_features` | 本次启用的内置功能位掩码 |
| `log(level, message)` | UTF-8 日志回调（`RSCRIPT_LOG_INFO` / `WARNING` / `ERROR`） |
| `set_engine_api` / `get_engine_api` | **私有内部桥接**，仅供内置模块使用，第三方扩展不要依赖 |
| `kinsoku_json` | ABI 1 末尾追加的可选 UTF-8 JSON（已通过宿主校验，未加载时为 `NULL`，格式见 [kinsoku.json](kinsoku.json)）；读取前须检查 `context->size >= offsetof(RScriptHostContext, kinsoku_json) + sizeof(context->kinsoku_json)`，如需保留请自行复制 |

所有传入的路径与字符串指针均为调用期借用数据，切勿在初始化返回后继续持有原指针。

## 生命周期、ABI 与安全约束

- **执行时机**：`initialize` 在游戏入口点运行前调用。`DllMain` 应保持极简，不可安装复杂钩子、等待线程或加载资源；注意 `DllMain` 执行早于 ABI 检查，因此 ABI 检查不是安全沙箱。
- **失败回滚**：初始化失败的 DLL 应先撤销自身已做的修改再返回非零错误码；宿主随后会逆序调用已成功初始化插件的 `shutdown()`。切勿依赖 `shutdown()` 持久化关键数据。
- **不支持热卸载**：关闭后不保证 DLL 从进程地址空间解除映射。未来若实现 Wiki 等带开关的扩展，应在插件内管理开关状态，而不是依赖卸载 DLL。
- **跨模块隔离**：全程使用 C ABI 与 `RSCRIPT_CALL`，不得跨 DLL 传递 STL 对象、抛出 C++ 异常或要求另一模块释放内存；所有回调必须捕获内部异常。
- **钩子协调**：自行安装钩子的插件必须先核对目标版本，并自行处理与其他 DLL 的冲突。

## 构建与测试清单

- 本目录 CMake 已内置 `RScriptLogExample` 示例目标；独立插件只需包含 `rscript_plugin.h` 并编译为 32 位 DLL，无需链接整个转换核心。
- 在启动器中通过 **Add DLL...** 添加并勾选即可测试（日志路径见[使用说明](README.zh.md#用户数据与日志路径)）。
- 建议测试矩阵：ABI 不匹配、初始化失败与回滚、重复 ID、单独加载，以及与内置模块组合加载。
- 当前仅提供扩展入口与日志示例，未内置 Wiki、插件下载或热更新功能。
