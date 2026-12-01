# 项目工作约定

[中文](AGENTS.zh.md) | [English](AGENTS.en.md) | [Русский](AGENTS.ru.md) | [日本語](AGENTS.ja.md)

[文档目录](docs/README.zh.md) · [主说明](README.zh.md)

## 仓库结构与职责边界

| 路径 | 职责 |
| --- | --- |
| `include/`、`src/` | 公共核心库 `liarsofttool_core`（归档、GSC/TSC、编码、图像、音频、资源预览、PE/禁则/EXE 编辑）、CLI 与 GTK4/libadwaita GUI |
| `runtime/` | 实验性 32 位 Windows 加载器与可选 DLL（散装资源覆盖、UTF-8、禁则），默认不构建 |
| `po/` | GUI 四语翻译目录（`zh_CN.po`、`ru.po`、`ja.po`） |
| `tests/`、`runtime/tests/` | 单元测试、I/O 故障注入、CLI/GUI 回归与打包规则测试 |
| `tools/` | Windows 运行库打包与单文件封装脚本 |
| `docs/` | 构建指南、指令/接口参考、规划与逆向审计文档 |

- 本仓库负责资源转换与预览、GSC/TSC 处理、实验性 EXE 编辑及实验性 RScript Runtime；Ren'Py 工程生成与运行属于独立仓库 `rscript2renpy`。

## 修改与安全原则

- **开工前检查**：先查看 `git status` 并保留已有修改；阅读相关 `README`、`CMakeLists.txt` 及受影响模块。
- **单一核心路径**：CLI、Linux/Windows GUI 与 `runtime/` 复用 `liarsofttool_core` 公共实现，不维护重复转换或解析路径。
- **实证优先**：未知格式、opcode、像素算法、PE 结构与引擎行为必须基于原始文件、EXE 或可复现静态分析确认，不猜测。
- **数据与原件保护**：原始游戏文件只读，转换与测试仅操作副本或临时目录；保留边界检查、严格编码报错、警告及文件级安全写入，简化代码不得削弱数据保护。
- **界面国际化同步**：新增或修改 GUI 可见字符串时，同步更新 `po/` 下的翻译文件并通过翻译完整性测试。
- **分支与仓库清洁**：不删除或提交私有素材、生成产物或个人配置；各分支文档只描述当前分支实际提供的功能，不因同步文档顺带合并功能代码。

## 文档规范

- **职责分离**：`README` 面向使用者，构建与打包集中于[构建指南](docs/BUILDING.zh.md)，开发协议与原程序依据放在 `docs/` 或 `runtime/` 技术参考。
- **帮助单一来源**：CLI 参数、支持格式与转换示例仅维护在程序内帮助，文档引导查看 `liarsofttool -h`。
- **四语同步**：自写文档分别维护 `.zh.md`、`.en.md`、`.ru.md`、`.ja.md`，保持章节结构与事实一致；无后缀 `.md` 仅作语言导航。
- **内容克制**：使用可替换路径，不依赖维护者本机配置；不写任务流水账、聊天决定、提交历史或过时的数量统计，保留当前行为、实用限制与可复现依据。
- **来源与链接**：保留原始许可证、版权、素材来源及必要未知项；删除或重命名文档时同步清理全部引用。

## 验证与报告

配置方式见[构建指南](docs/BUILDING.zh.md)。常规验证在仓库根目录执行：

```bash
cmake --build build -j2
ctest --test-dir build --output-on-failure
git diff --check
```

- **复用构建目录**：先确认 `CMakeCache.txt` 中的源码路径与生成器，不原地篡改已有工具链。
- **按影响范围验证**：
  - 公共转换改动：验证 CLI 与可用 GUI；修改 `po/` 或 GUI 文案时运行 `gui_translations` 测试。
  - `runtime/` 改动：通过 `-DBUILD_RUNTIME=ON` 或独立 `runtime/` 配置运行运行时测试。
  - 跨平台改动：在条件允许时验证 Windows 构建及可用 Wine 回归。
  - 输出格式改动：若本地存在下游 `rscript2renpy`，检查其读取、生成与 lint；不可用时明确说明未验证。
  - 纯文档改动：核对相对路径链接、锚点、代码块闭合、四语结构、实际 `liarsofttool -h` 与 `git diff --check`，无需重建程序或运行游戏。
- **诚实分层报告**：分别报告自动化测试、静态分析与实机验证结果，不互相替代；不重新下载发布包作校验。

## Git 与权限

- 提交时按独立已验证任务拆分，仅包含相关文件。
- 推送、打 tag、发布与变更版本号须有明确用户请求；需触发 CI 的开发分支可使用 `codex/<topic>` 命名（见 [.github/workflows/ci.yml](.github/workflows/ci.yml)）。
- 未经明确授权，不执行未知 EXE、不执行管理员操作、不进行全局安装、不绕过文件权限。
