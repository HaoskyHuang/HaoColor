# HaoColor

**用于 DaVinci Resolve Studio 的胶片扫描反转与色彩校正 DCTL。**

[下载 v1.0](https://github.com/HaoskyHuang/HaoColor/releases/tag/v1.0) · [发行说明](docs/RELEASE-v1.0.md) · [对应源码](https://github.com/HaoskyHuang/HaoColor/blob/v1.0/src/HaoColor.dctl) · [GPL-3.0 许可证](LICENSE)

HaoColor 基于 [Wavechaser/NamiColor v3.0](https://github.com/Wavechaser/NamiColor/releases/tag/v3.0) 修改而来，是一个独立维护的衍生版本。它面向胶片摄影及电影胶片数字化工作流，可将线性扫描的负片或反转片转换为便于后期调色的对数密度域信号，并通过全局和独立 RGB 通道控制，手动调整影像的密度范围与色彩平衡。

原始构思来自 **[HikariDragon](https://github.com/OwenYou)**，NamiColor 代码由 **Wavechaser** 实现；HaoColor 的改动与维护由 **HaoskyHuang** 完成。感谢原作者公开源码，使进一步研究与改进成为可能。

## HaoColor 能做什么

- **胶片负片反转**：将彩色或黑白负片的线性透射信号转换为正像方向的对数信号，供后续手动校色。
- **反转片处理**：对线性扫描的正片进行对数转换，不反转影像。
- **对数信号校正**：对已经处于适合处理的对数域的影像调整通道，不重复取对数或反转。
- **RGB 通道对齐**：通过 Gain、Shift 与 BlackPoint 调整三通道的幅度、偏移及黑点关系，帮助处理片基色偏和通道不平衡。
- **衔接后期调色**：可选 Cineon 范围映射，输出保留输入色域，不强制转换至 Rec.2020。

HaoColor 是胶片扫描工作流中的**输入处理工具**，而不是一键自动去橙罩、自动白平衡、成片风格 LUT 或完整色彩管理系统。使用者仍需校准扫描输入、判断中性参考区域，并在 Resolve 中管理色彩空间和最终显示转换。

## 下载与安装

推荐使用 [HaoColor v1.0 Release](https://github.com/HaoskyHuang/HaoColor/releases/tag/v1.0) 中的 `HaoColor-v1.0.zip`；发行包包含可直接安装的完整可读 DCTL 源码、许可证、发行说明和校验清单。

1. 解压发行包，取得 `HaoColor-v1.0.dctl`。
2. 打开 DaVinci Resolve Studio，在项目设置 → 色彩管理（Color Management）中找到 **Open LUT Folder**，打开本机实际使用的 LUT 目录。
3. 创建 `HaoColor` 子文件夹，将 DCTL 放入其中。
4. 刷新 LUT 列表；如需重启 Resolve，请先保存工程。
5. 进入调色页，添加 **Resolve FX DCTL** 至节点，在 DCTL 列表选择 **HaoColor-v1.0**。

也可直接下载 [HaoColor-v1.0.dctl](https://github.com/HaoskyHuang/HaoColor/releases/download/v1.0/HaoColor-v1.0.dctl)。同一版本只安装一份。

本版本已在 Windows 11、DaVinci Resolve Studio 21.1.2 build 10 上验证安装和节点加载；历史运算测试使用 NVIDIA RTX 4070 / CUDA。其他操作系统、Resolve 版本和 GPU 后端尚未全面验证。

## 界面与控件

<p align="center">
  <img src="docs/images/haocolor-v1.0-panel.png" alt="HaoColor v1.0 在 DaVinci Resolve 调色页的真实 DCTL 面板，显示 15 项默认控件" width="627">
</p>

*HaoColor v1.0 在 DaVinci Resolve Studio 中的默认面板。Input Type 默认为 Negatives，Fit to Cineon Base 默认关闭。*

v1.0 使用 15 项控件，按输入、全局 RGB 和独立 R/G/B 通道排列。彩色方块用于快速识别控制对象。

| 控件 | 作用 |
| --- | --- |
| Input Gain 🟨 | 调整初始信号的尺度；默认 1.0。负片及反转片模式中作用于取对数后的信号。 |
| RGB Gain ⬜ | 同时调整三个通道的增益参数。 |
| RGB Shift ⬜ | 同时调整三个通道的对数域偏移。 |
| RGB BlackPoint ⬜ | 同时偏移三个通道的有效黑点参数。 |
| R Gain 🟥 / R Shift 🟥 / R BlackPoint 🟥 | 独立调整红通道。 |
| G Gain 🟩 / G Shift 🟩 / G BlackPoint 🟩 | 独立调整绿通道。 |
| B Gain 🟦 / B Shift 🟦 / B BlackPoint 🟦 | 独立调整蓝通道。 |
| Fit to Cineon Base | 可选的末段 Cineon 范围映射，默认关闭。 |
| Input Type | 选择输入模式，悬停标签可查看中英双语提示。 |

全局控制与独立通道控制可以配合使用，不要求三个通道的参数相同。

<details>
<summary>查看全部控件的默认值、范围和步长</summary>

按源码声明顺序记录。独立通道滑块顺序为 R、G、B。各通道的 Gain / Shift / BlackPoint 分别独立调节，RGB 三项作用于全部通道。宿主显示精度可能与声明步长不同。

| 顺序 | 标签 | 变量 | 默认 | 范围或选项 | 步长 |
|---:|---|---|---:|---|---:|
| 1 | Input Gain 🟨 | inputGain | 1.0 | 0 至 2 | 0.020 |
| 2 | RGB Gain ⬜ | allGain | 0.0 | ±0.5 | 0.001 |
| 3 | RGB Shift ⬜ | allShift | 0.0 | ±1 | 0.001 |
| 4 | RGB BlackPoint ⬜ | allBlack | 0.0 | ±0.5 | 0.001 |
| 5 | R Gain 🟥 | R_gain | 0.0 | ±1 | 0.001 |
| 6 | R Shift 🟥 | R_shift | 0.0 | ±1 | 0.001 |
| 7 | R BlackPoint 🟥 | R_black | 0.0 | ±0.5 | 0.001 |
| 8 | G Gain 🟩 | G_gain | 0.0 | ±1 | 0.001 |
| 9 | G Shift 🟩 | G_shift | 0.0 | ±1 | 0.001 |
| 10 | G BlackPoint 🟩 | G_black | 0.0 | ±0.5 | 0.001 |
| 11 | B Gain 🟦 | B_gain | 0.0 | ±1 | 0.001 |
| 12 | B Shift 🟦 | B_shift | 0.0 | ±1 | 0.001 |
| 13 | B BlackPoint 🟦 | B_black | 0.0 | ±0.5 | 0.001 |
| 14 | Fit to Cineon Base | postLift | 0 | 复选框，默认关闭 | — |
| 15 | Input Type | inputType | 0 | 0 Negatives (neg)、1 Reversals (rev)、2 Log-to-Log (pfe) | — |

Input Type 悬停文本用单个 U+2028 分行，中文中点两侧各一个空格。

> 输入色彩空间被保留 · 未应用色域转换<br>
> Input color space is preserved. No gamut conversion is applied

</details>

## 使用流程

![HaoColor v1.0 工作流程：线性扫描与素材准备、输入模式与 Input Gain、RGB 通道校正、可选 Cineon 映射、后续色彩管理和调色、显示或交付输出](docs/images/haocolor-workflow.png)

### 1. 准备扫描文件

胶片扫描仪或数码相机翻拍获得的素材，首先应以保留原始动态范围的方式转换为 Resolve 可读取的影像。

- 对于负片和反转片，输入应为**线性透射信号**，避免提前施加显示 Gamma、对比曲线、强制色调映射或负片反转。
- 优先保留较高位深的数据，避免高光或暗部在进入 HaoColor 前被裁切。文件是 TIFF、DNG 或 EXR 并不自动代表它一定为线性数据。
- HaoColor 不进行色域转换；请确认节点实际收到的输入色域与信号编码，必要时在之前的节点处理它们。

### 2. 选择 Input Type

| 模式 | 适用素材 | 处理方式 |
| --- | --- | --- |
| **Negatives**（默认） | 线性扫描负片 | 取对数、反向转换，再进行通道调整。 |
| **Reversals** | 线性扫描反转片／正片 | 取对数但不反向转换。 |
| **Log-to-Log** | 已进入适合处理的对数域的素材 | 跳过取对数与反转，直接进行后续调整；并不负责识别或转换任意 Log 曲线。 |

### 3. 调整整体范围及 RGB 通道

先使用 Input Gain 与 RGB 系列调整整体信号，再结合波形图（Waveform）和 RGB Parade 示波器，利用各通道的 Shift、Gain 与 BlackPoint 处理黑白点、亮度范围及色偏。尽量选择可靠的中性暗部与高光作为参考；不要把有意带颜色的物体强行校成灰色。

### 4. 决定输出映射与后期处理

如果后续流程需要 Cineon 范围，可根据校准状态启用 Fit to Cineon Base。若使用 CST、ACES、显示 LUT 或其他处理工具，需按照实际输出的色域及信号编码选择相应设置。最后再进行曝光、对比、风格和显示转换。

## 工作原理

### 从透射到密度

胶片扫描测量的是透过胶片的光。光学密度与透射率之间存在对数关系：理想情况下，密度 D = −log₁₀(T)，其中 T 为透射率。NamiColor 的核心思路是利用这一关系进入对数密度域，以便使用相对直观的偏移和增益调整通道。

HaoColor 保留这一核心思路。按源码，对每个输入通道 p，令 I 为 Input Gain，三种模式的初始计算分别为：

| Input Type | 初始值 a |
| --- | --- |
| Negatives | `−log10(16 × p) × I + 1` |
| Reversals | `log10(p) × I + 1` |
| Log-to-Log | `p × I` |

### 通道对齐

初始值 a 进入逐通道调整。以任意一个 RGB 通道为例：

```text
s = a + Channel Shift + RGB Shift
b = Channel BlackPoint + RGB BlackPoint
x = (s + b) / ((1 − Channel Gain − RGB Gain) + b)
```

Shift 对分子施加偏移，Gain 通过分母调整信号幅度，BlackPoint 同时参与分子与分母。RGB BlackPoint 为零时，源码直接使用各通道原始 BlackPoint；非零时，才将两者相加。上述为便于理解的代数表达，具体浮点运算顺序以对应源码为准。

### Fit to Cineon Base

开启时，将上一步的通道结果 x 进行线性范围映射：

```text
归一化输出 = (928 × x + 95) / 1023
连续 10-bit 码值 = 95 + 928 × x
```

因此 x = 0 对应码值 **95**，x = 1 对应码值 **1023**。关闭时直接输出 x。

这只是对输出范围的数学映射，并非完整的 Cineon 标定，也不代表实际胶片 Dmin、18% 灰卡或 90% 反射率白卡会自动落在指定码值。实际标定仍取决于扫描、曝光、片基及通道校正。

## 与 NamiColor v3.0 相比的修改

HaoColor v1.0 的修改基准是 NamiColor 的 **v3.0 正式发行文件**，而非其 main 分支或其他版本。

| 项目 | NamiColor v3.0 | HaoColor v1.0 |
| --- | --- | --- |
| 控件布局 | 模式与色域菜单在前，每个通道按 Blackpoint、Gain、Shift 排列 | 统一为 By Channel，先输入及 RGB 全局控制，再按 R/G/B 分组。 |
| 控件命名 | Master Gain、Master Shift、Blackpoint | RGB Gain、RGB Shift、BlackPoint，并添加彩色方块。 |
| 全局黑点 | 只有各通道 Blackpoint | 新增 RGB BlackPoint，同时调整三通道有效黑点；默认 0。 |
| 输入色域 | 可选 Adobe RGB、ProPhoto RGB (D65)、Bypass；两种矩阵转换至 Rec.2020 | 移除色域选项和矩阵，永久使用原 Bypass 路径，保留节点输入色域。 |
| Cineon 范围映射 | 原公式使 x = 0 对应约 85.25，x = 1 对应 1023 | 开启 Fit 时调整为 95–1023 的连续码值映射。 |
| 辅助提示 | 原有控件 | Input Type 添加中英双语说明。 |

**保留的核心算法：**三种输入模式、log10 转换、Input Gain 的运算位置、通道及全局 Gain/Shift、原 BlackPoint 公式和其余浮点处理顺序。除上述明确列出的改动外，未添加新的色彩变换、隐藏补偿、夹取或分母保护。

因此，HaoColor 并非完全独立的新反转算法，也不是 NamiColor 的官方更新。使用 NamiColor 自带色域转换的工程应继续保留其原始版本，不能把两个版本的输出视为始终相同。

## 验证与限制

- v1.0 的界面及双语提示由项目负责人手动验收，正式发行文件已在独立 Resolve 工程中验证加载成功。
- 此前固定 Bypass 版本使用相同输入和对应参考计算，在 72 组常规参数及 11 类边界条件的 32-bit float EXR 对照中，有限值的差异像素、最大绝对误差及最大 ULP 均为零，非有限值的分类和位置一致。
- v1.0 发行时复核了上述历史渲染及关键帧恢复记录，**未重新渲染其完整测试矩阵**。这些结果不等于与所有 NamiColor 设置、平台或 GPU 后端均完全一致。
- 保留原算法的数值边界：非正的对数输入、零或接近零的分母可能产生非有限值或极端结果。DCTL 不会自动裁切负值和超白，也不会替用户修复这些输入和参数。

## 源码来源、署名与许可

- **上游项目：** [Wavechaser/NamiColor](https://github.com/Wavechaser/NamiColor)
- **准确基准：** [NamiColor v3.0 Release](https://github.com/Wavechaser/NamiColor/releases/tag/v3.0)，原文件 `NamiColor.3.0.dctl`
- **原始构思：** [HikariDragon](https://github.com/OwenYou)
- **上游代码：** [Wavechaser](https://github.com/Wavechaser)
- **HaoColor 修改、维护与发布：** [HaoskyHuang](https://github.com/HaoskyHuang)
- **v1.0 修改日期：** 2026-12-19

HaoColor 是 NamiColor 的修改版，继续按照 **GNU General Public License, version 3（GPL-3.0-only）** 分发。完整许可文本见 [LICENSE](LICENSE)，上游许可见 [NamiColor v3.0/LICENSE](https://github.com/Wavechaser/NamiColor/blob/v3.0/LICENSE)。

你可以依据 GPL-3.0 使用、研究、修改和再分发本 DCTL；分发原始或修改后的版本时，应保留既有归属、版权及许可声明，明确标注修改及相关日期，并按许可证要求提供完整对应源码与许可证、保留接收者获得和行使 GPL 权利的条件。本软件不提供任何保证；具体权利与义务以许可证全文为准。

每个发行版本的安装文件即为完整可读 DCTL 源码：v1.0 的 [src/HaoColor.dctl](https://github.com/HaoskyHuang/HaoColor/blob/v1.0/src/HaoColor.dctl) 与发行件 `HaoColor-v1.0.dctl` 内容一致，均为 4027 字节。SHA-256：

```text
451e77e006daa4e12d7a6df1a2351ccaa8cb5d0927f59545d253dda81e4cf005
```

可查阅[上游发行原件](reference/NamiColor_3.0_Release.dctl)及[文件校验清单](SHA256SUMS)。如果将 HaoColor 发行包分享给其他人，应同时提供许可证及对应源码；不要只提供一个接收者无权限访问的仓库链接。

[查看版本变更记录](CHANGELOG.md)

## English summary

HaoColor is an independently maintained DCTL derived from [NamiColor 3.0](https://github.com/Wavechaser/NamiColor/releases/tag/v3.0) for film-scan inversion and manual RGB channel alignment in DaVinci Resolve Studio. Original concept: [HikariDragon](https://github.com/OwenYou); upstream code: Wavechaser; HaoColor modifications and maintenance: HaoskyHuang (2026-12-19).

HaoColor v1.0 reorganizes the panel by channel, adds a global RGB BlackPoint control, removes input-gamut conversion (permanent Bypass), revises the optional Cineon range mapping to continuous 10-bit code values 95–1023, and adds a bilingual Input Type tooltip. The remaining core inversion, logarithmic conversion and channel-adjustment mathematics are preserved. Negatives and reversals require linear scans; the DCTL does not provide automatic color calibration or display color management.

[Download v1.0](https://github.com/HaoskyHuang/HaoColor/releases/tag/v1.0) · [Corresponding source](https://github.com/HaoskyHuang/HaoColor/blob/v1.0/src/HaoColor.dctl) · [GNU GPL v3 license](LICENSE)

The distributed DCTL is itself readable source code. Redistribution and modification are subject to GPL-3.0-only; retain attribution and license notices and provide the corresponding source and license. No warranty is provided.
