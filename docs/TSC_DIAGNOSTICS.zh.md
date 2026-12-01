# TSC 检查与文档接口

[中文](TSC_DIAGNOSTICS.zh.md) | [English](TSC_DIAGNOSTICS.en.md) | [Русский](TSC_DIAGNOSTICS.ru.md) | [日本語](TSC_DIAGNOSTICS.ja.md)

[返回文档目录](README.zh.md) · [TSC 指令参考](GSC_OPCODE_REFERENCE.zh.md)

面向编辑器与周边工具开发者，提供与主程序编译器一致的语法、编码检查及结构化解析接口。外部工具不应另行实现 TSC 解析器或编译器。日常命令行参数见 `liarsofttool -h`。

## 语法与编码检查（`--check-tsc`）

`--check-tsc` 直接调用内置 TSC 编译器在内存中校验输入，不生成 `.gsc` 文件：

- 支持一次检查多个文件；每个文件当前报告首个错误。
- 必须通过 `-e` 指定具体目标编码（不接受 `auto`），且不可与输出路径、常规转换或更新检查选项同用。
- **退出码**：全部通过返回 `0`，存在诊断错误或参数调用错误返回 `1`。参数调用错误写入标准错误，不保证输出 JSON。

### JSON 诊断格式（`--diagnostics=json`）

将诊断结果写入标准输出（无错误时 `diagnostics` 为空数组）：

```json
{"diagnostics":[{"file":"scene.tsc","severity":"error","message":"line 3: unknown command: missing","line":3,"column":null}]}
```

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `file` | `string` | 输入文件路径 |
| `severity` | `string` | 严重级别（如 `"error"`） |
| `message` | `string` | 完整诊断消息 |
| `line` | `number \| null` | 从 1 开始的行号；文件级错误或无法定位时为 `null` |
| `column` | `null` | 当前不报告精确列号，编辑器应标记整行 |

### C++ 接口

调用 [include/gsc_decompiler.h](../include/gsc_decompiler.h) 中的 `liarsoft::checkTsc(text, encoding)`，返回 `std::vector<TscDiagnostic>`（`line == 0` 表示文件级诊断）。

## 图形编辑器文档接口（`--inspect-tsc`）

`--inspect-tsc` 接收单个文件路径，或使用 `-` 从标准输入读取 UTF-8 文本，固定输出 JSON（协议 `version: 1`）：

- 复用编译器语法检查，不限制目标编码，也不写入 `.gsc`。
- **退出码**：成功返回 `0`，出错返回 `1`。
- 存在语法错误时可能仅返回部分行记录，调用方必须保留原文并禁用图形化修改。
- 旧版本工具不提供该协议，编辑器应提示升级而非自行解析。

### 顶层与行结构

| 层级 | 字段 | 说明 |
| --- | --- | --- |
| 顶层对象 | `version` | 协议版本，固定为 `1` |
| 顶层对象 | `byteFormat` / `schema` | 检测到的字节格式与指令布局 |
| 顶层对象 | `lines` | 按源码顺序排列的解析行数组 |
| 顶层对象 | `diagnostics` | 语法诊断数组 |
| 行对象（`lines[]`） | `kind`、`line`、`start`、`end`、`opcode`、`tokens` | 整行范围含原始换行；语义未知的已知布局仍保留 `opcode` |
| 记号对象（`tokens[]`） | `value`、`quoted`、`role`、`start`、`end` | `value` 为解码后的值；`role` 区分命令、标签、目标引用、字符串、表达式与数值 |

### 偏移量约定

所有 `start` / `end` 均为**从零开始、左闭右开的 UTF-8 字节偏移**（包含字符串引号），**不是** UTF-16 代码单元或列号。

### C++ 接口

调用 [include/gsc_decompiler.h](../include/gsc_decompiler.h) 中的 `liarsoft::inspectTsc(text)`，返回 `TscDocument`。
