# Hasselblad-Natural-Color-Solution
# HNCS X2D

将 iPhone RAW 照片在 Capture One 中调出接近哈苏 HNCS（Hasselblad Natural Color Solution）自然色彩风格的 Capture One 预设。

> 注意：HNCS 是 Hasselblad 的商标。本项目是独立调色研究，与 Hasselblad 无关。

## 特性

- 基于哈苏官方 X1D II、X2D 100C 样张的影调与色彩分析
- 面向 Project Indigo 等 App 拍摄的 iPhone RAW/DNG
- 可直接导入 Capture One 的 `.costyle` 样式
- 平滑高光、自然肤色、克制的饱和度
- v2.1 修复了 v2 发灰的问题，对比度更扎实

## 文件

| 文件 | 说明 |
| --- | --- |
| `HNCS-X2D-v2.1.costyle` | 推荐版本，对比度更扎实，解决发灰问题 |
| `HNCS-X2D-v2.costyle` | 更柔和的加强版，适合喜欢低对比的人 |

## 工作流

1. iPhone 使用 Project Indigo 拍摄 RAW/DNG
2. 将照片导入 Capture One
3. 先用白平衡吸管校正白平衡
4. 应用 HNCS X2D v2.1
5. 根据直方图微调曝光、高光和阴影

## 安装

- 双击 `.costyle` 文件，或直接拖入 Capture One 的 Styles 面板
- 也可以复制到 `~/Library/Application Support/Capture One/Styles`，然后重启 Capture One

## 调参建议

| 问题 | 调整 |
| --- | --- |
| 画面发灰 | Contrast +5，Saturation +3 |
| 画面发硬或发闷 | ShadowRecovery 12 -> 15，Clarity 8 -> 5 |
| 高光贴边 | HighlightRecoveryEx -25 -> -35 |
| 肤色偏红 | Color Editor 的 Skin Tone 饱和度再减 3~5 |

## 版本说明

- v2.1：推荐版本。降低降饱和幅度，提高对比度，收紧阴影和高光，解决 v2 发灰问题。
- v2：初版加强版，影调更柔，部分照片会出现发灰。

## 兼容性

- Capture One 16.x（Engine 1100）
- macOS
- 所有能被 Capture One 打开 RAW 的 iPhone 拍摄 App，推荐 Project Indigo

## 版权与免责声明

- 本项目不包含或复制哈苏的 HNCS 色彩算法。
- 
