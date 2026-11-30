# 综合罗盘 / Comprehensive Luopan

**作者 Author：醒梦（Xing Meng）**  
**联络 Contact QQ：1098674870**  
**形态 Form：免费软件（Freeware）· 源码不公开 / Source code not open**  
**平台 Platforms：Windows PC · Android**

一套面向三合罗经学习与实地辅助的**矢量综合盘**工具：三合三针为主，穿山 / 透地 / 一百二十分金 / 开禧二十八宿等层可开关；玄空相关层默认关闭，可一键全开。

A vector **comprehensive luopan (feng shui compass)** for San He study and field assistance: three needles as the core, with optional Chuan Shan / Tou Di / 120 Fen Jin / Kai Xi 28 Mansions layers. Xuan Kong layers are off by default and can be toggled.

> **免责声明 Disclaimer**  
> 本软件仅供传统文化学习与辅助参考，不构成专业风水鉴定或法律意见。测量结果受设备磁力计、摆放水平、周围金属与磁场环境影响。  
> For cultural study and auxiliary reference only—not professional certification or legal advice. Readings depend on device sensors, leveling, and magnetic interference.

---

## 中文说明

### 下载

请到本仓库 **[Releases](https://github.com/webzhangtao/fengshui-luopan/releases)** 页面下载最新版：

| 平台 | 文件 | 说明 |
|------|------|------|
| Windows | `综合罗盘-Windows.exe` | 单文件自包含，双击运行（需较新的 64 位 Windows） |
| Android | `综合罗盘-Android.apk` | 直接安装（Android 10+ / API 29+） |

也可以在下方「Assets」中按文件名选择。本仓库**不提供源代码**，仅提供可执行安装包与使用说明。

### 功能概要

- **三合三针**：地盘正针（0°）、人盘中针（−7.5°）、天盘缝针（+7.5°）
- **默认图层（由内而外）**：天池与磁针示意、先天八卦、地盘二十四山、穿山七十二龙、正针一百二十分金、人盘二十四山、透地六十龙、天盘二十四山、开禧二十八宿、周天 360°
- **可选玄空等层**：后天八卦、龙上八煞、八路黄泉、坐山九星、三元龙色块、玄空阴阳、二十四天星、双山三合五行、缝针分金等
- **坐标系**：上北下南；子山中心 = 0°；顺时针递增（与地理方位角同制）；天心十道固定，内盘整体旋转
- **阴阳配色**：三合净阴净阳（阳山红字）

### Windows 版用法

1. 从 Release 下载 `综合罗盘-Windows.exe`，双击启动。
2. 窗口无边框、默认可置顶，便于叠在地图或其它软件上使用。
3. **操作**
   - 在圆盘内按住拖转：旋转内盘
   - 滚轮：微调角度；右侧滑条亦可调节
   - 悬停刻度约 1 秒：放大查看该字
   - 盘外或右侧面板拖动：移动窗口
   - **H**：收起 / 展开面板 · **Esc**：退出
4. 面板可调：窗口透明度、盘面底色浓度、图层开关、天心十道、方框底座、置顶、回正。

### Android 版用法

1. 下载 `综合罗盘-Android.apk`。若系统提示「未知来源」，请在设置中允许本文件管理器 / 浏览器安装应用。
2. **实地真北模式**（默认）：使用设备指南针；授权定位后可结合磁偏角估算真北。请尽量水平持机，远离金属与强磁。
3. **手动拨盘模式**：关闭实地跟随，可手势旋转盘面对照学习。
4. 支持图层开关、文字大小、底色浓度、收起界面、回正等。双指缩放查看细节。

### 许可与分发

详见 [`LICENSE.txt`](LICENSE.txt)。摘要：

- ✅ 个人与学习**免费使用**
- ✅ 注明作者后可**非商业转发**官方安装包
- ❌ **禁止**出售、收费捆绑、去署名再发布
- ❌ **不开放源代码**；禁止反编译后改名冒充

### 反馈

Issue 区欢迎反馈安装问题与使用体验。功能需求会视情况考虑，作者保留最终解释权。

---

## English

### Download

Get the latest build from **[Releases](https://github.com/webzhangtao/fengshui-luopan/releases)**:

| Platform | File | Notes |
|----------|------|-------|
| Windows | `Comprehensive-Luopan-Windows.exe` | Single-file, self-contained (64-bit Windows) |
| Android | `Comprehensive-Luopan-Android.apk` | Sideload install (Android 10+ / API 29+) |

This repository ships **binaries and documentation only**—source code is not published.

> File names on GitHub Releases may appear in Chinese (`综合罗盘-…`) and/or English (`Comprehensive-Luopan-…`). They are the same builds.

### Features

- **San He three needles**: Earth plate (0°), Human plate (−7.5°), Heaven plate (+7.5°)
- **Default rings (inner → outer)**: heaven pool & needle hint, Earlier Heaven Bagua, Earth 24 mountains, 72 Chuan Shan dragons, 120 Fen Jin, Human 24 mountains, 60 Tou Di dragons, Heaven 24 mountains, Kai Xi 28 mansions, 360° circle
- **Optional Xuan Kong–related layers**: Later Heaven Bagua, eight killings, Huang Quan, nine stars, San Yuan colors, flying-star yin/yang, 24 heaven stars, dual-mountain Wu Xing, seam-needle Fen Jin, etc.
- **Coordinates**: north-up; Zi mountain center = 0°; clockwise (same convention as azimuth); fixed cross-hair; rotating inner plate
- **Yin/Yang coloring**: San He pure yin/yang (yang mountains in red)

### Windows usage

1. Download and run `Comprehensive-Luopan-Windows.exe` (or the Chinese-named equivalent).
2. Borderless, optionally always-on-top—handy for overlaying maps.
3. **Controls**
   - Drag inside the dial to rotate
   - Mouse wheel / side slider for fine angle
   - Hover ~1s to enlarge a glyph
   - Drag outside the dial or on the panel to move the window
   - **H** toggles the panel · **Esc** quits
4. Panel: opacity, dial background density, layers, cross-hair, frame, pin-on-top, reset.

### Android usage

1. Install the APK (allow “unknown sources” if prompted).
2. **Field true-north mode** (default): device compass; with location permission, magnetic declination can be applied. Keep the phone level; avoid metal/magnets.
3. **Manual mode**: rotate by gesture for study.
4. Layer toggles, text scale, background density, fold UI, reset; pinch to zoom.

### License

See [`LICENSE.txt`](LICENSE.txt). In short:

- ✅ Free for personal and educational use
- ✅ Non-commercial sharing of official installers with attribution
- ❌ No sale, paid bundling, or rebranded redistribution
- ❌ Source is closed; no cracked / renamed republishing

### Feedback

Please open an Issue for install problems or UX feedback. Feature requests are considered at the author’s discretion.

---

## 版本 Version

| 项 Item | 值 Value |
|---------|----------|
| 初始公开发布 Initial public release | v1.0 |
| Windows | .NET 自包含单文件 / self-contained single EXE |
| Android | `versionName` 1.0 · `minSdk` 29 |
| 作者 Author | 醒梦 Xing Meng |

---

*综合罗盘 · 醒梦 · Freeware*
