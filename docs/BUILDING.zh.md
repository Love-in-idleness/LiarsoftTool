# 构建与打包

[中文](BUILDING.zh.md) | [English](BUILDING.en.md) | [Русский](BUILDING.ru.md) | [日本語](BUILDING.ja.md)

[返回文档目录](README.zh.md) · [主说明](../README.zh.md)

所有命令均在仓库根目录执行。以下依赖仅用于构建机；下载官方发布包的用户无需安装开发环境。

## 前置依赖与 CMake 选项

| 范围 | 所需依赖 |
| --- | --- |
| 核心 / CLI | CMake 3.10+、C++17 编译器、WebP、Vorbis/Ogg、`uchardet` 静态库、`libcurl` 7.85+；Unix 另需 `iconv` |
| GUI（额外） | GTK4 4.10+、libadwaita 1.5+、`gettext`、`pkg-config` |
| 音频预览（额外） | GTK 媒体后端、GStreamer `base` / `good` 插件 |
| 测试（额外） | `libvorbisenc`；Linux GUI 无头测试另需 `xvfb-run`、`xgettext`、`msgcmp` |

| CMake 选项 | 默认值 | 说明 |
| --- | --- | --- |
| `BUILD_GUI` | `ON` | 构建 GTK4/libadwaita 图形界面；设为 `OFF` 可仅构建 CLI 并省略 GUI 依赖 |
| `BUILD_TESTING` | `ON` | 构建并注册 CTest 测试目标 |
| `BUILD_RUNTIME` | `OFF` | 在主工程中启用共享 RScript Runtime 模块及测试 |

## Linux

Debian / Ubuntu（软件源须满足上述最低版本）：

```bash
sudo apt install build-essential cmake pkg-config libwebp-dev libvorbis-dev libogg-dev libuchardet-dev libcurl4-openssl-dev libgtk-4-dev libadwaita-1-dev gettext gstreamer1.0-plugins-base gstreamer1.0-plugins-good
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j2
ctest --test-dir build --output-on-failure
```

生成的可执行文件为 `build/liarsofttool` 与 `build/liarsofttool-gui`。仅构建 CLI 时在配置阶段添加 `-DBUILD_GUI=OFF`。

## Windows（MSYS2 UCRT64）

在 MSYS2 的 **UCRT64** 终端中安装依赖并在仓库根目录执行：

```bash
pacman -S mingw-w64-ucrt-x86_64-{gcc,cmake,make,pkgconf,libadwaita,gettext-tools,libwebp,libvorbis,libogg,uchardet,curl,gstreamer,gst-plugins-base,gst-plugins-good}
cmake -S . -B build -G "Unix Makefiles" -DCMAKE_BUILD_TYPE=Release
cmake --build build -j2
bash tools/bundle_windows.sh build build/windows-bundle /ucrt64
```

- 目标目录 `build/windows-bundle` 必须尚不存在。
- 生成的 `windows-bundle` 为中间运行库目录，可直接运行其中的 `bin/liarsofttool-gui.exe` 验证构建。
- GStreamer 插件及其扫描器用于音频预览，需与 GTK 运行库一同保留。
- 仅构建 CLI 时添加 `-DBUILD_GUI=OFF`，无需 GTK4/libadwaita，也不使用 `bundle_windows.sh`。

## Windows 单文件发布

使用 [Enigma Virtual Box](https://www.enigmaprotector.com/en/downloads.html)、Python 3.9+ 和 GNU `objdump` 将上述中间目录分别封装为独立的 CLI 与 GUI 单文件 EXE（用户电脑无需安装封装工具）：

```bash
python tools/pack_windows.py build/windows-bundle build/windows-single "C:/Program Files/Enigma Virtual Box/enigmavbconsole.exe"
python tests/test_windows_pack.py
```

- 输出目录 `build/windows-single` 必须尚不存在。
- 分别发布其中的 `liarsofttool.exe` 与 `liarsofttool-gui.exe`，不再合并为一个 ZIP。
- 脚本启用文件压缩并保留 GUI 媒体子进程支持；CLI 仅打包自身依赖的运行库。
- 封装完成后须实测资源转换、四语界面、图片与音频预览，不能仅确认 EXE 已生成。
- 在 Linux 构建机上安装 Wine 后也可执行该脚本，路径会通过 `winepath` 自动转换。

## Linux 交叉编译 Windows

先准备面向 Windows 目标的 WebP、Vorbis/Ogg、`uchardet` 静态库、`libcurl` 7.85+ 及 MinGW 工具链，通过 `CMAKE_PREFIX_PATH` 或对应库变量指向目标库，避免链接 Linux 主机库。

CLI 交叉编译示例：

```bash
cmake -S . -B build/win -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_SYSTEM_NAME=Windows -DBUILD_GUI=OFF \
    -DCMAKE_CXX_COMPILER=x86_64-w64-mingw32-g++-posix \
    -DCMAKE_PREFIX_PATH=/path/to/windows-dependencies
cmake --build build/win -j2
```

- 交叉编译 GUI 还需匹配的 Windows 目标 GTK4/libadwaita 开发库与 `pkg-config` 配置。
- 编译器与所有依赖必须统一目标架构、运行时和线程模型，切勿混用 UCRT64 与 MINGW64 库。

## 可选：RScript Runtime

RScript Runtime 与转换器在主分支统一维护，默认不构建：

- 在主工程配置中添加 `-DBUILD_RUNTIME=ON` 可启用公共运行时与测试。
- 32 位 Windows 加载器与功能 DLL 支持单独构建（无需 GTK 或 libcurl），详细依赖与命令见 [RScript Runtime：构建与验证](../runtime/README.zh.md#构建与验证)。

## 自动构建（CI）

[GitHub Actions](../.github/workflows/ci.yml) 在推送、拉取请求与手动触发时自动构建并测试：

- Linux x64 CLI、GUI 与公共运行时；
- Windows x64 主程序（MSYS2 UCRT64）；
- Windows x86（32 位）运行时，分别验证启用和禁用内置游戏模块的矩阵。

测试全部使用生成的样本，不启动真实游戏也不上传游戏资源；工作流不自动发布版本，运行日志见仓库 Actions 页面。
