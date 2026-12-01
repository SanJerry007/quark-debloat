# Changelog

## [1.1.0] - 2026-11-30

Keep only the core. The core is Quark Netdisk upload and download, browsing files, share links and the browser itself; everything outside it is blocked by default, Quark's own changes to the system included, except blocks still waiting for verification, which stay options. This release also removes the ads inside the netdisk window, by editing the netdisk UI archive on your own machine. Still supports Quark and Quark Netdisk 7.4.9.1045 only.

### Changed

- Whether a block should go depends on the core, not on its evidence level; evidence decides how the block is verified and labeled and when it can be a default. `observed` and `anchored` blocks outside the core are defaults, a trade-off included when a Keep switch avoids it. An `inferred` or `hypothesis` block stays an option until the core checks pass on a real install with it applied, after apply and after a reboot, a real upload and download included; the dry run then names those checks.
- Now defaults (were options): disabling the updater wake tasks (was `-DisableUpdaterTasks`), releasing .torrent and magnet: (was `-ReleaseTorrentMagnet`) and removing the This PC entry (was `-KeepOffThisPC`).
- Still options, names unchanged: `-NoAutoLaunch`, `-NoBackgroundMode`, `-BlockHostClientManifest`, `-BlockUpdaterSelfUpdate`, `-BlockAccelerator` and `-BlockDesktopWidget`. Their evidence is `inferred` or `hypothesis`, and so far they passed one check only: with every block applied, the netdisk signed in and showed its file list. Upload, download and a recheck after a reboot have not run.
- `-BlockAgentRuntime` stays an option for good: it deletes about 1 GB of vendor files that are too large to back up, and a block that keeps no copy is not a default. The one exception is emptying `User Data\updates`: the installer Quark staged there on its own is deleted without a copy, and deleting it is the block itself.

### Added

- Keep switches, each skipping the default blocks that remove one feature: `-KeepContextMenu` (the Explorer right-click menu, including the right-click upload and static `Quark.*` verbs), `-KeepThisPCEntry` and `-KeepTorrentMagnet`.

### Removed

- The switches `-DisableUpdaterTasks`, `-ReleaseTorrentMagnet` and `-KeepOffThisPC`: their actions are defaults now. To upgrade, run `-Install` again with the 1.1.0 script, passing the other options you used before and a Keep switch for each feature you want to keep.

### Side Effects of the New Defaults

- When Quark was the only magnet: handler, magnet links open nothing until another app claims them, and a double-clicked .torrent no longer goes to the netdisk BT download. `-KeepTorrentMagnet` avoids this.
- The Explorer right-click menu has no Quark entries, so there is no right-click upload. `-KeepContextMenu` avoids this.
- A Keep switch passed later does not undo an earlier run; use `-Uninstall`, then `-Install` with the switch.

### Update Folder

- `User Data\updates`, where `quark.exe` stages a full newer installer on its own, is now replaced by a read-only file of the same name, created by the elevated script (so its owner is Administrators), and the current user is denied write, delete and permission changes on it. In 1.0.0 the folder only carried a write deny: Quark deleted the empty folder, made a new one and staged a newer installer within minutes. A user-level process can no longer clear the read-only bit or delete the file; in testing every delete path failed and only a rename went through. If that happens, the next watch run puts a new file in place.
- On a real install the placeholder held: Quark stopped the silent 7.5.x installer downloads it kept making under 1.0.0.
- Upgrading from 1.0.0 takes away the old write deny first, because that deny also binds the elevated script and would keep it from replacing the folder.
- The 新版本 title-bar button shows when a staged installer is ready; with nothing staged it should not come back after a restart. It is drawn by native code, and hiding it directly would mean editing update logic, so if it stays it is a residual.

### In-Window Ad Removal

The netdisk window is drawn by `Resources\app.asar`, which holds the core UI and the ad slots together. The new default action `netdisk-ui-ads` edits five UI entries of that archive in place, plus one licence-text entry explained below. Each change only decides whether an ad slot is drawn or a promo notification shows; nothing the client sends to Quark's servers changes.

