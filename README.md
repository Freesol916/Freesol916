# Freesol916

我干的事说白了就一句：把厂里不让你动的地方，动一下。

<p>
  <img alt="projects" src="https://img.shields.io/badge/项目-5-2563eb?style=flat-square">
  <img alt="lsposed" src="https://img.shields.io/badge/LSPosed_模块-4-7c3aed?style=flat-square">
  <img alt="modules" src="https://img.shields.io/badge/设备端模块-8-0891b2?style=flat-square">
  <img alt="min-apk" src="https://img.shields.io/badge/最小_APK-94_KB-16a34a?style=flat-square">
</p>

<p align="center">
  <img src="assets/banner.svg" alt="Freesol916" width="100%" />
</p>

刷机、拆包、hook，听着像黑客，其实没那么玄。

就是拿到一台设备，发现它明明能干更多，偏偏被锁着。然后你不爽，于是动手。

四个模块挂在 LSPosed 官方仓，管理器里搜得到、能检查更新。一个副屏项目跑在音箱上，还配了个控制台。都是自己用的东西，顺手发出来了。

## 最近在弄的

按更新时间排的，不是按我的感情排的。

| 项目 | 干什么的 | 跑在哪 | 版本 | 更新 |
| --- | --- | --- | --- | --- |
| [**AURA**](https://github.com/Freesol916/lx04-aura) | 小爱触屏音箱 LX04 改成桌面副屏：歌词舞台、8 个模块、PC 控制中心、一键部署 | Android 8.1 + Windows | v2.3 | 2026-12-11 |
| [**NagFree**](https://github.com/Freesol916/FrhelperNagFree) | 法语助手去推广弹窗，并把本地权益判定置真 | 法语助手 26.11.0 | 1.2 | 2026-12-09 |
| [**COUI 横幅精简**](https://github.com/Freesol916/lsposed-compact-banner) | ColorOS 17 通知横幅压成一行，模糊、透明度、圆角、停留时长可调 | ColorOS 17 | 4.2 | 2026-12-08 |
| [**1DM+ 动态配色**](https://github.com/Xposed-Modules-Repo/io.github.freesol916.idmtheme) | 1DM+ 换成 Material 3 动态配色，弹窗改 G2 连续曲率圆角 | 1DM+ 18.2 | 1.2.1 | 2026-12-01 |
| [**QQ音乐弹窗拦截**](https://github.com/Xposed-Modules-Repo/io.github.freesol916.qqmusicnoremind) | 拦掉移动数据下反复弹的「流量提醒」，并触发「不再提醒」回调 | QQ音乐 20.9.0.8 | 1.0 | 2026-10-23 |

## 平时在鼓捣什么

- **逆向和 Hook。** 拆包，找总闸。改静态字段没用，下次一刷新就没了；得改在读取的那一层。
- **小屏界面。** 四英寸、八百乘四百八，能塞的东西就那么点。宁可把排版写死缓存起来，也不谝帧去量字——量一次抖一次。
- **跳端链路。** adb 反向端口、SMTC 取歌、WinForms 控制台、一键部署脚本。一个屏幕背后其实连着两台机器。
- **颜色。** 这套东西里最耗时的不是代码，是调色。顺带玩摄影和调色，看图的时间比看代码多。

## 有几件事得说清楚

- 都是自己设备上的改造。不刷别人的机，不分发固件，也不伪造服务端返回。
- 刷机先备份分区，这是底线。模块出事九成是作用域没勾对，不是模块写得烂。
- 每个仓库的 README 都写了原理、怎么验证、哪里会翻车。看完再装，比装完再来问我快。

<p align="center"><sub>这些东西的起点，是一台四英寸、大部分人早扔掉的小音箱。</sub></p>
