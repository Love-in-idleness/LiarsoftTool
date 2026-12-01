# 文档目录

[中文](README.zh.md) | [English](README.en.md) | [Русский](README.ru.md) | [日本語](README.ja.md)

[返回主说明](../README.zh.md)

## 使用指南

| 文档 | 内容 |
| --- | --- |
| [项目说明与快速开始](../README.zh.md) | 功能概览、安装、编码规则与图形界面用法；CLI 参数见 `liarsofttool -h` |
| [TSC 指令参考](GSC_OPCODE_REFERENCE.zh.md) | TSC 命令、opcode 映射、VM 指令族与元数据行说明 |
| [EXE 编辑（实验性）](EXE_EDITOR.zh.md) | PE32/x86 游戏字体字符集、内嵌文字与禁则的编辑流程及安全边界 |
| [RScript Runtime](../runtime/README.zh.md) | 实验性 Windows 加载器、散装资源覆盖、UTF-8 适配与独立构建 |

## 构建、规划与协作

| 文档 | 内容 |
| --- | --- |
| [构建与打包指南](BUILDING.zh.md) | Linux、MSYS2 UCRT64、交叉编译、Windows 单文件发布与 CI 说明 |
| [开发规划与实验分支](ROADMAP.zh.md) | 当前范围、实验分支与长期目标 |
| [项目工作约定](../AGENTS.zh.md) | 修改边界、文档规范与开发验证流程 |

## 开发者接口参考

| 文档 | 内容 |
| --- | --- |
| [TSC 检查与文档接口](TSC_DIAGNOSTICS.zh.md) | `--check-tsc --diagnostics=json` 与 `--inspect-tsc` 机器可读协议及 C++ 入口 |
| [运行时 DLL 开发说明](../runtime/SDK.zh.md) | RScript Runtime 的 C ABI 导出、上下文结构、生命周期与安全约束 |
| [运行时逆向依据](../runtime/ENGINE_AUDIT.zh.md) | 文件导入、GDI 字形路径、Unicode 映射与禁则桥接的原程序分析 |

## 引擎与格式逆向审计

以下文档记录具体样本与引擎版本的静态分析依据，日常使用无需阅读；所列地址与结论仅适用于文中标明的构建。

| 文档 | 覆盖范围 |
| --- | --- |
| [音频封装审计](AUDIO_PROCESSING_AUDIT.zh.md) | WAV/OGG 容器提取与重建规则，CannonBall ACM 路径依据 |
| [RsComp.dll 与媒体指令](RSCOMP_MEDIA_AUDIT.zh.md) | 两版 `RsComp.dll` 的媒体命令布局分析及 MP3 试听资源核查 |
| [CannonBall 引擎审计](CANNONBALL_ENGINE_AUDIT.zh.md) | LIM、XFL/LWG 排序与边界、Windows 编码 API 及尚未覆盖的功能边界 |
| [Evermaiden 引擎审计](EVERMAIDEN_ENGINE_AUDIT.zh.md) | Vorbis mode 3 WAV、优化禁则表、字体参数形状与官方程序 GSC 尾表核对 |
| [Khime / Albatross 引擎审计](KHIME_ALBATROSS_ENGINE_AUDIT.zh.md) | 字体调用形状、LIM/WCG 通道分派、归档与音频核对 |
| [Jeanne / Kagerou 引擎审计](JEANNE_KAGEROU_ENGINE_AUDIT.zh.md) | `CreateFontA` 变体、含特殊字符的 LWG 名称 XML 转义与媒体路径 |
| [CNMI 体验版审计](CNMI_TRIAL_ENGINE_AUDIT.zh.md) | 空 LWG 条目保留规则与 LWG 数据区长度字段核对 |

## 许可证

- [GPLv3 主许可证](../COPYING)
- [音频依赖许可证（Ogg / Vorbis）](THIRD_PARTY_AUDIO_LICENSES.md)
- [uchardet 许可证](THIRD_PARTY_UCHARDET_LICENSES.md)
- [HDE32 许可证](../third_party/hde32/LICENSE.txt)