| Slot | How It Is Removed |
|---|---|
| VIP badge 首月低至¥6 / 新人开通优惠 in the netdisk toolbar | The member entrance `.pc-member-entrance` is hidden by CSS, and its promo text config `cloud_member_boot_upgrade_entrance` is dropped |
| Backup upsell card 本机备份尚未开启 / 一键开启 on the home page | The home card layout treats backup as unavailable, so the 网盘工具 card takes its slot; backup stays in the sidebar. Not effective yet on a real install (see Known Limitations) |
| AI视频总结, 录音纪要 and 快传 in the 网盘工具 card | The card lists 回收站, PDF转换 and 图片转PDF only |
| 快传 red dots | The dot counts unread messages from your own devices and saved-share updates, no longer the official vendor channel. Not effective yet on a real install (see Known Limitations) |
| Phone icon with the app QR code at the bottom of the sidebar | Hidden by CSS |
| 录音纪要 and AI视频总结 cards on the 工具 page | Hidden by CSS; the document converters stay |
| Activity modal (exam promotions and similar) | Its server config `pc_modal_activity` is dropped where the netdisk reads the server config |
| 网盘Skill功能上新 popup | `pc_clouddrive_skill_update_note` dropped |
| Download coupon modal and member home entrance | `cms_quark_member_down_coupon_modal` and `cms_quark_member_home_entrance` dropped |
| Shortcut guide and desktop widget guide | `pc_clouddrive_shortcut_config` dropped, and the widget guide reads its switch as off |
| Activity and banner slots that are empty today | `pc_new_activity_entry2024`, `pc_left_activity`, `pc_notify_activity`, `operation_banner`, `pc_cloudtab_activity`, `pc_recenttab_activity` and `pc_uploadtab_activity` dropped, so a later push stays out of the netdisk |
| VIP modal and banner configs (precaution only) | `pc_vip_first_modal_config`, `pc_vip_keep_modal_config`, `specific_channels_vip_popup`, `transport_popover_member_switch` and `cms_activity_banner_list` are added to the list too, but no code in `app.asar` reads them, so this removes nothing today (see Residuals) |
| Promo notifications (the backup upsell, the group invite prompt after copying an invite link, the SVIP speed-up trial offer and its end notice) | The netdisk's notification check returns false for these four types first; every other notification still follows your notification settings, and the 其他通知 switch is not touched |

