# HX Bucket for Scoop

[![Tests](https://github.com/bgzolab/hx-scoop/actions/workflows/ci.yml/badge.svg)](https://github.com/bgzolab/hx-scoop/actions/workflows/ci.yml) [![Excavator](https://github.com/bgzolab/hx-scoop/actions/workflows/excavator.yml/badge.svg)](https://github.com/bgzolab/hx-scoop/actions/workflows/excavator.yml)

Self use bucket for myself.

## Get Started

```powershell
scoop bucket add hx https://github.com/bgzolab/hx-scoop
scoop install hx-scoop/<manifestname>
```
## What I Used:

```powershell
$ scoop bucket list

Name        Source                                             Updated            Manifests
----        ------                                             -------            ---------
main        https://github.com/ScoopInstaller/Main             2026/6/29 0:44:58       1593
extras      https://github.com/ScoopInstaller/Extras           2026/6/29 0:45:28       2321
nirsoft     https://github.com/kodybrown/scoop-nirsoft         2025/2/16 7:36:30        276
nerd-fonts  https://github.com/matthewjberger/scoop-nerd-fonts 2026/6/28 2:09:10        367
nonportable https://github.com/ScoopInstaller/Nonportable      2026/6/28 1:34:03        132
java        https://github.com/ScoopInstaller/Java             2026/6/26 5:43:01        335
dorado      https://github.com/h404bi/dorado                   2026/6/28 8:45:24        272
extras-cn   https://github.com/Scoopforge/Extras-CN            2026/6/28 22:20:38        89
hx          https://github.com/bgzolab/hx-scoop                2026/6/29 1:00:02          5
lemon       https://github.com/hoilc/scoop-lemon               2026/6/29 0:13:59       2586
scoopcn     https://github.com/scoopcn/scoopcn.git             2026/6/26 12:43:01        31
Versions    https://github.com/ScoopInstaller/Versions         2026/6/28 22:19:14       591
```

## Scope

| Names | Description |
| ----- | ----------- |
| [adar](https://github.com/mikelgarciaurbina/adar) | Free, open-source Git GUI with visual commit graph, pull request reviews, Git worktrees and built-in terminals |
| [alice-tools](https://github.com/nunuhara/alice-tools) | Tools for extracting/editing files from AliceSoft games. |
| [batteryhub](https://github.com/krisgfx9/Wireless-Device-Battery-Monitor) | Battery levels of your wireless mouse, headset, keyboard and controller on the Windows taskbar |
| [easydict-win32](https://github.com/xiaocang/easydict_win32) | Easy to look up words or translate text. Windows port of tisfeng/Easydict. |
| [ExplorerTabUtility](https://github.com/w4po/ExplorerTabUtility) | 🚀 Supercharge Windows 11's File Explorer: Auto-convert windows to tabs, duplicate tabs, reopen closed ones, and more! |
| [font-noble-scarlet](https://github.com/bgzo-sandbox/noble-scarlet/) | Backup for windows fonts: Noble Scarlet \| Windows 字体备份：堕朱砂 |
| [game-cheats-manager](https://github.com/dyang886/Game-Cheats-Manager) | Game Cheats Manager (GCM). An open-source, multiple-source dashboard for single-player game trainers. |
| [githalo](https://github.com/chobitsX/githalo) | Fast native desktop Git client built with Rust and GPUI, with a multi-repo sync dashboard and instant large-file diffs |
| [gohttpserver](https://github.com/codeskyblue/gohttpserver) | The best HTTP Static File Server, write with golang+vue |
| [hex](https://github.com/anomalyco/hex) | Local voice dictation for Windows, macOS and Linux. |
| [honor-pc-helper](https://github.com/Wintego/Honor-PC-Helper) | Tray app for HONOR MagicBook hardware: charge limit, keyboard backlight, performance mode, touchpad gestures and driver updates |
| [HotCornersWin](https://github.com/flexits/HotCornersWin) | macOS "hot corners" feature for Windows |
| [logseq-og-fork](https://github.com/bgzo/logseq-og) | A privacy-first platform for knowledge sharing and management. (Fork build of Logseq OG) |
| [logseq-og](https://github.com/logseq/og) | A privacy-first platform for knowledge sharing and management |
| [nekodrop](https://github.com/zheznanohana/nekodrop) | Native AirDrop on Windows using the built-in Wi-Fi card, plus Android/Xiaomi/Quick Share/Huawei Share/LocalSend file sharing |
| [noctty](https://github.com/amanthanvi/noctty) | A fast, native terminal for Windows. Formerly winghostty. 👻 |
| [opencode-dev](https://github.com/anomalyco/opencode/tree/dev/packages/desktop) | OpenCode Dev desktop client, the preview channel of the Rune-based OpenCode Desktop. |
| [opentaskbar](https://github.com/alztrk/opentaskbar) | Customizable Windows desktop dock with widgets, a Dynamic Island and an optional taskbar replacement |
| [optimizerDuck](https://optimizerduck.app/) | Free, open-source Windows optimization tool for performance, privacy, and simplicity. |
| [PearUI](https://github.com/guruswarupa/PearUI) | The best of Mac, Linux and Windows, on your Windows PC. |
| [sharex-canary](https://github.com/ShareX/ShareX-Canary) | Screen capture, file sharing and productivity tool (canary build) |
| [stage-manager-for-windows](https://github.com/e1roy/stage-manager-for-windows) | macOS-style Stage Manager for Windows 10/11: keep the current app on stage and group the rest into a sidebar, one per monitor. |
| [steamcloudfilemanager](https://github.com/Fldicoahkiin/SteamCloudFileManager) | Cross-platform GUI for Steam Cloud. Visualizes remote storage as a file tree with download, upload, and delete capabilities. |
| [uberwolf](https://github.com/Sinflower/UberWolf) | GUI-based Wolf RPG decrypter with support for Wolf RPG Pro. |

## Notes

Some softwares are not compatible with Scoop's install or update mechanism. So those should not be included in this bucket:

1. https://chat.xiaoheihe.cn/
2. https://www.google.com/chrome/
3. [Spark Desktop](https://sparkmailapp.com/) — Electron email client with a built-in auto-updater. Updates are enabled by default, and the Windows build exposes no in-app switch to disable them (Homebrew also marks it `auto_updates: true`), so it is excluded from Scoop management. Install it with winget:

    ```powershell
    winget install --id Readdle.Spark -e
    ```

    Alternatively, install it from the [Microsoft Store](https://apps.microsoft.com/detail/xpfcs9qjbkthvz) or the [official download page](https://sparkmailapp.com/download).
4. [网易爆米花](https://bmh.163.com/) — Windows downloads use signed URLs: the `key2` parameter expires about 12 hours after the link is generated, and unsigned URLs return HTTP 403. The official version API (`api.filmly.netease.com/w/v1/version`) also lags behind the website and returns unsigned URLs that are rejected; the app is not in winget either. A fixed manifest URL would break within half a day, so it cannot be managed by Scoop. Install manually from the [official Windows page](https://bmh.163.com/windows/).

Scoop cannot offer Homebrew's hands-off auto-update model. It only trusts the version recorded in the manifest, so an app that upgrades itself in place (built-in updater or silent background update) desynchronizes the installation and can break `scoop update`, `scoop checkup`, or uninstall. Apps that update automatically are therefore generally not recommended for Scoop management and are excluded from this bucket; upgrade Scoop-managed apps through `scoop update`, never through the app's own updater.

