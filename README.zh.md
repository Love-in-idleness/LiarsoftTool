# LiarsoftTool

[中文](README.zh.md) | [English](README.en.md) | [Русский](README.ru.md) | [日本語](README.ja.md)

![LiarsoftTool](image.png)

面向 CodeX RScript 引擎的游戏资源工具，适用于 Liar-soft、raiL-soft 等作品；具体兼容范围因游戏与引擎版本而异。

需要生成 Ren'Py 工程时，请使用独立项目 [rscript2renpy](https://github.com/Love-in-idleness/rscript2renpy)。

## 功能概览

| 模块 | 说明 | 状态 |
| --- | --- | --- |
| 归档与媒体转换 | 封包/解包 `XFL`、`LWG`，转换 `WCG`、`LIM`、`WAV`/`OGG` 及 CodeX `BMP` | 常规功能 |
| 脚本提取与回写 | `GSC ↔ TSC`（默认）与 `GSC ↔ TXT` 对话提取/注入 | `TSC` 为实验性 |
| 资源浏览与预览 | 免解包浏览文件夹、归档与嵌套归档，预览图片、音频、文本、只读 TSC 与十六进制 | 常规功能 |
| [EXE 编辑](docs/EXE_EDITOR.zh.md) | 修改已验证的字体字符集、内嵌文字与行首尾禁则，另存为独立 EXE | 实验性（默认关闭） |
| [RScript Runtime](runtime/README.zh.md) | Windows 加载器与可选 DLL，支持散装资源覆盖与 UTF-8 适配 | 实验性（默认不构建） |

## 安装与环境要求