The server config keys are dropped by adding them to a list the netdisk already uses to leave keys out of what it reads (the vendor's own list already holds `ai_tool_data` and `member_win_banner_info`). `pc_drive_backup_card` is not added: it is the backup feature's own config, which decides the folders a default backup turns on, not an ad slot.

The 其他通知 switch is left alone because it covers every notification without its own row in the netdisk settings: besides the promo ones, that includes browser and speed-up download finished or failed, 转存 finished or failed, 快传 receive, share save and update, unzip and convert. Turning it off would mute those too.

`app.asar` ends with a metadata block (`QMTA` plus a page registry) that Quark reads from the last bytes of the file at start. Rewriting entries appends their new bytes after that block, so a second default action, `netdisk-asar-footer`, first points one unused licence-text entry at the block; the last edit then appends that entry, and the block is at the end of the file again. The twin `Resources\app_asar.dll`, which Quark opens only when `app.asar` cannot be opened, is not changed.

### Vendor Edits

- The 1.0.0 rule "no binary patching" is replaced: the script may now edit vendor files on your machine, at run time, when that is what removes an ad. This release edits only `app.asar`, which carries no Authenticode signature; `quark.exe` and `quark.dll` are not changed.
- Two limits stay. No edit unlocks a paid or VIP feature or changes any field sent to payment, cashier, license or login endpoints. Modified vendor files are never published: this repository ships only the script, which makes each edit from the original it finds.
- Every edit is pinned to the sha256 of the analysed `app.asar`. A different build is refused with a drift error and nothing is written. The bytes before each edit are kept in `%ProgramData%\AppDebloat\quark\backup` (about 550 MB for the two edits), and `-Uninstall` puts `app.asar` back byte for byte.
- The edits wait while `quark.exe` runs, as the settings files do: exit Quark from the tray icon first.

### Residuals

- Browser-side promos stay: the fake 夸克搜题 toolbar extension, the 千问输入法 promo in the address bar dropdown, the web tool tips, the new tab page's AI agent dialog, search box skills and hot queries, and the Qianwen app install guide. They are read by native code in `quark.dll` or by compressed WebUI pages, and no edit site for them is pinned down yet.
- The pushed new tab tiles (夸克日报, 格式转换, AI PPT, 网址导航) live in synced browser preferences; delete them on the new tab page.
- The VIP purchase popups (first-month and keep-subscribing offers), the member popover on the transfers page and the banners in the login window: no code in `app.asar` reads their configs, so they are probably drawn by a remote page or a compressed built-in page; not traced, and they stay.
- Pages Quark opens when you click something (member center, phone app download, AI tool pages) are not ads and are left as they are.
- The 新版本 button, if it stays after a restart (see above).

### Tested on a Real Install

- With the 1.1.0 defaults applied, the netdisk opens with the edited `app.asar` and lists files. Gone on screen: the 首月低至 / 新人开通优惠 badge, and the AI视频总结, 录音纪要 and 快传 tiles in the 网盘工具 card.
- `User Data\updates` is a read-only file owned by Administrators, and no newer installer has been staged since (see Update Folder).

### Known Limitations

- Two in-window slots are not gone yet: the backup upsell card 本机备份尚未开启 on the home page and the 快传 red dot in the sidebar. Their edits are written into `app.asar`, but the netdisk still shows both. The cause is under investigation.
- Not seen on screen yet: the phone QR icon, the 工具 page cards, the popups and the four muted promo notifications (they fire only after folder sniffing, a speed-up trial or a copied invite link). A download finished while the window is minimized should still show its notice.
- Upload, download, share links and a recheck after a reboot have not run with the edited archive. Run them after installing; `-Uninstall` puts `app.asar` back byte for byte.

## [1.0.0] - 2026-11-25

First public release. Supports Quark and Quark Netdisk 7.4.9.1045 only; other versions are refused.

### Default Actions

- Disable the updater services `QuarkUpdaterService1.0.0.21` and `QuarkUpdaterInternalService1.0.0.21`.
- Add an outbound firewall rule for every `updater.exe` under `%ProgramFiles%\QuarkUpdater\QuarkUpdater\<version>\`.
- Empty `%LOCALAPPDATA%\Quark\User Data\updates`, where `quark.exe` stages a full newer installer on its own, and deny the current user write access to it.
- Block the Explorer shell extension `{99D4E39A-EA7F-453E-9488-58C56BBF7B98}` (Quark AI Context Menu) and delete its handler keys.
- Delete static `Quark.*` verbs under `HKCU\Software\Classes\*\shell` and `Directory\shell` whenever they appear.
- Turn off the floating ball (`browser.quark.floating_ball.settings`) and the netdisk clipboard watcher (`clipboardForDownloadEnable`).
- Delete the native messaging host `com.quark.hostclient` for Chrome and Edge (HKCU and HKLM).

### Options

`-DisableUpdaterTasks`, `-BlockUpdaterSelfUpdate`, `-BlockAccelerator`, `-BlockDesktopWidget`, `-ReleaseTorrentMagnet`, `-KeepOffThisPC`, `-NoAutoLaunch`, `-NoBackgroundMode`, `-BlockAgentRuntime`, `-BlockHostClientManifest`.

### Modes

Dry run by default, `-Apply`, `-Install` (re-applies at every logon and every 6 hours through the task `QuarkDebloat-Watch`), `-Uninstall` (replays the journal in reverse).
