# quark-debloat

把 Windows 版夸克和夸克网盘精简到只剩核心，双击一次就好，随时能撤销。
Keep only the core of Quark browser and Quark Netdisk on Windows: one double-click, fully reversible.

[![Release](https://img.shields.io/github/v/release/SanJerry007/quark-debloat?style=flat)](https://github.com/SanJerry007/quark-debloat/releases)
[![Tested: Quark 7.4.9.1045](https://img.shields.io/badge/Tested-Quark%207.4.9.1045-green?style=flat)](docs/how-it-works.md#碰上新版本)
[![Platform: Windows 10/11](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-blue?style=flat)](#快速开始)
[![Built with app-debloat](https://img.shields.io/badge/Built%20with-app--debloat-blue?style=flat)](https://github.com/SanJerry007/app-debloat)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

[中文](#quark-debloat) | [English](#english)

夸克浏览器和夸克网盘是同一套安装，脚本跑一次两边都处理。留下的是网盘的上传下载、浏览文件、分享链接和浏览器本身，其余默认去掉。

- 挡住以 SYSTEM 身份静默改写安装目录的更新器，以及夸克自己偷偷下载的新版安装包。
- 去掉右键菜单、「此电脑」入口、桌面悬浮球、剪贴板监听和磁力链接管。
- 在本机改网盘界面包 `app.asar`，去掉窗口里的会员角标、AI 推广卡、活动弹窗和推广通知。不解锁付费功能，改过的厂商文件不进仓库。
- 每一步先记日志，`撤销.cmd` 能原样还原。自动守护在每次登录和每 6 小时检查一遍，被改回去就再改回来。

## 快速开始

1. 到 [Releases](https://github.com/SanJerry007/quark-debloat/releases) 下载 `QuarkDebloat-v<版本号>.zip`，解压到任意文件夹。
2. 双击 `一键去广告.cmd`，弹窗问是否允许时点「是」。
3. 窗口列出三项可以保留的功能，输入编号回车；直接回车或 15 秒不动就是都不留。脚本会先关掉夸克，改完再打开。

想恢复原样，双击同一文件夹里的 `撤销.cmd`。两个 .cmd 只运行旁边的 `QuarkDebloat.ps1`，不联网。命令行用法、演练和另外七个选项见 [docs/how-it-works.md](docs/how-it-works.md#命令行用法)。

## 默认去掉什么

| 内容 | 默认处理 | 想保留 |
|---|---|---|
| 更新器 QuarkUpdater 和它的唤醒任务 | 服务禁用、任务禁用、`updater.exe` 出站拦截 | 无 |
| 程序内更新下载（`User Data\updates`） | 换成删不掉的只读占位文件 | 无 |
| 右键菜单（夸克 AI、上传到夸克网盘等） | 整套拦掉，静态 `Quark.*` 菜单出现就删 | `-KeepContextMenu` |
| 「此电脑」里的夸克网盘入口 | 关开关、删注册项 | `-KeepThisPCEntry` |
| .torrent 和 magnet: 接管 | 关掉两个接管开关 | `-KeepTorrentMagnet` |
| 桌面悬浮球、剪贴板监听 | 关掉夸克自己的开关 | 无 |
| 浏览器原生消息宿主 `com.quark.hostclient` | 删除注册项 | 无 |
| 网盘窗口里的广告和四类推广通知 | 改 `app.asar` 里决定显示与否的那几处 | 无 |

开机自启、后台常驻、加速器、桌面小组件等六项还在验证，约 1 GB 的 AI 运行时删了没法备份，这七项都做成选项，加开关才去掉。完整清单和证据见 [docs/how-it-works.md](docs/how-it-works.md#完整清单)。

## 局限

- 只测过 7.4.9.1045。别的 7.4.x 上其余拦截照常，窗口内去广告要等新脚本；7.4 以外拒绝执行。
- 更新被挡住后，Chromium 144 内核收不到安全更新。
- 首页备份推广卡和快传红点还在；会员购买弹窗、浏览器侧推广、进程内遥测去不掉。
- 去掉磁力链接管后，如果夸克是唯一的处理程序，点磁力链接会没反应，直到别的软件接手。

## 致谢与引用

`QuarkDebloat.ps1` 用到的分析方法、引擎和脚本生成器都来自 [app-debloat](https://github.com/SanJerry007/app-debloat)（app-debloat 引擎 1.8.1）。生成的脚本内嵌 app-debloat 引擎（MIT 许可），保留了它的版权声明；本仓库同样采用 MIT 许可。引用本仓库请用 [`CITATION.cff`](CITATION.cff)，里面也引用了 app-debloat。

同样思路的还有 [sogou-ime-debloat](https://github.com/SanJerry007/sogou-ime-debloat)。

## 许可

[MIT](LICENSE)。本项目与阿里巴巴、夸克无关，只修改你自己电脑上已安装的软件，风险自负。

---

## English

Quark browser and Quark Netdisk are one install, and one run handles both. It keeps netdisk upload, download, file browsing, share links and the browser itself; everything else is blocked by default.

- Blocks the SYSTEM updater that silently rewrites the install folder, and the in-app downloader that stages newer installers.
- Removes the Explorer context menu, the This PC entry, the floating ball, clipboard watching and the torrent and magnet takeover.
- Edits the netdisk UI archive `app.asar` on your machine to drop the member badge, AI promo cards, campaign popups and promo notifications. No paid feature is unlocked and no vendor file is shipped.
- Journals every change; `撤销.cmd` restores it. A watch task re-applies the blocks at every logon and every 6 hours.

### Quick Start

Download `QuarkDebloat-v<version>.zip` from [Releases](https://github.com/SanJerry007/quark-debloat/releases), unzip it anywhere and double-click `一键去广告.cmd`. Approve the admin prompt, pick any of the three Keep switches (`-KeepContextMenu`, `-KeepThisPCEntry`, `-KeepTorrentMagnet`) or press Enter to keep none. Undo with `撤销.cmd`. Command-line use and the seven options are in [docs/how-it-works.md](docs/how-it-works.md#命令行用法) (Chinese).

### Limitations

Tested on 7.4.9.1045 only. Other 7.4 builds keep every block except the in-window ad removal, which waits for a new script; versions outside 7.4 are refused. The Chromium 144 engine gets no security updates while the updater is blocked. The backup upsell card, the 快传 red dot, VIP purchase popups, browser-side promos and in-process telemetry remain.

### Acknowledgements and Citation

The analysis method, the engine and the script generator behind `QuarkDebloat.ps1` come from [app-debloat](https://github.com/SanJerry007/app-debloat) (app-debloat engine 1.8.1). The generated script embeds the app-debloat engine (MIT) and keeps its notice; this repo is MIT as well. To cite this repo, use [`CITATION.cff`](CITATION.cff), which also cites app-debloat.

### License

[MIT](LICENSE). Not affiliated with Alibaba or Quark. It only changes software installed on your own machine; use at your own risk.
