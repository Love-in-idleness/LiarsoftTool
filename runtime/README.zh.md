# RScript Runtime（实验性）

[中文](README.zh.md) | [English](README.en.md) | [Русский](README.ru.md) | [日本語](README.ja.md)

[文档目录](../docs/README.zh.md) · [DLL 开发说明](SDK.zh.md) · [逆向依据](ENGINE_AUDIT.zh.md)

面向 32 位 Windows CodeX RScript 游戏的实验性 DLL 扩展，用于在不改写磁盘 EXE、不替换官方 `RsComp.dll`、也不重写游戏引擎的前提下，直接以散装资源和 UTF-8 脚本运行原游戏。

- 不使用游戏名、EXE 哈希白名单或固定内存地址，按 PE 导入接口与共享机器码结构识别目标。
- `Forest`、`SevenBridge` 仅作回归样本，不是准入名单。

## 组件一览

将构建生成的 `RScriptLauncher.exe`、`RScriptHost.dll`、`kinsoku.json` 与所需功能 DLL 放在同一目录即可，无需放入游戏目录。

| 文件 | 作用 | 依赖与说明 |
| --- | --- | --- |
| `RScriptLauncher.exe` | 图形/命令行启动器与启动前检查工具 | 负责选择游戏、覆盖目录、DLL 及执行 `--check` |
| `RScriptHost.dll` | 插件宿主 | 由加载器按需加载，不单独勾选 |
| `RScriptFiles.dll` | 按导入名接入游戏的同步文件读取 | Resources 与 Unicode 的前置依赖 |
| `RScriptResources.dll` | 优先加载散装覆盖资源与当前格式 TSC | 勾选时自动勾选 Files |
| `RScriptUnicode.dll` | 在 UTF-8 覆盖脚本中显示 CP932 之外的文字并接入禁则 | 勾选时自动勾选 Files |

- 取消勾选 `RScriptFiles.dll` 会同时取消 `RScriptResources.dll` 和 `RScriptUnicode.dll`；全部取消时直接启动原游戏，不注入任何 DLL。所有开关在下次启动游戏时生效。
- 可通过 **Add DLL...** 添加第三方扩展（默认关闭，接入方式见 [DLL 开发说明](SDK.zh.md)）。请**仅加载可信 DLL**：加载器不提供沙箱，DLL 可读写整个游戏进程。
- 当前未附带 Wiki DLL，也不支持运行中动态卸载 DLL。请务必使用同一次构建生成的完整文件组，勿与早期 Forest 专用 DLL 混用。

## 快速开始

> [!IMPORTANT]
> 请先在游戏副本上测试。尽管扩展本身不修改游戏原始资源，原游戏仍可能写入存档或配置。

1. 打开 `RScriptLauncher.exe`，在 **Game executable** 选择目标游戏 EXE。
2. 在 **Override resources** 选择覆盖资源目录（留空则使用游戏目录）。
3. 勾选所需 DLL，点击 **Check compatibility** 执行启动前检查，通过后再点击 **Start game**。

## 启动前检查

点击 **Check compatibility**（或命令行执行 `RScriptLauncher --check`，完整参数见 `RScriptLauncher --help`）可在后台只读分析游戏、DLL 与覆盖脚本：

- 检查过程不启动游戏、不加载扩展 DLL、不创建或修改字形字典，并支持 **Cancel check** 随时取消。
- 修改游戏路径、覆盖目录或 DLL 选择后，原检查结果自动失效。
- 每个脚本独立报告诊断，单个损坏文件不会掩盖其余脚本的问题；字形统计会区分原游戏保留位、历史映射、本次新增映射与剩余容量（可无损用 CP932 表示的字符不占新增映射）。

| 状态 | 含义 | 是否阻止启动 |
| --- | --- | --- |
| **ERROR** | 确定错误，需修复 | 是（CLI 返回非零） |
| **PENDING** | 静态分析无法完全确认，交由 DLL 初始化时验证 | 否（仅含此项时 CLI 返回 0） |
| **INCOMPLETE** / **CANCELLED** | 检查未完成或被取消，不代表通过 | CLI 返回非零 |

- 命令行 `--check` 不可与 `--wait` 同用；日常正常启动只执行轻量检查，不重新编译全部脚本。
- 未构建内置游戏模块的独立版本仅提供基础检查。静态检查无法覆盖所有字体字形、运行期实际导入地址或其他 DLL 的钩子冲突，仍需实机验证。

## 散装资源覆盖规则

覆盖目录沿用原游戏相对路径（如 `scr/2100.tsc`、`grpe/9001.webp`、`voice/0001.ogg`、`grps/tbox01/.meta.xml`），无需复制整套原游戏。资源按需在内存中转换，不改写原始文件。

| 资源类型 | 同名优先级（高 → 低） |
| --- | --- |
| 音频 | `ogg > wav` |
| 脚本 | `tsc > gsc` |
| 图片 | `webp > png > lim > wcg` |
| 图片组件 | 含 `.meta.xml` 的组件目录 `> lwg` |

