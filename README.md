# quark-debloat

一个脚本把 Windows 版夸克和夸克网盘精简到只剩核心：网盘的上传下载、浏览文件、分享链接，加上浏览器本身。其余的默认去掉，网盘窗口里的广告也在内，还没验证完的几项先做成选项。 Debloat Quark browser and Quark Netdisk 7.4.9.1045 on Windows down to the core (upload, download, file browsing, share links, the browser): everything else is blocked by default, the ads inside the netdisk window included, except a few blocks that are options until they are verified.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Platform: Windows](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-blue?style=flat)](#用法)
[![PowerShell 5.1+](https://img.shields.io/badge/PowerShell-5.1%2B-blue?style=flat)](#用法)
[![Tested: Quark 7.4.9.1045](https://img.shields.io/badge/Tested-Quark%207.4.9.1045-green?style=flat)](#版本支持)
[![Vendor edits: local only](https://img.shields.io/badge/Vendor%20edits-local%20only-blue?style=flat)](docs/how-it-works.md#改了哪些厂商文件)
[![Auto re-apply](https://img.shields.io/badge/Quark%20self--repair-auto%20re--apply-green?style=flat)](#自动重做)
[![Release](https://img.shields.io/github/v/release/SanJerry007/quark-debloat?style=flat)](https://github.com/SanJerry007/quark-debloat/releases)
[![Languages](https://img.shields.io/badge/Languages-%E4%B8%AD%E6%96%87%20%2F%20EN-blue?style=flat)](#english-summary)
[![Last commit](https://img.shields.io/github/last-commit/SanJerry007/quark-debloat?style=flat)](https://github.com/SanJerry007/quark-debloat/commits)
[![Stars](https://img.shields.io/github/stars/SanJerry007/quark-debloat?style=flat)](https://github.com/SanJerry007/quark-debloat/stargazers)

[中文](#quark-debloat) | [English](#english-summary)

---

给 Windows 版夸克做减法。夸克浏览器和夸克网盘桌面版是同一套程序，脚本跑一次两边都处理。

脚本只留核心功能：网盘的上传下载、浏览文件、分享链接，以及浏览器本身。核心之外的东西默认去掉，夸克对系统做的改动也算在内，比如以 SYSTEM 身份静默改写安装目录的更新器、右键菜单、「此电脑」入口和磁力链接管。某个功能你还想留，就加对应的 Keep 开关，比如 `-KeepTorrentMagnet` 让夸克继续接管磁力链。也有几项证据还不够，比如开机自启和关窗后常驻后台，要等上传下载和重启后的复查做完才改成默认，现在加开关才去掉。完整清单见下表。

网盘窗口里的广告和网盘界面本身装在同一个界面包 `app.asar` 里，所以脚本会在你的电脑上直接改这个包，只改决定广告显不显示的那几处代码和样式。两条底线不变：不解锁会员或付费功能，不改发往付款、收银、授权、登录接口的任何内容；改过的厂商文件也不放进仓库，仓库只发脚本，由脚本在本机对着原文件现改。其余动作只动服务的启动类型、计划任务、防火墙规则、注册表、夸克自己的配置开关和几个目录的权限。每一步都先记日志，可以原样撤销。装成自动模式后，每次登录和每 6 小时检查一遍，夸克或服务端把东西改回去了，就再改回来。原理、启动链和测试记录见 [docs/how-it-works.md](docs/how-it-works.md)。

只支持 7.4.9.1045 这一个版本，其他版本会被拒绝，见[版本支持](#版本支持)。

## 会去掉什么

| 功能 | 怎么处理 | 默认还是选项 |
|---|---|---|
| 后台更新器 QuarkUpdater（SYSTEM 服务，夸克一启动就被拉起，静默替换 `quark.exe`、删旧版本目录、定时打组件补丁） | 两个 1.0.0.21 服务改为禁用；`%ProgramFiles%\QuarkUpdater\QuarkUpdater\<版本>\updater.exe` 一律加出站防火墙规则 | 默认 |
| 更新器的唤醒计划任务 `\QuarkUpdaterSystem\...\QuarkUpdaterTaskSystem*` | 禁用 | 默认 |
| 更新器自己的更新程序 `QuarkUpdaterUpdate.exe` | IFEO 按文件名拦截 | 选项 `-BlockUpdaterSelfUpdate` |
| 程序内更新下载器（绕过更新器，把三百多 MB 的新版安装包下到 `%LOCALAPPDATA%\Quark\User Data\updates`，再弹更新提示） | 把这个目录换成同名的只读文件，再禁止当前用户改写、删除它或改它的权限 | 默认 |
| 资源管理器右键菜单里的夸克 AI、上传到夸克网盘、发送到手机、格式转换（Quark AI Context Menu） | CLSID 加入系统的 Shell Extensions 黑名单，删除菜单挂载项 | 默认，`-KeepContextMenu` 保留 |
| 网盘写的静态右键菜单 `Quark.*`（能绕过上面的黑名单） | 出现就删 | 默认，`-KeepContextMenu` 保留 |
| 桌面悬浮球 | 关掉它自己的开关 `floating_ball.settings` | 默认 |
| 剪贴板监听（登录后每复制一段文字，网盘都读一遍，找分享链接和磁力链） | 关掉网盘自己的开关 `clipboardForDownloadEnable` | 默认 |
| 网盘窗口里的广告：会员角标「首月低至¥6」、首页的备份推广卡、网盘工具里的 AI视频总结、录音纪要和快传、快传红点里的官方消息、侧栏底部的手机二维码、工具页的 AI 卡片、活动弹窗、Skill 上新弹窗、优惠券弹窗、快捷方式和桌面小组件的引导 | 改网盘界面包 `app.asar` 里决定它们显不显示的代码和样式，见[窗口内的广告](#窗口内的广告)。备份推广卡和快传红点这两处在真机上还没去掉，见[挡不住什么](#挡不住什么) | 默认 |
| 推广通知（右下角弹出的四类：备份推广「开启备份，解放本地内存」、复制群邀请链接后的入群提示、「获得会员加速机会」和「SVIP极速通道试用结束」） | 改 `app.asar` 里决定通知能不能弹的那一处，只拦这四类。下载、上传、转存、快传、分享、解压、转换这些通知照常，网盘的「其他通知」开关也不动 | 默认 |
| 注册进 Chrome 和 Edge 的原生消息宿主 `com.quark.hostclient`（让浏览器里的夸克 AI 扩展拉起夸克） | 删除 HKCU 和 HKLM 下的注册项 | 默认 |
| 同一个宿主的清单文件 | 换成同名空目录，注册项被写回也指不到东西 | 选项 `-BlockHostClientManifest` |
| 「此电脑」里的夸克网盘入口 | 关掉开关，删除命名空间注册项 | 默认，`-KeepThisPCEntry` 保留 |
| 开机自启 | 关掉网盘的开机自启开关 | 选项 `-NoAutoLaunch` |
| 关掉窗口后仍在后台运行 | 关掉浏览器的后台运行开关 | 选项 `-NoBackgroundMode` |
| 接管 .torrent 文件和 magnet: 链接 | 关掉两个接管开关，夸克下次启动时自己删掉关联 | 默认，`-KeepTorrentMagnet` 保留 |
| 第三方游戏加速器（带虚拟网卡驱动和证书工具） | 两个 exe 换成同名空目录 | 选项 `-BlockAccelerator` |
| 桌面小组件 | 两个 exe 换成同名空目录 | 选项 `-BlockDesktopWidget` |
| 约 1 GB 的 AI agent 运行时（Python、Node 和一批 pip 包，不用 AI 功能也会装） | 整个目录换成只读的同名空文件 | 选项 `-BlockAgentRuntime` |

一项该不该去掉，看它在不在核心功能里；证据等级决定怎么验证、怎么标注，也决定它现在是默认还是选项。在机器上看到的、厂商代码里写明的，都做成默认。证据只到推断或假设的六项（加速器、桌面小组件、`QuarkUpdaterUpdate.exe`、宿主清单、开机自启和后台运行开关），要在真机上做上之后，上传下载照常，重启后再查一遍也照常，才能改成默认。目前只做过一次检查：全部做上之后，网盘照常登录，文件列表能显示。上传下载和重启复查还没做，所以这六项先做成选项，见[测过什么](docs/how-it-works.md#测过什么)。

AI 运行时验证完也不会改成默认。去掉它要删约 1 GB 厂商文件，文件太大没法备份，按安全规则，删了留不下副本的动作只做成选项。唯一的例外是 `updates` 目录里夸克自己下载的待装安装包：删掉它就是这项拦截本身，所以目录换成占位文件时，里面的安装包一起删掉，不留副本。证据等级见 [docs/how-it-works.md](docs/how-it-works.md#证据等级)。

## 窗口内的广告

网盘窗口由界面包 `%ProgramFiles%\Quark\7.4.9.1045\Resources\app.asar` 画出来，广告位和文件列表、上传下载这些核心界面在同一个包里，外面没有开关能单独拦。脚本在夸克退出后改这个包里的五个界面文件，每一处只决定某个广告位画不画、某条推广通知弹不弹，夸克发给服务端的内容一点不变。

| 广告位 | 怎么去掉 |
|---|---|
| 网盘工具栏右上角的会员角标「首月低至¥6」「新人开通优惠」 | 用样式把整个会员入口藏起来，它的推广文案配置也不再读 |
| 首页的备份推广卡「本机备份尚未开启」「一键开启」 | 首页布局当作没有备份卡片，「网盘工具」卡片补上这个位置；备份功能还在侧栏。真机上这处改动还没生效 |
| 「网盘工具」卡片里的 AI视频总结、录音纪要、快传 | 卡片里只留回收站、PDF转换、图片转PDF |
| 快传的小红点 | 只数你自己设备发来的消息和转存更新，不再算官方账号的消息。真机上这处改动还没生效 |
| 侧栏底部的手机图标（悬停出 App 二维码） | 用样式藏起来 |
| 工具页上方的录音纪要、AI视频总结两张大卡片 | 用样式藏起来，下面的文档格式转换照常 |
| 活动弹窗（考试复习一类）、「网盘Skill功能上新」弹窗、传输页的优惠券弹窗、会员首页入口、快捷方式引导 | 网盘读服务端配置时跳过这些广告位的配置，弹窗就不会出现 |
| 桌面小组件的引导弹窗 | 引导读到的开关一律当作关 |
| 现在空着的活动位、横幅位（以后服务端随时能推内容进来） | 同样跳过它们的配置 |
| 右下角的推广通知：备份推广、入群提示、SVIP 极速下载的试用机会和试用结束 | 网盘判断一条通知能不能弹的那段代码先把这四类挡掉，其他通知还是按你的通知设置走 |

跳过配置的办法，是把这些配置名加进网盘自己的一份排除名单：网盘读服务端配置时本来就按这份名单丢掉一些键，厂商自己已经在里面放了 AI 工具列表和会员横幅。

名单里还加了几个会员弹窗和横幅的配置名（`pc_vip_first_modal_config`、`pc_vip_keep_modal_config`、`specific_channels_vip_popup`、`transport_popover_member_switch`、`cms_activity_banner_list`），只是预防：整个 `app.asar` 里没有任何代码读它们，所以这几项眼下什么都没挡，对应的弹窗见[挡不住什么](#挡不住什么)。备份配置 `pc_drive_backup_card` 不在名单里，它决定一键开启备份时默认备份哪些文件夹，是备份功能自己的配置，不是广告位。

`app.asar` 的末尾有一段元数据（`QMTA` 标记加一份页面清单），夸克启动时从文件最后几个字节读它，读不到网盘就起不来。改包里的文件时，新内容会接在这段元数据后面，把它挤到中间去，所以脚本另有一步：先让包里一个没人读的许可证文本条目指向这段元数据，最后一处改动再把这个条目接到文件末尾，元数据就又回到最后。同目录下还有一个一模一样的 `app_asar.dll`，夸克只在打不开 `app.asar` 时才去读它，脚本不碰。

真机上装好之后，网盘用改过的包照常打开，文件列表能显示。会员角标「首月低至¥6」「新人开通优惠」不见了，「网盘工具」卡片里的 AI视频总结、录音纪要、快传三项也没了。首页的备份推广卡和快传红点还在：这两处改动已经写进了包里，界面上却没变，原因还在查。侧栏的手机图标、工具页的卡片、各类弹窗和四类推广通知还没在屏幕上核对过。上传、下载和分享也还没用改过的包试过，装好后请自己试一次。

## Keep 开关

不想去掉某项，就在 `-Apply` 或 `-Install` 后面加它的开关，脚本会跳过对应的默认动作。

| 开关 | 保留什么 | 不加时的默认处理 |
|---|---|---|
| `-KeepContextMenu` | 资源管理器右键菜单里的整套夸克菜单，包括网盘写的静态右键菜单 `Quark.*`。「上传到夸克网盘」「使用夸克打开」「发送到手机」「格式转换」和 AI 那几项出自同一个扩展，只能一起留 | 整套拦掉，静态右键菜单一出现就删，右键里没有「上传到夸克网盘」，要在网盘窗口里点上传 |
| `-KeepThisPCEntry` | 夸克写进「此电脑」的夸克网盘入口 | 关掉夸克自己的开关，入口的注册项一出现就删 |
| `-KeepTorrentMagnet` | 夸克对 .torrent 文件和 magnet: 链接的接管 | 关掉两个接管开关，夸克下次启动时自己删掉关联 |

Keep 开关只决定这一次跳过哪些动作，以前做过的改动不会因此还原。想找回某个已经去掉的功能，先跑 `-Uninstall`，再带上它的开关重新 `-Install`。

另外七个开关是选项，加上才去掉对应的东西，见[开关](#开关)。

## 会保留什么

- 浏览器本体和夸克网盘：`quark.exe`、`quark_proxy.exe`、`quark.dll` 一个字节都不改，脚本里写死了这份核心文件清单，任何动作碰到它们都会被拒绝。网盘界面包 `app.asar` 只改广告那几处，见[窗口内的广告](#窗口内的广告)。文件列表、上传下载、分享、同步和登录状态都不动。
- `media_container.exe`：夸克一启动就拉起它，播放和截图要用。
- 问AI、agent、NodeService 这些 AI 组件：它们是夸克主程序的子进程，没有能单独关掉的开关。只有那 1 GB 运行时可以用 `-BlockAgentRuntime` 去掉。
- 进程内的遥测模块（`UTForPC.dll`、`Report.dll` 等）：加载在夸克自己的进程里，拆不开。
- Office 插件 DLL：只是放在 `%CommonProgramFiles%\Quark\drive`，没有注册进 Office，不会加载。

代价，以及对别的软件的影响：
- 更新器和程序内下载器都被挡住后，夸克的 Chromium 144 内核收不到安全更新。要更新，见[版本支持](#版本支持)。
- 资源管理器右键里不再有「上传到夸克网盘」，要在网盘里点上传。加 `-KeepContextMenu` 可以保留。
- 夸克不再接管磁力链和 .torrent。如果夸克原本是唯一的 magnet: 处理程序，点磁力链接会没有反应，直到别的软件接手；双击 .torrent 也不再进网盘的 BT 下载。加 `-KeepTorrentMagnet` 可以保留。
- 加了 `-NoBackgroundMode`，关掉夸克窗口时网盘的上传下载也跟着停。
- 加了 `-NoAutoLaunch`，开机不再自动启动夸克。

## 挡不住什么

**浏览器那一侧的推广。** 工具栏上假的「夸克搜题」扩展按钮、地址栏下拉里的千问输入法推广、网页工具提示、新标签页的 AI 助手弹窗和热搜、千问 App 的安装引导，读服务端配置的代码在 `quark.dll` 里，或者在压缩过的浏览器内置页面里，这一版还没找到能稳妥改掉的位置。服务端配置 `cms_config` 本身每次拉取都被整个覆盖，改了也留不住，脚本不碰它。

**网盘里还剩两处广告。** 首页的备份推广卡「本机备份尚未开启」和侧栏快传的小红点，改动已经写进 `app.asar`，网盘却照样显示，原因还在查，这一版先留着。

**会员购买弹窗。** 首开会员、续费挽留这类会员弹窗，传输页上的会员浮层，登录窗口里的横幅，网盘界面包里都找不到读它们配置的代码，应该是远端网页或压缩过的内置页面画出来的，这一版去不掉。脚本把它们的配置名加进了排除名单，只是预防，见[窗口内的广告](#窗口内的广告)。

**要你自己动手的设置。** 夸克自己的开关大多存在明文 JSON 里，脚本能直接改。下面这几项改不了，或者要你自己挑：

| 设置 | 为什么脚本不改 | 在哪里改 |
|---|---|---|
| 默认视频播放器（安装时 .mkv、.mov、.ts、.webm 被改成夸克） | Windows 用哈希保护这个选择（UserChoice），脚本写不进去；夸克的服务端配置让它每 300 秒检查一次，最多抢回 3 次 | Windows 设置 > 应用 > 默认应用，按文件类型改回你用的播放器 |
| 新标签页上推送来的图标（夸克日报、格式转换、AI PPT、网址导航） | 存在随账号同步的浏览器设置里，从外面改会和同步打架 | 在新标签页上把它们删掉 |
| 磁力链的处理程序 | 夸克放手之后，magnet: 可能没有处理程序，用哪个 BT 软件由你挑 | 装好 BT 软件后让它接管；Windows 11 也可以到「设置 > 应用 > 默认应用 > 按链接类型选择默认值」里给 MAGNET 选一个 |
| 右键菜单里的单项（只在加了 `-KeepContextMenu` 时有用） | 脚本默认整套拦掉；保留时想去掉其中几项，只能用夸克自己的设置，效果没测过 | 夸克网盘 > 设置 > 通用 > 本地右键菜单设置 |
| 桌面应用的位置权限（夸克和它的更新器都调用过 Wi-Fi 定位） | 这是全机开关，会影响所有桌面程序 | Windows 11：设置 > 隐私和安全性 > 位置 > 允许桌面应用访问你的位置；Windows 10：设置 > 隐私 > 位置 |

另外，夸克弹出「更新已就绪」之类的提示时，直接关掉，不要点更新。1.0.0 只禁止往 `updates` 目录里写，测试中夸克把整个目录删掉重建，几分钟内又下好了一个新版安装包；1.1.0 把这个位置换成了夸克删不掉的只读文件，所有者是 Administrators；真机上换好之后，夸克没再偷偷下载 7.5.x 的安装包。标题栏的「新版本」按钮要有安装包就绪才亮，换成占位文件后重启夸克，按钮应该就不再出现。如果还在，它是 `quark.dll` 画的，去掉它得改更新逻辑，脚本不做，只能留着。

**和夸克进程绑在一起的部分。** 进程内遥测（包括服务端要求上报的「是否在运行某些安全软件和电脑管家」）、AI 组件在 127.0.0.1:9128 的本机监听、浏览器那一侧的剪贴板网址识别。它们都在 `quark.dll` 里，没有单独的开关，防火墙也管不到本机回环。

## 用法

需要 Windows PowerShell 5.1 或更新的版本。`-Apply`、`-Install`、`-Uninstall` 要在管理员 PowerShell 里跑。从 [Releases](https://github.com/SanJerry007/quark-debloat/releases) 下载 `QuarkDebloat.ps1`，或者克隆本仓库。

动手前注意两件事：
1. **先完全退出夸克。** 关掉窗口不算，夸克默认会留在后台。从托盘图标选退出，或者在任务管理器里结束所有 `quark.exe`。界面包 `app.asar` 和几个设置文件只在夸克没运行时才改，夸克还开着时脚本会提示 WARN 并跳过这几项。
2. **在你自己的账户里打开管理员 PowerShell**（右键「以管理员身份运行」）。悬浮球、剪贴板、`updates` 目录这些改动落在当前账户的配置里。如果 UAC 要你输入另一个管理员账户的密码，这些改动会落到那个账户。

推荐直接装成自动模式（见[自动重做](#自动重做)）：

```powershell
# 精简一次，并保持下去（管理员 PowerShell，先退出夸克）
powershell -ExecutionPolicy Bypass -File .\QuarkDebloat.ps1 -Install
```

只想手动跑：

```powershell
# 先演练，只列出会改什么，什么都不改（不需要管理员）
powershell -ExecutionPolicy Bypass -File .\QuarkDebloat.ps1

# 真正执行一次（管理员 PowerShell）
powershell -ExecutionPolicy Bypass -File .\QuarkDebloat.ps1 -Apply

# 保留磁力链接管，另外关掉开机自启和后台运行
powershell -ExecutionPolicy Bypass -File .\QuarkDebloat.ps1 -Apply -KeepTorrentMagnet -NoAutoLaunch -NoBackgroundMode
```

演练会打印安装目录是怎么找到的、通过了哪项厂商身份校验（文件、签名、内容）、每一项计划改动，最后列出没加的开关：每个 Keep 开关会保留哪些默认动作，每个选项会多做什么。证据只到推断或假设、还没加开关的动作，单独列在 `Inactive` 下面，写明证据和打开它的开关。脚本可以反复执行，已经处理过的项显示 `SKIP`。

从 1.0.0 升级：`-DisableUpdaterTasks`、`-ReleaseTorrentMagnet`、`-KeepOffThisPC` 这三个开关没有了，它们的动作现在是默认；其余七个选项名字没变。用新脚本重新跑一次 `-Install`，以前加过的其他选项这次照样加上。

退出码：0 正常；1 有一步失败，或者 `-Uninstall` 留下了没还原的项；2 在改动之前就拒绝了（模式冲突、没有管理员权限、没装夸克、身份校验没过、版本不支持）。

### 开关

| 开关 | 作用 |
|---|---|
| `-KeepContextMenu` | 保留资源管理器右键菜单里的夸克菜单（包括「上传到夸克网盘」和 AI 那几项），网盘写的静态右键菜单 `Quark.*` 也不删。 |
| `-KeepThisPCEntry` | 保留「此电脑」里的夸克网盘入口。 |
| `-KeepTorrentMagnet` | 保留夸克对 .torrent 文件和 magnet: 链接的接管。 |
| `-NoAutoLaunch` | 关掉网盘的开机自启开关。关掉后夸克还会不会重写 Run 值没测过，任务管理器的「启动应用」可以兜底。 |
| `-NoBackgroundMode` | 关掉后台运行，最后一个窗口关掉时夸克应该就退出（还没测）。窗口一关，网盘的上传下载也会停。 |
| `-BlockHostClientManifest` | 把原生消息宿主的清单文件换成同名空目录（有备份），是删除注册项之外的第二层。 |
| `-BlockUpdaterSelfUpdate` | 用 IFEO 按文件名拦截 `QuarkUpdaterUpdate.exe`（更新器自己的更新程序）。 |
| `-BlockAccelerator` | 把 `components\accelerator\` 下的 `accelerator.exe`、`old_accelerator.exe` 换成同名空目录（有备份）。 |
| `-BlockDesktopWidget` | 把 `components\clouddrive_desktop_widget\` 下的两个 exe 换成同名空目录（有备份）。 |
| `-BlockAgentRuntime` | 把约 1 GB 的 AI agent 运行时目录换成只读空文件。要删厂商文件又没法备份，所以不是默认；撤销后夸克会重新下载。加上它之后网盘照常能登录、显示文件列表，问AI 等功能没测。 |

前三个是 Keep 开关，后七个是选项。`-NoAutoLaunch` 到 `-BlockDesktopWidget` 这六个证据只到推断或假设，上传下载和重启复查都过了才会改成默认；`-BlockAgentRuntime` 删了没法备份，一直是选项。

其他参数：

| 参数 | 作用 |
|---|---|
| `-InstallRoot <目录>` | 指定夸克安装目录，不自动查找。这个目录同样要通过厂商身份校验。 |
| `-Force` | 版本不在支持列表里也执行。不建议用。 |
| `-IgnoreUninspectable <进程名>` | 检查已加载模块时，跳过这些无法检查的进程。只对这一次运行有效。 |

## 自动重做

夸克会把一部分改动改回去：网盘每次启动按开关重写 .torrent 关联，服务端也可能把悬浮球打开；`quark.dll` 里还有检查并写入浏览器宿主注册项的代码（删掉后重启夸克，40 秒内没有写回）；夸克还会把 `updates` 目录删掉重建；修复或覆盖安装可能放回原版的 `app.asar`。`-Install` 就是为这个准备的：

1. 先执行一次 `-Apply`，没有失败项才继续。
2. 把脚本和这次用的开关复制到 `%ProgramData%\AppDebloat\quark`，这个目录只有管理员能改。
3. 注册计划任务 `QuarkDebloat-Watch`：每次登录时和每 6 小时，以你的身份、管理员权限、无窗口地跑一次 `-Auto`。

`-Auto` 只重新确认那些挡东西的动作。什么都没变时全部是 `SKIP`；有东西被改回去了，它就再改一次。完整输出在 `auto.log`，每次一行的摘要在 `history.log`，都在 `%ProgramData%\AppDebloat\quark`。如果夸克已经变成别的版本，`-Auto` 什么都不改，记一行 WARN，退出码 2。

改设置文件的几项（悬浮球、剪贴板和各个开关）和改 `app.asar` 的两项只在夸克没运行时做。夸克关掉窗口后默认还留在后台，所以使用中被改回的值，要等到某次检查刚好碰上夸克已退出才会改回来。想缩短这个间隔，就从托盘退出夸克，或者加 `-NoBackgroundMode`，窗口一关夸克应该就会退出（这一点还没测）。

脚本本身不会从网上自动更新，因为让一个管理员权限的任务执行网上下载的代码风险太大。新版本发布后，下载下来重新跑一次 `-Install` 即可。

```powershell
# 取消自动模式，并撤销脚本做过的所有改动（管理员 PowerShell，先退出夸克）
powershell -ExecutionPolicy Bypass -File .\QuarkDebloat.ps1 -Uninstall
```

装好后打开一次夸克网盘，确认能登录、文件列表能显示，再传一个小文件并下载回来，确认上传下载正常。

## 版本支持

只支持 7.4.9.1045。脚本从注册表的卸载项和 `quark.exe` 的文件版本读版本号，不在支持列表里时，`-Apply`、`-Install`、`-Auto` 都拒绝执行（退出码 2），演练照常能跑。这里的每一项都是对着这个版本查出来的：配置键名、版本目录、更新器服务名、组件路径，换个版本都可能变。不要用 `-Force` 在别的版本上硬跑，键名或路径一变，脚本可能报错，也可能什么都没挡住。

更新器和程序内下载器被挡住后，夸克会一直停在这个版本。想换版本：
1. 跑 `-Uninstall`，撤销所有改动。
2. 用夸克官方安装包或它自己的更新功能升级。
3. 用 [app-debloat](https://github.com/SanJerry007/app-debloat) 给新版本重新生成脚本。本仓库的脚本就是它生成的：它重新盘点安装、分析启动链和回装路径，再从一份 manifest 生成新的单文件脚本。

## 安全与撤销

- 只改一个厂商文件：网盘界面包 `app.asar`（它没有 Authenticode 签名），`quark.exe`、`quark.dll` 这些签名文件不动。改之前核对它的 sha256，和分析过的原文件对不上就报错，什么都不写。每改一次，先把改之前的整个文件备份一份（两次改动共约 550 MB），`-Uninstall` 逐字节还原。
- 不解锁会员或付费功能，不动限速，不改发往付款、收银、授权、登录接口的任何内容。改过的厂商文件不进仓库，仓库里只有脚本。
- 每项改动都先记日志再动手。`%ProgramData%\AppDebloat\quark\journal.jsonl` 记下每一项改之前和改之后的状态。删除注册表项之前先导出到同目录的 `regkeys\`，替换厂商文件之前先备份到 `backup\`，还原时校验哈希。
- `-Uninstall` 按日志倒序还原。每一项只在当前状态仍是脚本写下的样子时才还原，否则报 `CONFLICT` 并保持原样，不会盖掉你后来自己做的改动。有 WARN、CONFLICT 或失败时，日志和状态目录都保留，处理完再跑一次。
- 有两样东西删了不备份：`updates` 目录里的新版安装包，和 `-BlockAgentRuntime` 去掉的 AI 运行时（约 1 GB）。它们都是夸克能重新下载的厂商文件，`-Uninstall` 结束时会把它们单独列出来，说明这些文件没有备份。
- Keep 开关不会撤销以前的改动，只让这一次跳过对应的动作。要找回已经去掉的功能，用 `-Uninstall`。
- 脚本只在几个允许的位置改文件：夸克安装目录、`%LOCALAPPDATA%\Quark\User Data` 下点名的几个文件和目录、两个更新器目录。系统目录、核心文件和这些位置之外的路径一律拒绝，路径上有 junction 之类的重解析点也拒绝。

撤销步骤：
1. 完全退出夸克，在你自己账户的管理员 PowerShell 里跑 `-Uninstall`。它删掉计划任务和防火墙规则，恢复服务的启动类型，恢复删掉的注册表项、改过的开关和备份过的文件，把 `app.asar` 还原成原样，删掉 `updates` 位置上的占位文件。全部还原干净后，`%ProgramData%\AppDebloat\quark` 也一起删掉。
2. 如果报了 `CONFLICT`，说明那一项在脚本之后又被改过。按提示手动处理，或者用夸克官方安装包覆盖安装。

## 常见问题

**夸克网盘的桌面悬浮球怎么关？** 它由 `User Data\Default\Preferences` 里的 `browser.quark.floating_ball.settings` 控制，界面位置是夸克网盘 > 设置 > 通用 > 权限设置 > 桌面悬浮球。脚本在夸克退出时把它设成 false；装成自动模式后，被改回去也会再关掉。

**夸克怎么禁止自动更新？** 夸克有两条更新路。一条是 SYSTEM 身份的更新器 QuarkUpdater：夸克一启动就通过 COM 拉起它的服务，静默替换 `quark.exe`。脚本禁用这两个服务和唤醒任务，再给 `updater.exe` 加出站防火墙规则。另一条在 `quark.exe` 自己身上：它把完整的新版安装包下到 `User Data\updates`，再弹更新提示。脚本把这个目录换成同名的只读文件，并禁止你的账户删除或改写它，夸克就没地方放安装包了。代价是收不到安全更新。

**`User Data\updates` 里那个几百 MB 的 exe 是什么，能删吗？** 是夸克自己下载的新版完整安装包（测试时是 7.5.x），带阿里巴巴的数字签名。能删。脚本默认连目录一起删掉，换成一个删不掉的同名只读文件，之后夸克就没再下载过。

**右键菜单里的夸克 AI、上传到夸克网盘怎么去掉？** 这个菜单来自 `quarkshellext.dll`，CLSID 是 `{99D4E39A-EA7F-453E-9488-58C56BBF7B98}`。夸克设置里的开关只是在当前用户下给挂载项加一个后缀，系统级的挂载项还在。脚本把这个 CLSID 加入 Shell Extensions 黑名单，资源管理器从此不加载它。想留着右键上传，加 `-KeepContextMenu`，整套菜单都会留下。

**点磁力链接没反应了？** 脚本默认让夸克放弃 .torrent 和 magnet: 的接管，夸克下次启动时会自己删掉关联。如果之前只有夸克能打开磁力链，现在就没有程序接手了。装一个 BT 软件让它接管，或者重新 `-Install` 时加上 `-KeepTorrentMagnet`。

**网盘首页的推广弹窗和会员弹窗能去掉吗？** 部分能。活动弹窗、Skill 上新、传输页的优惠券弹窗、快捷方式引导这些，网盘读服务端配置时脚本让它跳过对应的配置，弹窗就不再出现；会员角标、「网盘工具」里的 AI 项这类写死在界面里的，改界面代码或样式去掉，见[窗口内的广告](#窗口内的广告)。首页的备份推广卡和快传红点也改了，但真机上还没生效。首开会员、续费挽留这类会员购买弹窗、传输页的会员浮层和登录窗口的横幅去不掉：网盘界面包里没有读它们配置的代码，脚本把配置名加进排除名单只是预防。浏览器那一侧的推广暂时也去不掉。

**为什么关掉窗口后夸克还在后台？** 夸克默认开着「关闭夸克后继续运行后台应用」，主窗口关掉后还有十几个 `quark.exe` 进程在跑。到夸克网盘 > 设置 > 通用 > 权限设置里关掉，或者加 `-NoBackgroundMode`。关掉后，窗口一关上传下载也会停。

**为什么 .mkv 之类的视频总被夸克打开？** 夸克安装时把 .mkv、.mov、.ts、.webm 的默认程序改成了自己，服务端配置还让它每 300 秒检查一次，最多抢回 3 次。Windows 用哈希保护这个选择，脚本改不了。到 Windows 设置 > 应用 > 默认应用里改回去；如果又被抢回，再改一次。

**夸克为什么在 Chrome 和 Edge 里注册了东西？** 那是原生消息宿主 `com.quark.hostclient`，让浏览器里的夸克 AI 扩展能启动夸克。没装那个扩展，注册项也照样在。脚本默认删掉注册项；加 `-BlockHostClientManifest` 再把清单文件换成同名空目录，注册项被写回也用不了。

**会不会把网盘弄坏，影响登录和上传下载？** 核心文件在脚本里受保护，任何动作碰到都会被拒绝；登录、会员、限速相关的东西一概不碰。1.0.0 的动作全部做上后，网盘照常登录，首页和文件列表都能显示。1.1.0 还要改网盘界面包 `app.asar`，真机上用改过的包打开网盘，照常登录、文件列表能显示；上传、下载和分享还没用它试过，装好后传一个小文件、下载回来、建一个分享链接。出了问题就 `-Uninstall`，`app.asar` 会逐字节还原。先不加参数跑一次演练，看清会改什么再执行，所有改动都能用 `-Uninstall` 还原。

**夸克浏览器和夸克网盘要分别跑吗？** 不用。两者是同一套安装：同一个 `quark.exe`，网盘是用 `--brand-clouddrive` 打开的一个标签页，只是在「应用」列表里有两个卸载项。跑一次就都处理了。

搜索关键词：夸克 去广告、夸克网盘 精简、夸克 禁止自动更新、夸克 悬浮球 关闭、夸克 右键菜单 删除、夸克 后台运行、夸克 剪贴板 监听、夸克 磁力链 接管、QuarkUpdater 禁用、Quark debloat、Quark Netdisk remove updater、disable Quark auto update。

## 相关项目

- [sogou-ime-debloat](https://github.com/SanJerry007/sogou-ime-debloat)：同样的思路，处理 Windows 版搜狗输入法。
- [app-debloat](https://github.com/SanJerry007/app-debloat)：生成本仓库脚本的 skill。它给一个流氓 Windows 软件理清启动链、开关和回装路径，再从 manifest 生成单文件脚本。

## 说明

- 本项目与阿里巴巴、夸克无关。脚本只修改你自己电脑上已安装的软件。
- 仓库里没有任何账号信息、密钥或从别人电脑上拿来的数据。
- 仅供在自己的电脑上个人使用。
- 风险自负。

---

## English Summary

A PowerShell script that keeps only the core of Quark browser and Quark Netdisk 7.4.9.1045 on Windows (both are one install): netdisk upload and download, file browsing, share links, and the browser itself. Everything else is blocked by default, Quark's own changes to the system and the ads inside the netdisk window included, except a few blocks that stay options until they are verified. By default it disables the updater services `QuarkUpdaterService1.0.0.21` and `QuarkUpdaterInternalService1.0.0.21` and their wake tasks, adds an outbound firewall rule for every `updater.exe` under `%ProgramFiles%\QuarkUpdater\QuarkUpdater\<version>\`, replaces `%LOCALAPPDATA%\Quark\User Data\updates` (where `quark.exe` stages a full newer installer on its own) with a read-only file the user cannot delete, blocks the shell extension `{99D4E39A-EA7F-453E-9488-58C56BBF7B98}`, deletes static `Quark.*` shell verbs, turns off Quark's own switches for the floating ball, the clipboard watcher, the This PC entry and .torrent and magnet: takeover, and deletes `NativeMessagingHosts\com.quark.hostclient`. The ads inside the netdisk window (VIP badge, AI and 快传 entries in the tools card, the phone QR icon, the AI cards on the 工具 page, activity, skill, coupon, shortcut and widget popups, and the empty activity slots) are removed by editing the netdisk UI archive `app.asar` on your machine, pinned to its sha256 and backed up first; no edit unlocks a paid feature or touches payment, cashier, license or login requests, and no modified vendor file is published. The same archive edit mutes four promo notification types (the backup upsell, the group invite prompt after copying an invite link, the SVIP speed-up trial offer and its end notice); every other notification and the netdisk's 其他通知 switch are left alone. A few VIP popup and banner config keys are also added to the netdisk's exclusion list, as a precaution only: nothing in `app.asar` reads them. On a real install the netdisk opens with the edited archive and lists its files, and the VIP badge and the AI and 快传 tiles are gone; the edits for the backup upsell card on the home page and the official-channel 快传 red dot are written but have not taken effect yet (under investigation). With `updates` replaced by the placeholder, Quark stopped its silent 7.5.x installer downloads.

Keep switches skip a default block to keep one feature: `-KeepContextMenu` (the Explorer right-click menu, including the right-click upload and static `Quark.*` verbs), `-KeepThisPCEntry` and `-KeepTorrentMagnet`. Side effects of the defaults: when Quark was the only magnet: handler, magnet links open nothing until another app claims them, and there is no right-click upload. Seven blocks are options. Six have `inferred` or `hypothesis` evidence and stay options until the core checks pass with them applied, after apply and after a reboot, upload and download included; so far one test install with all of them applied showed the netdisk signed in with its file list, and nothing more: `-NoAutoLaunch`, `-NoBackgroundMode` (netdisk transfers then stop when the last Quark window closes), `-BlockHostClientManifest`, `-BlockUpdaterSelfUpdate` (IFEO on `QuarkUpdaterUpdate.exe`), `-BlockAccelerator` and `-BlockDesktopWidget` (placeholders for the third-party accelerator and the desktop widget). `-BlockAgentRuntime` replaces the 1 GB AI agent runtime with a placeholder and stays an option for good: it deletes vendor files too large to back up, and such a block is not a default. The one exception is the installer Quark stages in `updates` on its own: emptying that folder is the block itself.

Run `QuarkDebloat.ps1` for a dry run, then `-Install` (or a one-off `-Apply`) from an elevated PowerShell on your own account, with Quark fully closed (exit it from the tray icon). `-Install` copies the script to the admin-only `%ProgramData%\AppDebloat\quark` and registers the task `QuarkDebloat-Watch`, which re-applies the blocks at every logon and every 6 hours; `-Uninstall` replays the journal in reverse and restores each original only where the current state is still what the script wrote. A Keep switch does not undo an earlier run: use `-Uninstall`, then `-Install` with the switch. Only version 7.4.9.1045 is supported; other versions are refused, and a new script can be generated with [app-debloat](https://github.com/SanJerry007/app-debloat). It cannot yet remove the backup upsell card and the 快传 red dot (see above), and it cannot remove the VIP purchase popups, the member popover on the transfers page and the login-window banners (no code in `app.asar` reads their configs), the browser-side promos (the fake 夸克搜题 toolbar extension, the address bar 千问输入法 promo, new tab page dialogs and pushed tiles), the default video player takeover (change it in Windows Settings > Apps > Default apps) or in-process telemetry, and Quark's Chromium 144 engine gets no security updates while the updater is blocked. Not affiliated with Alibaba or Quark.
