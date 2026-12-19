**HaoColor v1.0** 是一款用于 DaVinci Resolve Studio 的 DCTL，支持将线性负片扫描转为正像，校正反转片扫描，也可对已有的对数信号进行 RGB 通道调整。

An independent GPL-3.0-only derivative of NamiColor 3.0 for film-scan inversion and RGB channel adjustment in DaVinci Resolve Studio.

## 下载与安装 | Download & installation

**推荐下载 [HaoColor-v1.0.zip](https://github.com/HaoskyHuang/HaoColor/releases/download/v1.0/HaoColor-v1.0.zip)**，内含可直接安装的 DCTL 源码、使用说明、许可证和 SHA-256 校验文件。

1. 解压发行包。在 Resolve 的「项目设置 → 色彩管理」中点击 **Open LUT Folder**。
2. 在 LUT 目录下新建 `HaoColor` 文件夹，将 `HaoColor v1.0.dctl` 复制进去。请保留旧工程使用的版本。
3. 更新 LUT 列表，在调色页的节点上添加 **Resolve FX DCTL**，选择 **HaoColor v1.0**。如需重启，请先保存工程。

单独下载 [DCTL](https://github.com/HaoskyHuang/HaoColor/releases/download/v1.0/HaoColor.v1.0.dctl) 时，请同时保存 [LICENSE](https://github.com/HaoskyHuang/HaoColor/releases/download/v1.0/LICENSE) 和 [SHA256SUMS.txt](https://github.com/HaoskyHuang/HaoColor/releases/download/v1.0/SHA256SUMS.txt)。若文件名中的空格被替换，请改回 `HaoColor v1.0.dctl`。

## 版本亮点 | What's new

- **按通道排列的 15 个控件**。彩色方块区分输入、全局和 R、G、B 通道，每组按 Gain、Shift、BlackPoint 排列。
- **新增 RGB BlackPoint**。可同步调整三个通道的黑点，也可分别微调各通道。
- **保留输入色域**。固定使用原版 Bypass 路径，移除输入色域转换选项。悬停在 Input Type 上可查看中英双语提示。
- **调整 Fit to Cineon Base 映射**。默认关闭。开启后按 `95 + 928x` 计算连续 10-bit 码值，0 映射到 95，1 映射到 1023，超出范围的值不裁切。

[查看界面截图、工作流程和参数说明](https://github.com/HaoskyHuang/HaoColor#readme)

## 输入与兼容性 | Compatibility

线性负片扫描选择 **Negatives**，线性反转片扫描选择 **Reversals**。已有对数信号可选择 **Log-to-Log**，跳过取对数和反转。Fit to Cineon Base 不会自动校准片基、灰卡或白卡。非正数取对数或分母为零时，可能产生非有限值。

正式版已在 Windows 11、DaVinci Resolve Studio 21.1.2 build 10 上完成安装、节点加载和界面验收。此前固定 Bypass 版本在 RTX 4070 / CUDA 上完成了 72 组常规测试和 11 类边界测试。发行时复核了历史渲染结果，未重新渲染。其他系统、GPU 后端及 Resolve 版本尚未验证。

## 源码与许可 | Source & license

HaoColor 是基于 [NamiColor 3.0](https://github.com/Wavechaser/NamiColor/releases/tag/v3.0) 的独立衍生项目。原始构思来自 **[HikariDragon](https://github.com/OwenYou)**，原代码由 **Wavechaser** 编写。**HaoskyHuang** 于 2026-12-19 修改了控件布局、全局黑点、输入色域处理和 Cineon 映射。

发行的 DCTL 本身就是完整可编辑的源码，与 [v1.0 标签下的源码](https://github.com/HaoskyHuang/HaoColor/blob/v1.0/src/HaoColor.dctl) 逐字节一致。项目按 [GNU GPL-3.0-only](https://github.com/HaoskyHuang/HaoColor/blob/v1.0/LICENSE) 分发，不附任何保证。再分发时请保留适用的署名、修改和许可声明，并按 GPL 条款提供对应源码与许可证。

**DCTL SHA-256**（4027 字节）

```text
451e77e006daa4e12d7a6df1a2351ccaa8cb5d0927f59545d253dda81e4cf005
```