从 [Releases](https://github.com/Love-in-idleness/LiarsoftTool/releases) 下载对应平台的程序。GUI 与 CLI 分开发布：

- **Windows**：压缩单文件 EXE。GUI 已内置所需的媒体运行库。
- **Linux**：独立二进制文件，下载后需赋予执行权限。GUI 需 **GTK4 4.10+** 与 **libadwaita 1.5+**；音频预览另需 GTK 媒体后端及 GStreamer Ogg/Vorbis 插件。

需要从源码编译时，见[构建与打包指南](docs/BUILDING.zh.md)。

## 快速开始

> [!IMPORTANT]
> 操作前请始终备份并处理游戏副本。默认输出位于输入文件同级目录，重建时可能覆盖同名文件。

### 图形界面（GUI）

1. 在 **转换任务** 中添加文件或文件夹，或直接拖入窗口。
2. 在页面右侧检查编码、输出位置，以及按需开启的递归、仅封包或仅解包选项。
3. 点击开始转换；若出现警告或失败，可一键复制完整错误详情。

### 命令行（CLI）

所有命令行参数、支持格式与转换示例均以软件内帮助为准：

```bash
liarsofttool -h
```

## 编码规则

- **默认自动检测**：资源编码默认 `auto`，自动检测输入 GSC 的编码；短文本或混合编码可能误判，必要时请手动指定。
- **常见编码**：日文原版通常为 `CP932`，中文补丁通常为 `GBK`。
- **必须显式指定的场景**：编译 GSC、封包目录以及执行编码检查时不能使用 `auto`，必须选择具体编码。
- **归档与旧式文本**：`auto` 不检测归档文件名及其他旧式文本，这些内容固定按 `CP932` 处理。
- **UTF-8 边界**：资源编码不提供 `UTF-8` 选项；`TSC` 等文本格式以及运行时 Unicode 模块保留 UTF-8 支持。

## 核心功能

### 资源浏览与预览

- 在 **资源浏览** 中可直接打开文件夹、`XFL`、`LWG` 及嵌套归档，无需预先解包；文件/文件夹选择框默认位于用户目录。
- 选中条目可预览图片（支持缩放与透明背景）、播放音频（支持暂停、进度与音量）、阅读文本、以只读 `TSC` 查看 `GSC`，或分页查看十六进制字节。
- 文本乱码时可切换编码；`TSC` 固定按 UTF-8 显示。
- 浏览为只读操作，不修改输入文件。**导出原始字节** 不会转换格式；如需转换归档内条目，请先导出再加入转换任务。

### 脚本编辑（TXT / TSC）

- **TXT**：适合纯对话翻译。在 `>` 后填写译文；GUI 导出时勾选 **GSC→TXT**，回写时自动匹配同目录下的同名 `.gsc`（例如 `scene.txt` 对应 `scene.gsc`）。
- **TSC**：GUI 与 CLI 的默认 GSC 导出格式，以 UTF-8 保存完整命令与文本，编译时按目标游戏编码写回。属于实验性功能，请保留原 `.gsc` 以及自动生成的标签与元数据；转换成功不代表所有引擎版本完全兼容。指令查阅见 [TSC 指令参考](docs/GSC_OPCODE_REFERENCE.zh.md)。

### 界面与设置

- 资源处理选项常驻于 **转换任务** 页面右侧，便于直接调整。
- **设置** 提供浅色 / 深色 / 跟随系统主题、界面语言（中文、英文、俄文、日文，默认跟随系统，手动切换重启后生效）、独立的 **实验性功能** 分组，以及更新检查、问题反馈与使用说明入口。
- 更新检查需手动触发，仅打开发布页面，不会自动下载或安装程序。

### 实验性功能

- **EXE 编辑**：在“设置 → 实验性功能”中开启后解锁独立页面，用于修改字体字符集、窗口标题、控制提示、场景名称与行首尾禁则。支持长译文重定位并输出独立 EXE，无法验证的条目保持只读；修改字体字符集不会更改 Windows 系统区域设置。详见 [EXE 编辑说明](docs/EXE_EDITOR.zh.md)，CLI 参数见 `liarsofttool -h`。
- **RScript Runtime**：与主程序在同一主分支维护，默认不参与构建；提供 Windows 加载器、可选 DLL、散装资源覆盖与 UTF-8 适配。详见 [RScript Runtime 指南](runtime/README.zh.md)。

## 文档与反馈

- [文档目录](docs/README.zh.md) · [构建与打包](docs/BUILDING.zh.md) · [开发规划](docs/ROADMAP.zh.md)
- 反馈问题请附：程序版本、输入类型、所选编码与完整错误详情。
- 请仅使用合法持有的资源，切勿公开上传游戏原文件。

## 许可与致谢

LiarsoftTool 采用 **GPLv3** 许可证（见 [COPYING](COPYING)）。各第三方组件保留其各自许可证：

- [RaiLTools](https://github.com/EusthEnoptEron/RaiLTools)：归档与脚本格式研究。
- [arc_unpacker](https://github.com/vn-tools/arc_unpacker)：GPLv3 图像解压代码。
- [GARbro](https://github.com/crskycode/GARbro)：WCG 编码参考。
- [stb](https://github.com/nothings/stb)：图像读写。
- [WebP](https://chromium.googlesource.com/webm/libwebp/)：无损 WebP 支持。
- [Ogg / Vorbis](https://xiph.org/vorbis/)：音频处理；[许可证原文](docs/THIRD_PARTY_AUDIO_LICENSES.md)。
- [GTK4 / libadwaita](https://www.gtk.org/)：跨平台桌面图形界面。
- [GStreamer](https://gstreamer.freedesktop.org/)：经 GTK 媒体后端提供音频预览。
- [libcurl](https://curl.se/libcurl/)：HTTPS 更新检查。
- [uchardet](https://www.freedesktop.org/wiki/Software/uchardet/)：GSC 编码检测；[许可证原文](docs/THIRD_PARTY_UCHARDET_LICENSES.md)。静态链接未修改的 0.0.8 [源码](https://deb.debian.org/debian/pool/main/u/uchardet/uchardet_0.0.8.orig.tar.xz)，按 GPLv2 或更新版本使用。
- [HDE32](https://github.com/TsudaKageyu/minhook/tree/v1.3.4/src/hde)：EXE 编辑使用的 x86 指令解码器；[许可证](third_party/hde32/LICENSE.txt)。
