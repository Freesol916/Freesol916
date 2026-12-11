# Freesol916

做 Android 逆向和 LSPosed 模块。手边的设备能刷就刷，刷完给它写点原厂没给的功能。

<p>
  <img alt="projects" src="https://img.shields.io/badge/项目-5-2563eb?style=flat-square">
  <img alt="lsposed" src="https://img.shields.io/badge/LSPosed_模块-4-7c3aed?style=flat-square">
  <img alt="modules" src="https://img.shields.io/badge/设备端模块-8-0891b2?style=flat-square">
  <img alt="min-apk" src="https://img.shields.io/badge/最小_APK-94_KB-16a34a?style=flat-square">
</p>

<p align="center">
  <img src="assets/banner.svg" alt="Freesol916" width="100%" />
</p>

## 项目

按最近更新排。前三个在 LSPosed 官方模块仓（`Xposed-Modules-Repo`），管理器里能直接搜到、能检查更新。

| 项目 | 干什么的 | 跑在哪 | 版本 | 更新 |
| --- | --- | --- | --- | --- |
| [**AURA**](https://github.com/Freesol916/lx04-aura) | 小爱触屏音箱 LX04 改成桌面副屏：歌词舞台、8 个模块、PC 控制中心、一键部署 | Android 8.1 + Windows | v2.3 | 2026-12-11 |
| [**NagFree**](https://github.com/Freesol916/FrhelperNagFree) | 法语助手去推广弹窗，并把本地权益判定置真 | 法语助手 26.11.0 | 1.2 | 2026-12-09 |
| [**COUI 横幅精简**](https://github.com/Freesol916/lsposed-compact-banner) | ColorOS 17 通知横幅压成一行，模糊、透明度、圆角、停留时长可调 | ColorOS 17 | 4.2 | 2026-12-08 |
| [**1DM+ 动态配色**](https://github.com/Xposed-Modules-Repo/io.github.freesol916.idmtheme) | 1DM+ 换成 Material 3 动态配色，弹窗改 G2 连续曲率圆角 | 1DM+ 18.2 | 1.2.1 | 2026-12-01 |
| [**QQ音乐弹窗拦截**](https://github.com/Xposed-Modules-Repo/io.github.freesol916.qqmusicnoremind) | 拦掉 moblie 数据下反复弹的「流量提醒」，并触发「不再提醒」回调 | QQ音乐 20.9.0.8 | 1.0 | 2026-10-23 |

## 平时在弄什么

- 逆向与 Hook：拆应用、找总闸、在读取层伪造而不是事后改静态字段。
- 小屏设备的界面：自适应排版、逐字扫光、把封面重算成流光，宁可写死缓存也不逐帧量字。
- 跳端链路：adb 反向端口、SMTC 取歌、WinForms 控制台、一键部署脚本。
- 对颜色和字距不肯将就。另一条支线是摄影和调色，看图片比看代码多。

## 说明

- 这些项目都是自己设备上的本地改造，不刷别人的机、不分发固件、不伪造服务端返回。
- 刷机前先备份分区。模块类项目先确认系统版本和作用域再启用，出事一般就是作用域没对。
- 每个仓库的 README 写了原理、验证方式和边界，有问题直接开 Issue。

<p align="center"><sub>用一台 4 英寸、大部分人早扔掉的小音箱改出来的。</sub></p>
