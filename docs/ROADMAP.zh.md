# 开发规划与实验分支

[中文](ROADMAP.zh.md) | [English](ROADMAP.en.md) | [Русский](ROADMAP.ru.md) | [日本語](ROADMAP.ja.md)

[返回文档目录](README.zh.md) · [主说明](../README.zh.md)

## 主分支当前重点

LiarsoftTool 主程序负责资源转换、GTK4/libadwaita 图形界面以及免解包资源浏览与预览（具体用法见[主说明](../README.zh.md)）。后续重点包括：

- 持续完善更多 CodeX RScript 引擎变体的格式兼容性与边界校验；
- 改善跨平台使用体验；
- 为外部编辑器与工具提供稳定、机器可读的公共接口（如 [TSC 检查与文档接口](TSC_DIAGNOSTICS.zh.md)）。

## 实验性组件与分支

| 组件 / 分支 | 位置 | 说明 |
| --- | --- | --- |
| [RScript Runtime](../runtime/README.zh.md) | 主分支（默认不构建） | Windows 加载器与可选 DLL，提供散装资源覆盖与 UTF-8 适配 |
| [EXE 编辑](EXE_EDITOR.zh.md) | 主分支（默认关闭） | 已验证 PE32/x86 游戏的字体字符集、内嵌文字与行首尾禁则编辑 |
| `codex/tsc-vscode` | 实验分支 | [VS Code 插件与图形化 TSC 创作](https://github.com/Love-in-idleness/LiarsoftTool/blob/codex/tsc-vscode/tsc-vscode/README.zh.md)：高亮、检查、编译与剧情编辑，适配 SevenBridge 与 Forest 配置 |

实验分支尚未合入主程序，不保证与主分支的全部功能和资源格式保持同步；使用前请阅读对应分支说明，并以目标游戏实机测试为准。

## 范围边界与长期方向

- 持续演进基于语义的 TSC 创作与资源管理能力。
- 完整引擎模拟、通用游戏运行器不在 LiarsoftTool 编辑器或转换器的目标范围内。
- 原生 Ren'Py 生成后端（`--pure-renpy`）由独立的 [rscript2renpy 规划](https://github.com/Love-in-idleness/rscript2renpy/blob/main/docs/ROADMAP.zh.md)维护，尚未实现。
