# 开发参考：Jeanne / Kagerou 资源

[中文](JEANNE_KAGEROU_ENGINE_AUDIT.zh.md) | [English](JEANNE_KAGEROU_ENGINE_AUDIT.en.md) | [Русский](JEANNE_KAGEROU_ENGINE_AUDIT.ru.md) | [日本語](JEANNE_KAGEROU_ENGINE_AUDIT.ja.md)

[返回文档目录](README.zh.md) · [主说明](../README.zh.md)

> [!NOTE]
> 本页记录字体、LWG 名称与媒体路径的静态分析依据（未运行原游戏，未改写原资源），结论仅适用于下列构建。EXE 编辑属需手动启用的[实验性功能](EXE_EDITOR.zh.md)，支持范围以编辑器检查结果为准。

## 文件身份

| 文件 | SHA-256 | PE 资源 FileVersion |
| --- | --- | --- |
| `j.exe` | `7cb856bdbc5c61d9606734b30fd83bac880a3eff9829112f0ddf203e3026c4a6` | `1, 11, 0, 3` |
| `kagerou.exe` | `f02998fae350945f4de4dc7eab47997e1e2d9b8aa43d49740a80aad893dcde9b` | `1, 9, 0, 0` |

两者是未见外层封装的 PE32/i386，映像基址 `0x400000`。
下列地址均为上述文件的虚拟地址，不是文件偏移。资源版本号不是游戏发布日期。

## 字体字符集

每个 EXE 都有 12 处直接通过 IAT 调用 `CreateFontA` 的路径。
旧识别器只转换其中 6 处；其余 6 处的 charset 在转换为 GBK 后仍为 `0x80`。
区别不是新字符编码，而是编译器把字重/高度计算穿插在参数 PUSH 中，
或使用已清零的 EBP/EBX 来压入零参数。

| 路径 | j.exe 的 charset 操作数字节 | kagerou.exe 的 charset 操作数字节 |
| --- | --- | --- |
| EBP 零参数、固定字重 | `0x45c173` | `0x457e83` |
| 穿插 EDI 字重计算、EBP 高度 | `0x45ec5e` | `0x45c61e` |
| 穿插 EDI 字重计算、EBX 高度 | `0x45efeb`, `0x45f33e` | `0x45c9ab`, `0x45ccfe` |
| EBX 零参数、EAX 字重计算 | `0x45fa6f` | `0x45d42f` |
| 立即数零参数、EAX 字重计算 | `0x45fcd6` | `0x45d696` |

现在完整匹配已观察到的调用形状，只把 IAT 地址作为变量，修改 charset 的一个字节。
不扫描并替换任意 `PUSH 0x80`，不改动分支、函数地址、字重或字号。
新形状同时用于文件识别与转换，只有这些形状的文件也可以转换。

- CP932 → GBK 后两份 EXE 的全部 12 个 charset 操作数均为 `0x86`。
- CP932 → GBK → CP1251 → CP932 后两份 EXE 均与原文件逐字节一致。
- 原有禁则表已经被正确识别：各有一份 50 比较项和一份 53 比较项。
  j.exe 位于 `0x44d104` / `0x45aca6`，kagerou.exe 位于 `0x4499d4` / `0x455126`。
  扩展的三个 ASCII 组合不变，未增加新的禁则语义。
- 运行时系统代码页仍须与文本一致；字体 charset 补丁不等于切换所有 ANSI API 的代码页。

## LWG 名称与 XML

样本 `kagerou.exe` 的 `grps.xfl` 含 46 个空条目，其中 23 个名为 Photoshop 风格的 `</Layer set>`。
这些名称属于归档数据，不能作为 XML 标记直接写入，也不能丢弃空条目。

提取时转义名称中的 `& < > " '`；回编只还原一层 XML 实体，避免把字面量 `&lt;` 再次解码。
图片文件查找使用与提取器一致的文件系统字符替换规则；LWG 中仍保存原名称。
同时保留空条目标记、坐标、Flag 和顺序。已有非法 XML 须从原归档重新提取。

## 图像与音频证据

| 行为 | j.exe | kagerou.exe |
| --- | --- | --- |
| LIM 的低四位版本 2 / 3 分派 | `0x43b770–0x43b79b` | `0x4375e0–0x43760b` |
| 版本 3 的 Alpha 先解压、RGB 由 flag `0x10` 控制 | `0x43b7f0–0x43b844` | `0x437660–0x4376b4` |
| WCG 配对通道 / 独立通道分派 | `0x43be00–0x43be82` | `0x437c70–0x437cf2` |
| BGR565 绿色透明键 `0x07e0` | `0x43bab7` | `0x437927` |
| RIFF/WAVE + fmt 读取路径 | `0x46f100` 起 | `0x46c790` 起 |
| 压缩音频打开 ACM 流 | `0x46f253` | `0x46c8e3` |

已检查的图像通道分派与当前实现一致；两游戏资源里的 WCG 都为 `0x0271`。
没有找到新的 LIM 样本，不能把静态分派确认当作实资源全变体测试。
WCG 解码后 PNG 是工具输出，不意味着原引擎原生支持直接加载 PNG。

抽查 Jeanne `voice.xfl/0001.wav`：提取后的 Ogg 经 FFmpeg 完整解码成功。
音频容器检查及字节往返不等于原游戏内的播放长度、听感和 ACM 驱动兼容验收。
分析时没有确认新的音频转换缺陷。
