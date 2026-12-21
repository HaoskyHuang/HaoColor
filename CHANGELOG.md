# HaoColor 版本记录

## [v1.0](https://github.com/HaoskyHuang/HaoColor/releases/tag/v1.0)

2026-12-19 完成 v1.0。公开版沿用相同的 DCTL 源码，安装方式见[发行说明](docs/RELEASE-v1.0.md)。

2026-12-21 将 v1.0 单独下载和 ZIP 内的正式文件名统一为 `HaoColor-v1.0.dctl`。DCTL 内容、SHA-256 和版本号均未改变。

相对于 [NamiColor 3.0](https://github.com/Wavechaser/NamiColor/releases/tag/v3.0) 的主要改动如下。

- 按输入、全局 RGB 和各独立通道排列 15 项控件，使用彩色方块标识分组。
- 增加 RGB BlackPoint。默认值为零，保留各通道独立黑点。
- 固定使用原 Bypass 路径，移除 Adobe RGB 和 ProPhoto RGB (D65) 转换。Input Type 提供中英双语提示。
- Fit to Cineon Base 默认关闭。开启后将归一化值 0 和 1 分别映射到连续 10-bit 码值 95 和 1023。

原始构思来自 [HikariDragon](https://github.com/OwenYou)，上游代码由 Wavechaser 编写。HaoskyHuang 修改并维护 HaoColor，按 [GPL-3.0-only](LICENSE) 分发。