- `.meta.xml` 必须与其引用的组件图片一同保留，用于确定位置、尺寸与条目名称。
- 仅当覆盖文件不存在时才回退到原游戏路径；已选中的覆盖文件若损坏或缺失必要数据，会直接报错，不会静默回退到低优先级文件。
- 覆盖 `TSC` 须由当前版本 LiarsoftTool 导出并以 UTF-8 保存，保留生成的标签与元数据（不支持官方编译器的 `#include`、宏等高层语法）。
- `TSC` 保留自身容器格式，能找到原散装或 XFL 中的同名 `GSC` 时会核对头格式，不一致则报错；新增场景找不到参考时不会猜测目标格式。

## UTF-8 与行首尾禁则

使用 UTF-8 译文时，需同时启用 **Files**、**Resources** 与 **Unicode**（仅启用 Resources 时，TSC 文本仍须可由 CP932 表示；原版 GSC 始终按 CP932 处理）。

### 字符范围与字形映射

- 支持基本多文种平面（BMP）内的常用中、日、俄文等字符；不支持 emoji 等补充平面字符，也不提供所有复杂文字排版。
- 原 CP932 之外的不同字符最多占用 **1880** 个字形映射位（需扣除原游戏已占用部分）；运行环境仍需安装包含对应字形的字体。
- 保留位遵循覆盖优先级：覆盖目录中已被同名 TSC 替代的散装 GSC 不再占用原文保留位；原游戏脚本、EXE 静态数据与历史字典的保留位继续保留，不会通过回收旧字形来扩容。

### 行首与行末禁则（`kinsoku.json`）

- 启用 Unicode 时，启动器读取同目录的 [kinsoku.json](kinsoku.json)，或通过命令行 `--kinsoku "自定义规则.json"` 指定（显式指定时始终校验；未启用 Unicode 且未指定该参数时不要求存在）。
- `no_line_start` 为行首禁则字符（如 `。）」`），`no_line_end` 为行末禁则字符（如 `（「`）；随附文件已包含常用中日标点、小假名、ASCII 标点与方向引号。
- 校验要求：合法 UTF-8、最大 64 KiB、仅限 BMP 字符、两组集合不可相交；文件缺失或无效将阻止启动。
- 禁则直接接入原引擎换行分类器，不会向剧情文本插入硬换行，也不构成完整的 Unicode UAX #14 实现。

### 用户数据与日志路径

日志与字形字典均写入用户本地目录，绝不写进原游戏目录：

| 产物 | 路径 | 说明 |
| --- | --- | --- |
| 字形字典 | `%LOCALAPPDATA%\LiarsoftTool\RScriptRuntime\<key>\glyphs.bin` | 保留旧存档或历史记录时切勿删除；迁移存档须一并备份并保持游戏与覆盖目录路径不变。更改路径或 EXE 内容会启用新字典；同一字典不可由多个游戏实例并发使用；旧试验版字典不自动迁移 |
| 运行日志 | `%LOCALAPPDATA%\LiarsoftTool\RScriptRuntime\host-<pid>.log` | 记录宿主与扩展 DLL 的初始化和运行期错误详情 |

## 兼容范围与限制

- **已接入路径**：PE 普通导入表中的 `CreateFileA`、`ReadFile`、`SetFilePointer`、`GetFileSize`、`CloseHandle`；ANSI GDI 字形/文本/测量接口及仅限游戏模块内的 CP932 识别（不改 Windows 系统区域设置）；共享禁则分类器的完整比较组（32 位桥接要求处理器支持 SSE）。
- **明确限制**：缺失必要导入、导入表损坏、已有钩子冲突或未识别禁则分类器时会拒绝启用并报错。当前不接管延迟导入、动态查找的函数、其他 DLL 自身的文件读取、文件枚举、内存映射、异步 I/O 及 MCI 视频播放。
- 即使 DLL 初始化成功，也不代表全部场景、存档、字体或插件组合完全兼容。

## 构建与验证

可在仓库根目录独立构建运行库（无需 GTK 或 `libcurl`），需要 **CMake 3.16+**、32 位 Windows MinGW 工具链，以及同一目标架构与运行时的静态 WebP、Vorbis/Ogg 和 `uchardet` 库：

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

- 构建产物位于 `build/runtime-win32/`，其中额外示例插件为 `RScriptLogExample.dll`；切勿混用 Linux 与 Windows 库或不同运行时。
- 只有 Windows 构建会生成加载器与功能 DLL；在主工程配置时加 `-DBUILD_RUNTIME=ON` 可启用公共资源与 Unicode 单元测试。
- Windows 端完整测试另需 Python 3 与 Vorbis 编码库；交叉编译测试可通过 `-DRSCRIPT_WINE=...` 指定 Wine。
- 自动化测试、Wine 检查与原生 Windows 完整游玩是不同层级的验证；请自行合法取得游戏文件。

许可与第三方组件声明见[主说明](../README.zh.md#许可与致谢)，静态链接的 `uchardet` 许可见[原文](../docs/THIRD_PARTY_UCHARDET_LICENSES.md)。
