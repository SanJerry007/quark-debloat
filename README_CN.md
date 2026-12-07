# 夸克浏览器和夸克网盘精简脚本

[English](README.md) | **简体中文**

这个 Windows PowerShell 脚本可以拦住夸克浏览器的静默更新，去掉夸克网盘里的部分推广。改完后仍能打开网盘、浏览文件列表。

[![发布版本](https://img.shields.io/github/v/release/SanJerry007/quark-debloat)](https://github.com/SanJerry007/quark-debloat/releases/latest)
[![Built with app-debloat](https://img.shields.io/badge/Built%20with-app--debloat-blue?style=flat)](https://github.com/SanJerry007/app-debloat)

## 快速开始

1. 下载并解压 [quark-debloat-1.2.0.zip](https://github.com/SanJerry007/quark-debloat/releases/download/v1.2.0/quark-debloat-1.2.0.zip)。两个启动器都调用同一文件夹里的 PowerShell 脚本。
2. 想先看看会改什么，在解压目录打开 PowerShell，运行 `powershell -ExecutionPolicy Bypass -File .\QuarkDebloat.ps1`。预览不需要管理员权限。
3. 双击 `一键去广告.cmd`，用自己的 Windows 账户批准管理员权限。按提示选要保留的功能，直接回车就用默认设置。脚本会先关掉夸克，改完再打开。之后每次登录和每隔六小时，计划任务都会检查一次。
4. 想撤销时，双击 `撤销.cmd` 并批准管理员权限。脚本会还原备份过的文件和设置。清掉的更新安装包，以及手动选择删除的 AI 运行时，需要夸克重新下载。

如果只想执行一次，从托盘退出夸克，在管理员 PowerShell 里运行 `powershell -ExecutionPolicy Bypass -File .\QuarkDebloat.ps1 -Apply`。所有开关见[命令行用法](docs/how-it-works.md#命令行用法)。

## 默认改动和保留开关

| 默认改动 | 使用时有什么变化 | 想保留时用哪个开关 |
|---|---|---|
| 拦住更新器和待安装的更新包 | Chromium 内核也收不到自动安全更新 | 无 |
| 去掉夸克右键菜单 | 右键菜单里的夸克 AI、上传到夸克网盘等入口消失 | `-KeepContextMenu` |
| 去掉「此电脑」里的夸克网盘 | 资源管理器里少一个网盘入口 | `-KeepThisPCEntry` |
| 关闭种子文件和磁力链接的接管 | 需要其他软件接手才能打开 | `-KeepTorrentMagnet` |
| 关闭悬浮球和剪贴板监听，移除浏览器原生消息宿主 | 夸克不再提供这几项桌面和浏览器集成 | 无 |
| 修改本机的网盘界面包 | 针对会员角标、推广卡片、活动弹窗和四类推广通知 | 无 |

## 实际测过什么

夸克 7.4.9.1045 用改过的界面包启动后，网盘能打开，文件列表能显示。会员角标消失了，「网盘工具」里的 AI 视频总结、录音纪要和快传三项也消失了。首页的备份推广卡和快传红点还在。改包后尚未验证上传、下载、分享链接和重启后的效果。[实测记录](docs/how-it-works.md#测过什么)

其他 7.4 版本可以执行与版本无关的改动。只有界面包的哈希匹配时，脚本才会修改它。7.4 以外的版本会拒绝执行改动。[版本支持](docs/how-it-works.md#碰上新版本)

## 该用哪个工具？

| 工具 | 适用场景 | 具体做法 |
|---|---|---|
| 夸克精简脚本 | 继续用夸克，去掉网盘里的部分推广 | 修改夸克本机的网盘界面包，拦住更新器 |
| [PopKiller](https://github.com/lmg325586/PopKiller#功能特性) | 关掉多个 Windows 软件反复弹出的窗口 | 按进程名、窗口标题等条件匹配弹窗 |
| [Win11Debloat](https://github.com/Raphire/Win11Debloat#win11debloat) | 精简 Windows 10 或 11 系统 | 移除选定的预装应用，也可以关闭 Windows 遥测 |

## 致谢与引用

本脚本内嵌 MIT 许可的 app-debloat 引擎 1.8.1。想让 AI 助手给其他 Windows 软件生成精简脚本，可以按[安装说明](https://github.com/SanJerry007/app-debloat#install)装上 app-debloat 技能。

本项目与阿里巴巴、夸克无关。[引用信息](CITATION.cff) · [MIT 许可](LICENSE)
