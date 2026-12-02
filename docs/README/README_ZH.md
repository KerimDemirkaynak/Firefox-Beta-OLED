# Firefox Beta OLED  

[English](../../README.md) ∙ [Türkçe](README_TR.md) ∙ [简体中文](README_ZH.md)

[![状态: 已归档](https://img.shields.io/badge/状态-已归档-red.svg)](https://github.com/kerimdemirkaynak/Firefox-Beta-OLED)
[![Arch: arm64-v8a](https://img.shields.io/badge/arch-arm64__v8a-blue.svg)](https://en.wikipedia.org/wiki/AArch64)
[![Arch: armeabi-v7a](https://img.shields.io/badge/arch-armeabi__v7a-green.svg)](https://en.wikipedia.org/wiki/ARM_architecture)
[![Arch: x86_64](https://img.shields.io/badge/arch-x86__64-orange.svg)](https://en.wikipedia.org/wiki/X86-64)

🌐 **[官方网站](https://kerimdemirkaynak.github.io/Firefox-Beta-OLED)**

> [!IMPORTANT]
> **仓库已归档 — Firefox Beta 已加入官方 OLED 主题支持**
>
> Mozilla 已在 Android 版 [Mozilla Firefox Beta](https://play.google.com/store/apps/details?id=org.mozilla.firefox_beta) 中原生内置了 OLED（**极黑 / Darkest**）主题支持。由于官方浏览器已提供该功能，自动构建 APK 的工作流已停止，本仓库现已归档。

### 如何迁移并启用官方 OLED 主题
由于修补版 APK 与 Mozilla 官方版本使用了不同的签名密钥，为避免安装时发生**应用签名冲突**，必须先卸载修补版应用：

1. *（可选）* 通过 **Mozilla 账户同步** 备份您的书签、标签页和设置，然后**从设备中卸载修补版 Firefox Beta APK**。
2. 前往 Google Play 商店安装官方版 **[Mozilla Firefox Beta](https://play.google.com/store/apps/details?id=org.mozilla.firefox_beta)**。
3. 打开 **设置 > 关于 Firefox Beta**，连续点击 Firefox Beta 图标 **5 次**，直到出现 *“调试菜单已启用”* 提示。
4. 返回 **设置**，进入 **秘密设置 (Secret Settings)**，开启 **Show OLED Theme option** 开关。
5. 前往 **设置 > 定制 > 主题**（Settings > Customize > Theme），选择 **极黑 (Darkest)**。

---

### 关于本项目（历史归档）
在 Mozilla 推出官方支持之前，本项目旨在为 Android 版 Mozilla Firefox Beta 提供真正的 AMOLED 纯黑深色主题（`#000000`），以弥补官方浏览器缺少纯黑深色模式的不足。受 [Ironfox-OLEDDark](https://github.com/ArtikusHG/Ironfox-OLEDDark) 启发，本仓库曾持续提供自动更新的修补版浏览器。

#### 原有特性
- **全自动更新：** 通过 GitHub Actions 每 5 天自动从 Mozilla 官方 FTP 服务器获取最新 Firefox Beta 构建并发布修补后的 APK。
- **多架构支持：** 提供适用于 `arm64-v8a`（绝大多数现代设备）、`armeabi-v7a`（旧款设备）和 `x86_64`（模拟器/平板电脑）的 APK。
- **开箱即用（已签名 APK）：** 构建过程中自动完成签名，下载后即可直接安装，无需额外签名操作。
- **纯黑主题：** 采用针对 OLED 屏幕优化的 `#000000` 纯黑配色，显著降低 AMOLED 屏幕功耗并提升夜间浏览的视觉舒适度。

#### 历史版本安装
1. 如仍需使用旧版修补构建，请访问已归档的 [Releases](https://github.com/kerimdemirkaynak/Firefox-Beta-OLED/releases) 页面。
2. 下载与设备架构匹配的 `.apk` 文件（例如 `fenix-oled-<version>-arm64-v8a.apk`）。
3. 在 Android 设备上安装该 APK（可能需要在系统设置中允许 *“安装未知应用”*）。

---

*注：强烈建议现有用户切换至 Google Play 官方版 Firefox Beta，以便持续获取安全补丁和浏览器更新。*
