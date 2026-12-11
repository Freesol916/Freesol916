<p align="center">
  <img src="assets/banner.svg" alt="Freesol916" width="100%" />
</p>

<p align="center">
  <img alt="focus" src="https://img.shields.io/badge/focus-Android%20%E9%80%86%E5%90%91%20%C2%B7%20LSPosed%20%C2%B7%20DIY-0ea5e9?style=flat-square">
  <img alt="device" src="https://img.shields.io/badge/device-%E5%B0%8F%E7%88%B1%E8%A7%A6%E5%B1%8F%E9%9F%B3%E7%AE%B1%20LX04-f59e0b?style=flat-square">
  <img alt="school" src="https://img.shields.io/badge/BUAA-%E4%B8%AD%E6%B3%95%E6%9C%AA%E6%9D%A5%E7%A7%91%E6%8A%80%E5%AD%A6%E9%99%A2%20%C2%B7%202025-8b5cf6?style=flat-square">
  <img alt="city" src="https://img.shields.io/badge/%E6%9D%AD%E5%B7%9E-Hangzhou-22c55e?style=flat-square">
</p>

## 三行自我介绍

- 北京航空航天大学 · 中法未来科技学院 2025 级，人在杭州。
- 习惯把「厂商不给的功能」自己做出来：设备端刷包改模块、系统端写 Xposed 模块、PC 端补控制台。
- 另一条支线是人像 / 风光摄影与达芬奇调色——所以下面这些项目里，对**颜色**、**字距**、**动画**都特别挑剔。

---

## 🔥 最近在做的三个项目

> 按最近提交排序。完整项目列表在下面。

<p>
  <a href="https://github.com/Freesol916/lx04-aura"><img alt="lx04-aura" src="https://img.shields.io/badge/%F0%9F%8E%B5_AURA-LX04_%E5%89%AF%E5%B1%8F%E4%B8%AD%E6%9E%A2-22c55e?style=for-the-badge"></a>
  <a href="https://github.com/Freesol916/lsposed-compact-banner"><img alt="compact-banner" src="https://img.shields.io/badge/%F0%9F%94%94_COUI_%E6%A8%AA%E5%B9%85%E7%B2%BE%E7%AE%80-ColorOS_17-3b82f6?style=for-the-badge"></a>
  <a href="https://github.com/Freesol916/FrhelperNagFree"><img alt="NagFree" src="https://img.shields.io/badge/%F0%9F%93%96_NagFree-%E6%B3%95%E8%AF%AD%E5%8A%A9%E6%89%8B-f59e0b?style=for-the-badge"></a>
</p>

### 1 · [AURA](https://github.com/Freesol916/lx04-aura) —— 把小爱触屏音箱改成桌面副屏中枢

一台 4 英寸、1 GB 内存的音箱，被改成了桌面上真正能用的一块副屏。

- **会跟着专辑封面变色的黑胶歌词舞台**：逐字扫光、折行续扫、字距零抖动；背景是封面亮度图重新「长」出来的双色流场，而不是一张模糊图
- **8 个设备端模块**：唱片墙、无线控台、硬件监控、专注时钟、日程看板、AI 伴侣、语音闸门、壁纸工坊
- **PC 控制中心**（WinForms + PerMonitorV2）：四张状态卡统管设备链路 / 桥接 / 服务 / SSH
- **一键双端部署**：双击 `AURA-Install.cmd` 完成装包、写序列号、拉桥接、建快捷方式

<p align="center">
  <a href="https://github.com/Freesol916/lx04-aura"><img src="https://raw.githubusercontent.com/Freesol916/lx04-aura/main/docs/screenshots/aura-music-stage.jpg" width="84%" alt="沉浸歌词舞台"></a>
</p>

<p>
  <a href="https://github.com/Freesol916/lx04-aura/releases/latest"><img alt="release" src="https://img.shields.io/github/v/release/Freesol916/lx04-aura?style=flat-square&color=22c55e&label=release"></a>
  <img alt="apk" src="https://img.shields.io/badge/APK-94%20KB-f59e0b?style=flat-square">
  <img alt="fps" src="https://img.shields.io/badge/27--28-fps-3b82f6?style=flat-square">
  <img alt="ram" src="https://img.shields.io/badge/RAM-~33%20MiB-a78bfa?style=flat-square">
  <img alt="license" src="https://img.shields.io/badge/license-MIT-0ea5e9?style=flat-square">
</p>

### 2 · [COUI 横幅精简](https://github.com/Freesol916/lsposed-compact-banner) —— 把 ColorOS 17 的通知横幅压成一行

ColorOS 17 的横幅默认是一张大卡片，应用名、时间、群名、消息、浮窗回复各占一行。这个 LSPosed 模块把它压成一行、摘掉多余按钮，并且把模糊、不透明度、液态玻璃光效、圆角、停留时长全部做成可调。

<p>
  <a href="https://github.com/Freesol916/lsposed-compact-banner/releases/latest"><img alt="release" src="https://img.shields.io/github/v/release/Freesol916/lsposed-compact-banner?style=flat-square&color=3b82f6&label=release"></a>
  <img alt="scope" src="https://img.shields.io/badge/scope-com.android.systemui-1f2937?style=flat-square">
  <img alt="api" src="https://img.shields.io/badge/LibXposed-API%20102-8b5cf6?style=flat-square">
  <img alt="license" src="https://img.shields.io/badge/license-Apache--2.0-0ea5e9?style=flat-square">
</p>

### 3 · [NagFree](https://github.com/Freesol916/FrhelperNagFree) —— 法语助手去弹窗

拦掉法语助手的会员推广弹窗与「开通会员」整页推广，并把本地权益判定置真（导出 / 词库 / 阅读器 / 听力 / 背诵）。不碰服务端，需要云端计算的内容仍以服务端返回为准。Hook 全按类名反射挂载，应用升级后类名漂移只会跳过单条 Hook，不会把整个模块带崩。

<p>
  <a href="https://github.com/Freesol916/FrhelperNagFree/releases/latest"><img alt="release" src="https://img.shields.io/github/v/release/Freesol916/FrhelperNagFree?style=flat-square&color=f59e0b&label=release"></a>
  <img alt="target" src="https://img.shields.io/badge/target-com.eusoft.frhelper-1f2937?style=flat-square">
  <img alt="api" src="https://img.shields.io/badge/LibXposed-API%20102-8b5cf6?style=flat-square">
  <img alt="license" src="https://img.shields.io/badge/license-MIT-0ea5e9?style=flat-square">
</p>

---

## 📦 全部项目

> 后三个模块已发布到 **LSPosed 官方模块仓库**（`Xposed-Modules-Repo`），在 LSPosed 管理器的仓库列表里能直接搜到并检查更新。

| 项目 | 是什么 | 跑在哪 | 版本 | 最近更新 |
| --- | --- | --- | --- | --- |
| [**AURA**](https://github.com/Freesol916/lx04-aura) | 小爱 LX04 桌面副屏中枢：歌词舞台 + 8 模块 + 控制中心 + 一键部署 | Android 8.1 + Windows | v2.3 | 2026-12-11 |
| [**NagFree**](https://github.com/Freesol916/FrhelperNagFree) | 法语助手去弹窗 & 本地权益解锁 | 法语助手 26.11.0 | 1.2 | 2026-12-09 |
| [**COUI 横幅精简**](https://github.com/Freesol916/lsposed-compact-banner) | ColorOS 17 全局横幅压成一行，材质参数可调 | ColorOS 17 / Android 17 | 4.2 | 2026-12-08 |
| [**1DM+ 动态配色**](https://github.com/Xposed-Modules-Repo/io.github.freesol916.idmtheme) | 1DM+ 的 Material 3 Expressive 动态配色 + G2 连续曲率弹窗 | 1DM+ 18.2 | 1.2.1 | 2026-12-01 |
| [**QQ音乐弹窗拦截**](https://github.com/Xposed-Modules-Repo/io.github.freesol916.qqmusicnoremind) | 拦 QQ 音乐「流量提醒」弹窗，并自动触发「不再提醒」 | QQ音乐 | 1.0 | 2026-10-23 |
| `skills-manager-backup` | 自用备份，私有 | — | — | 2026-10-08 |

---

## 常用的东西

<p>
  <img alt="java" src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white">
  <img alt="android" src="https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white">
  <img alt="lsposed" src="https://img.shields.io/badge/LSPosed%20%2F%20Xposed-8b5cf6?style=flat-square">
  <img alt="compose" src="https://img.shields.io/badge/Compose%20%2F%20Miuix-4285F4?style=flat-square">
  <img alt="csharp" src="https://img.shields.io/badge/C%23%20%2F%20.NET-512BD4?style=flat-square&logo=dotnet&logoColor=white">
  <img alt="python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white">
  <img alt="powershell" src="https://img.shields.io/badge/PowerShell-5391FE?style=flat-square&logo=powershell&logoColor=white">
  <img alt="adb" src="https://img.shields.io/badge/ADB%20%2F%20scrcpy-3ddc84?style=flat-square">
  <img alt="davinci" src="https://img.shields.io/badge/DaVinci%20Resolve-233A51?style=flat-square">
</p>

> 刷机、反编译、Hook、写 WinForm、做海报，顺手就干。别人说「这做不到」的时候，通常就是开工的时候。

---

## 一点点数字

<p align="center">
  <img alt="projects" src="https://img.shields.io/badge/%E9%A1%B9%E7%9B%AE-5-22c55e?style=for-the-badge">
  <img alt="modules" src="https://img.shields.io/badge/%E8%AE%BE%E5%A4%87%E7%AB%AF%E6%A8%A1%E5%9D%97-8-f59e0b?style=for-the-badge">
  <img alt="lsposed" src="https://img.shields.io/badge/LSPosed%20%E6%A8%A1%E5%9D%97-4-8b5cf6?style=for-the-badge">
  <img alt="apk" src="https://img.shields.io/badge/%E6%9C%80%E5%B0%8F%20APK-94%20KB-3b82f6?style=for-the-badge">
</p>

| 时间 | 拉了什么 |
| --- | --- |
| 2026-12-11 | AURA 补上设备层前提（v5 官改包），介绍页定稿 |
| 2026-12-10 | AURA v2.3 发布：一键双端部署包 |
| 2026-12-09 | NagFree 1.2：新增 Activity 级推广页拦截 |
| 2026-12-08 | 横幅精简 4.2：液态玻璃光效、横幅停留时长可调 |
| 2026-12-01 | 1DM+ 动态配色 1.2.1：中文模块名与 G2 连续曲率可调 |
| 2026-10-23 | QQ音乐弹窗拦截 1.0 首发 |

---

## 一点点说明

- 这里的项目都是**个人设备上的本地改造**：不刷别人的机、不分发固件、不伪造服务端返回。
- 刷机有风险，任何与设备固件相关的操作请先备份分区；模块类项目请确认系统版本与作用域后再启用。
- 每个仓库的 README 都写了完整的原理、验证日志与边界，遇到问题直接开 Issue。
- 想只看更新：进入具体仓库 → **Watch → Custom → 只勾 Releases**。

<p align="center"><sub>Made on a 4-inch screen that most people would have thrown away.</sub></p>
