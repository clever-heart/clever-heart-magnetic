<div align="center">

<img src="./assets/image/app_logo.jpg" alt="Clever Heart Magnetic Collection" width="120" height="120">

#  Clever Heart Magnetic Collection Ciallo～(∠・ω< )⌒★

**Local Magnet/ED2K Resource Collection Management Tool**

🔒 A magnet/ED2K link management software focused on privacy protection

QQ Group: 629077739
</div>

<div align="center">
  <img src="https://img.shields.io/badge/Platform-Windows%20%7C%20Android-brightgreen.svg" alt="Platform">
  <img src="https://img.shields.io/badge/Language-Flutter-blue.svg" alt="Language">
  <img src="https://img.shields.io/badge/Version-1.1.1-orange.svg" alt="Version">
</div>

<div align="right">
  <a href="./README.md">中文</a> | <a href="./README_EN.md">English</a>
</div>

---

## 📖 Introduction

**Clever Heart Magnetic Collection** is a magnet link and ED2K link collection management tool, with streaming playback, 115/Quark cloud drives and a built-in browser included. All data is stored completely locally, no user information is uploaded, protecting your privacy. If the software becomes popular, I will consider open-sourcing it.

---

## 📑 Contents

- [Main Features](#-main-features)
- [Known Limitations](#-known-limitations)
- [Download & Install](#-download--install)
- [App Screenshots](#️-app-screenshots)
- [User Guide](#-user-guide)
- [FAQ](#-faq)
- [Privacy Statement](#-privacy-statement)
- [Disclaimer](#-disclaimer)
- [Contact Author](#-contact-author)
- [Changelog](#-changelog)

---

## ✨ Main Features

### 🔍 Search & Collection
- Custom search sources, with GET template config and subscription source import (one-tap import from URL)
- Top mode switch (subscription/local), visual explore source management
- One-click collection of magnet/ED2K links, or save the web page link itself and parse resources from it later
- Series collection: auto-detect the episode list on a page and save the whole season in one go (page structures vary, it does not always get it right)
- Search history: explore, collection, 115, history and new tab share one history dropdown; entries are only recorded after you confirm, so half-typed keywords never land in history
- Subscription update check: revisit a favorite's source page and new magnets get a red badge on the card, ready to merge in; can be toggled per item
- LAN favorites quick sync: one-tap sync between devices on the same network

### 📂 Category Management
- Flexible category system: create, rename, delete, hide
- Batch operations: multi-select, batch delete, batch move, batch share
- Sorting: manual drag, by time, by name, random

### 🎬 Online Playback
- Two playback modes, the last one you picked is remembered:
  - **VOD** (Android only): built-in multi-source acceleration, usually faster to start and download for popular resources; falls back to P2P automatically if init fails
  - **P2P** (all platforms, including Windows): built-in libtorrent, no third-party SDK needed
- Magnet metadata is resolved through multiple channels; once the file list is out you can play a single episode or everything
- Player: online subtitle search & mount, subtitle/audio track switching, video adjustment (brightness/contrast/saturation), screenshot save, lock screen, 0.25x - 5x speed, sequential / shuffle / repeat one / repeat all
- Real-time super resolution (Windows): built-in CNN model upscales each frame, 5 levels on desktop, toggleable
- Both the speed and the play mode are remembered from last time
- Resume records are kept per file (per episode), so switching episodes never overwrites another one's progress or cover
- External playback: Android hands the URL to a system player (for localhost streams it first asks to whitelist the app from battery optimization, otherwise playback is cut off in background); on desktop, localhost streams are copied to the clipboard instead, while remote links and local files are handed to the system default app
- Can register as a system video player, so you can open videos with this app from the file manager or other apps

### 📺 Cast to TV
- DLNA casting to TV, works with P2P, VOD, 115 cloud drive and local files
- App-to-app casting: push playback directly between PC and phone on the same network, with device auto-discovery, overlay speed control and cross-device resume; manual IP entry works as a fallback

### 📥 Download Management
- Magnet link multi-file selection download (video and audio files only)
- Download task cards: collection header + sub-file structure, each with its own progress and speed
- Pause / resume / delete; 115 offline tasks shown as a tree with resumable transfers
- Direct video links sniffed from web pages can be downloaded too; those tasks show up in the records page
- For completed tasks, the sub-file list supports tap-a-row to play/preview, a playback-progress border around thumbnails for videos with watch history, and multi-image browsing for image tasks
- Video first-frame thumbnail extraction

### ☁️ Cloud Drives (115 / Quark / Guangyapan)
- After login, browse your cloud drive right inside the app; videos play in original quality online (embedded subtitles preserved on 115)
- 115 and Quark support QR-code login and cookie import as alternatives; Guangyapan supports phone-number + verification-code login; credentials reusable across devices via clipboard
- One-tap offline download of collected resources to 115 or Guangyapan, running remotely without using your bandwidth or disk (Quark has no offline download yet)
- Sniffed 115/Quark/Guangyapan share links on web pages can be transferred straight to your own drive — pick a folder and it runs
- Upload images and covers to the drive; new folders can be created right in the directory picker
- Smart naming: strips characters 115 does not allow in folder names, keeps everything else as-is, with a naming dialog for fine-tuning
- File management: rename, multi-image preview, hierarchical back, and jump from a local download/playback record to the file's folder in the drive
- Long-press a cloud file to extract it as a favorite (images are downloaded and turned into covers, other files create an empty favorite by name)
- Cloud files linked with local download/playback history for unified progress and resume
- One-tap drive switching at the avatar (sign out supported); 115 search defaults to "match score" sorting

### 📜 Playback History
- Auto-record playback progress, resume on reopen
- Recorded per file (per episode): each episode keeps its own progress and cover, no overwriting
- Covers come from frames captured automatically during playback, refreshed on exit or episode switch
- Multi-select delete of playback records

### 🌐 Built-in Browser
- Multi-tab browser, no need to switch apps to find resources
- Auto-detect magnet and ED2K links in pages, one tap to collect
- Video sniffing: auto-detect m3u8 / MP4 / direct CDN links on a page, play or download them directly
- Ad blocking: anti-AD domain list + EasyList rules + network-layer interception; off by default on fresh installs, enable it in settings (the rules are aggressive and may block some in-page popups)
- Can register as the system default browser, so links opened elsewhere come straight into this app
- On Windows, registers the `magnet:` protocol, so magnet links clicked anywhere open in this app
- Browsing history: auto-record visited pages, quickly return to recent ones

### 🔗 One-Click Open
- Launch third-party apps installed on your device: download managers, 115 cloud drive, and any player that handles magnet/ED2K links
- For downloaded or empty favorites: copy the title and jump to an external app to search, or hand it straight to the built-in 115 drive search
- Mark as downloaded, so it is easy to tell which ones are still worth searching for

### 💾 Data Backup
- JSON format import/export
- LAN transfer: scan a QR code or enter the address to send a backup file over the same WiFi
- Backup management: rename, delete, mark as important
- Diff comparison: see what is different between a backup and your current collection before importing

### 🎨 Personalization Settings
- Dark / Light mode switching
- Multiple preset themes, plus a custom theme color
- Background: solid color, image, online wallpaper, or a local MP4 video background — a built-in default background is included (mobile can pin one from a dropdown, turn it off anytime); a music icon appears bottom right when the video has an audio track, tap it to mute
- Global UI scaling 80% - 120%
- Chinese / English switching

### 🖥️ Platform Differences

| Feature | Windows | Android |
|:---|:---|:---|
| Magnet streaming playback | P2P | VOD + P2P |
| App-to-app casting (push playback between PC and phone on the same network) | ✅ | ✅ |
| System tray (minimize to tray, close confirm) | ✅ | — |
| Notification-bar playback / download progress | — | ✅ |
| Shows up in the system browser / "open with" chooser | ✅ | ✅ |
| One-tap register as default browser in settings | ✅ | — (change it in system default apps settings) |
| Register `magnet:` protocol | ✅ | ✅ |
| Custom cache directory | ✅ | — |

---

## ⚠ Known Limitations

- **VOD is Android only** and depends on a built-in acceleration engine; if it fails to initialize it falls back to P2P automatically. Desktop only has P2P
- **P2P depends on seeds**: rare resources can take minutes to resolve or stutter during playback — that is not something the app can fix
- **External playback on desktop**: external players cannot reach a localhost stream, so the URL is copied instead; remote links and local files are handed to the system app normally
- **Series detection** is based on page structure, which varies a lot between sites; when it guesses wrong, add the episodes manually
- **Ad blocking is off by default**; the rules are aggressive and may block legitimate in-page popups
- **115 and Quark are third-party services**, so their features may break temporarily when they change their APIs; Quark has no offline download (no public API) and is positioned as a secondary drive — browsing, playback, download management and share transfer work
- **Only Windows and Android have official builds**: Web / macOS / Linux / iOS stay compatible in code but need to be built by yourself

---

## 📥 Download & Install

### 💻 Windows/Android Version

Go to [Releases](https://github.com/clever-heart/clever-heart-magnetic/releases/) page to download the latest version installer.

### 📋 System Requirements

- 🪟 Windows 10 or higher
- 🤖 Android 8.0 or higher

> 📌 **Note**: Currently only Windows and Android platforms are supported

---

## 🖼️ App Screenshots

<!-- Screenshots were taken around v1.0.5; newer features (Quark drive, app-to-app casting, liquid glass UI, video background, casting, video sniffing, series collection) are not covered yet -->

### 💻 Windows Platform

|                                              Windows-Explore Home                                               | Windows-Collection Management |
|:-------------------------------------------------------------------------------------------------------:|:---:|
| <img src="./assets/image/windows-page-1.png" alt="Windows-Explore Home" style="width: 100%; max-width: 400px;"> | <img src="./assets/image/windows-page-2.png" alt="Windows-Collection Management" style="width: 100%; max-width: 400px;"> |

|                                              Windows-Record Management                                               |                                              Windows-Settings Page                                               |
|:-------------------------------------------------------------------------------------------------------:|:-------------------------------------------------------------------------------------------------------:|
| <img src="./assets/image/windows-page-3.png" alt="Windows-Record Management" style="width: 100%; max-width: 400px;"> | <img src="./assets/image/windows-page-4.png" alt="Windows-Settings Page" style="width: 100%; max-width: 400px;"> |

|                                              Windows-Online Playback                                               |                                              Windows-Download Management                                               |
|:-------------------------------------------------------------------------------------------------------:|:-------------------------------------------------------------------------------------------------------:|
| <img src="./assets/image/windows-page-5.png" alt="Windows-Online Playback" style="width: 100%; max-width: 400px;"> | <img src="./assets/image/windows-page-6.png" alt="Windows-Download Management" style="width: 100%; max-width: 400px;"> |

|                                              Windows-115 File Browsing                                               |                                              Windows-115 Offline Tasks                                               |
|:-------------------------------------------------------------------------------------------------------:|:-------------------------------------------------------------------------------------------------------:|
| <img src="./assets/image/windows-page-7.png" alt="Windows-115 File Browsing" style="width: 100%; max-width: 400px;"> | <img src="./assets/image/windows-page-8.png" alt="Windows-115 Offline Tasks" style="width: 100%; max-width: 400px;"> |

### 📱 Android Platform

|                                             Android-Explore Home                                              | Android-Collection Management |
|:-----------------------------------------------------------------------------------------------------:|:---:|
| <img src="./assets/image/phone-page-1.png" alt="Android-Explore Home" style="width: 100%; max-width: 180px;"> | <img src="./assets/image/phone-page-2.png" alt="Android-Collection Management" style="width: 100%; max-width: 180px;"> |

|                                              Android-Settings                                               |                                             Android-Web Browsing                                              |
|:-----------------------------------------------------------------------------------------------------:|:-----------------------------------------------------------------------------------------------------:|
| <img src="./assets/image/phone-page-3.png" alt="Android-Settings" style="width: 100%; max-width: 180px;"> | <img src="./assets/image/phone-page-4.png" alt="Android-Web Browsing" style="width: 100%; max-width: 180px;"> |

|                                             Android-Online Playback                                              | Android-Download Management |
|:-----------------------------------------------------------------------------------------------------:|:---:|
| <img src="./assets/image/phone-page-5.png" alt="Android-Online Playback" style="width: 100%; max-width: 180px;"> | <img src="./assets/image/phone-page-6.png" alt="Android-Download Management" style="width: 100%; max-width: 180px;"> |

|                                              Android-115 File Browsing                                               |                                              Android-115 Offline Tasks                                               |
|:-------------------------------------------------------------------------------------------------------:|:-------------------------------------------------------------------------------------------------------:|
| <img src="./assets/image/phone-page-7.png" alt="Android-115 File Browsing" style="width: 100%; max-width: 180px;"> | <img src="./assets/image/phone-page-8.png" alt="Android-115 Offline Tasks" style="width: 100%; max-width: 180px;"> |

---

## 📚 User Guide

### 🚀 First Time Use

1. After installing, the app already ships with a default explore source and a default cover source, so you can search right away
2. To add your own explore source: Settings -> Explore Source Config -> Add, and use `{search-content}` as the keyword placeholder in the URL template
3. To use a cloud drive: turn on the corresponding drive switch in settings first, then scan the QR code or import a cookie to log in (off by default)
4. Updates: the app checks once on launch (at most once a day), you can also check manually in settings, and the changelog is readable in-app

### ➕ Add Collection

**Method 1: Manual Add**
1. Click the "+" button in the bottom right
2. Enter magnet link or ED2K link
3. Fill in title, select category
4. Optional: Add cover image

**Method 2: Add from Browser**
1. Open built-in browser
2. Visit resource website
3. The app auto-detects magnet/ED2K links on the page, and sniffs out direct video links too
4. Click a link to collect it; on series pages you can pull in the whole season at once

### 🎬 Online Playback

1. Click magnet link in search results or collection list, resource parse page pops up
2. Select file to play, click play button
3. Android can choose VOD or P2P mode, desktop only supports P2P mode
4. During playback, tap screen to show control bar: screenshot, subtitle search & settings, video adjustment, audio/subtitle switching, lock screen
5. After exit, reopen the same resource to resume; for series, each episode keeps its own progress

### ⬇️ Download Management

1. In resource parse page, select files to download (only video and audio files can be downloaded), click download button
2. Download task cards display in download management page, click to expand and view sub-file details
3. Support pause/resume/delete operations
4. Android notification bar can view download progress

### 📺 Cast to TV

1. Tap the cast icon on the player; the app scans for cast devices on the same LAN
2. Pick a device and playback is pushed to the TV; the player page can stop the cast
3. Works with P2P, VOD, 115 cloud drive and local files
4. App-to-app casting: PCs / phones with this app installed on the same network can push playback to each other; manual IP entry also works

### 🔄 Data Backup & Restore

**Backup Data**
1. Go to Settings -> Data Backup
2. Click "Export Backup"
3. Select save location

**Restore Data**
1. Go to Settings -> Data Backup
2. Click "Import Backup"
3. Select backup file

**LAN Transfer**
1. On sending device: Settings -> Data Backup -> LAN Transfer -> Send
2. On receiving device: Settings -> Data Backup -> LAN Transfer -> Receive
3. Scan QR code or enter address to complete transfer

---

## ❓ FAQ

### Q: Where is data stored?
A: All data is stored completely on your local device, not uploaded to any server.

### Q: How to switch devices?
A: Use data backup to export a backup file, then import it on the new device. On the same WiFi you can also use LAN transfer.

### Q: What link formats are supported?
A: Magnet links (magnet:?xt=...) and ED2K links (ed2k://...). You can also save web page links and parse resources from them later.

### Q: How to add custom search sources?
A: Go to Settings -> Explore Source Config, click add, then enter a name and a URL template using `{search-content}` as the keyword placeholder, e.g. `https://example.com/search?kw={search-content}`. A source without that placeholder only shows up in the explore list and does not take part in search.

### Q: What's the difference between VOD and P2P modes?
A: VOD is Android only, uses built-in multi-source acceleration and usually starts and downloads faster for popular resources; it falls back to P2P automatically if init fails. P2P works on all platforms including Windows, needs no extra acceleration component, and depends more on how well the resource is seeded. The last selected mode is auto-remembered.

### Q: Magnet parsing takes forever or just fails. What can I do?
A: Parsing has to pull the torrent metadata from the DHT network or other nodes. Rare resources can take several minutes or simply have no seeds online — try again later, or load a .torrent file directly.

### Q: The cloud drive says my login expired?
A: The session is stored in secure local storage and can expire after a client update or cache clear. Just scan the QR code or import a cookie again. Both 115 and Quark support QR-code login and cookie import.

### Q: A page looks broken or some buttons do nothing?
A: Turn off ad blocking in settings and try again. The filter rules are aggressive and can block in-page popups.

### Q: What does the app measure about me, and can I turn it off?
A: Once per launch it sends an anonymous report containing only: a randomly generated local ID, platform and OS version, system language, and the counts of search / play / favorite / download actions. Search keywords, magnet links, favorite titles and file paths are never sent, and the server does not store IP addresses. There is no toggle for it at the moment; everything is anonymous counters that cannot be traced back to an individual.

---

## 🔐 Privacy Statement

- ✅ Favorites, playback history, downloaded files and cloud drive logins all stay on your device, nothing is uploaded
- ✅ No search keywords, magnet links, favorite titles or file paths are collected; the server does not store IP addresses either
- ✅ No third-party analytics SDK bundled (no Umeng, no Google Analytics)
- ℹ️ There is a self-hosted anonymous counter: once per launch it sends a randomly generated local ID, platform and OS version, system language, and the **counts** of search / play / favorite / download actions (plain numbers, no content). It is used to see how many people are active and which versions are in use, and it cannot be traced back to an individual
- ✅ Network requests only for search, resource parsing, cover images, cloud drive access, and the anonymous counter above

---

## 📄 Disclaimer

- This app is only a **link management tool**: it collects, organizes, streams and downloads magnet / ED2K links. It does not store, host or distribute any resource files
- Content you play or download comes from public P2P networks or your own cloud drive; the app cannot control whether it is legal
- Follow the laws of your region and do not use it to download or share copyrighted material. You are responsible for how you use this software
- This project is not affiliated with 115, Quark or any other third-party service. Features built on their APIs may change when those APIs change

---

## 👤 Contact Author

**Bilibili: 咕噜咕噜大法师**

If you have questions or suggestions, feel free to contact me via Bilibili or this site.

---

## 📝 Changelog

> Older versions are collapsed, click a title to expand.

### v1.1.1 (2026-12-05)
- ✨ New: Parallel chunked direct downloads — work pool with per-chunk resume and automatic fallback to single stream; 115 stays single-stream due to CDN range limits
- ✨ New: Player danmaku — auto-match danmaku for local videos plus online search, toggle and adjust in the player
- ✨ New: Subtitle sync and timing — ±120s slider with live preview, [ ] keys for 0.5s steps, embedded subtitles take priority
- ✨ New: LAN sharing — share and play files with devices on the same network, auto-discovery / pairing code / QR access, with episode selection and batch download
- ✨ New: Unified upload for all three drives — one entry and record page for 115/Quark/Guangyapan, folder-tree upload, smart naming, chunked and instant upload; records expand by folder
- ✨ New: Push magnet to cloud from the parser — push a whole magnet to 115/Guangyapan offline on every platform, auto-play the first video after parsing
- ✨ New: Cloud links and credentials — clipboard recognizes share links and codes for one-tap transfer, login info exportable across devices
- ✨ New: Douban metadata for favorites — one-tap rating / year / genre / synopsis / poster
- 🎨 Improved: Web sniffing and parsing — results appear instantly, more reliable episode detection, Windows sniffing crash fixed
- 🎨 Improved: Faster Windows exit — skips roughly 5s of native teardown
- 🎨 Improved: Drive and player interactions — folder dialog auto-enters new folders and sorts by date, fallback link when a transcoded URL fails, no more blank tabs on switch
- 🎨 Improved: all sniffing scripts enabled by default except ad blocking; video sniffing no longer needs manual activation
- 🐛 Fixed: Green screen on some phones — mobile hardware decoding switched to copy mode, background layer follows the same preference, existing users migrate automatically
- 🐛 Fixed: Douban metadata lost on backup round-trip, Quark breadcrumb repeating dozens of folder names
- 🐛 Fixed: Episodes missed on some pages, dialog overflow at high zoom
- 🐛 Fixed: Quark offline deletion still removing tasks on Cancel, 115 share transfer "parameter error"
- 🐛 Fixed: Episode detection is now read-only, no longer auto-clicking page buttons and causing redirects
- 🐛 Fixed: missing download/playback/sharing notifications on some devices, with live playback progress

<details>
<summary><b>v1.1.0</b> (2026-09-28)</summary>

- ✨ New: Full Guangyapan cloud drive integration — file browsing, upload, download, offline push, share transfer, one-tap switching alongside 115/Quark; phone-number + verification-code login
- ✨ New: Real-time super resolution — Windows built-in CNN model upscales each frame, 5 levels on desktop
- ✨ New: Extract cloud file as favorite — long-press a cloud file to extract it as a favorite (images downloaded and turned into covers, other files create an empty favorite by name), aligned across 115/Quark/Guangyapan
- ✨ New: Upload dialog main button label switches with selection (Upload / Save File)
- 🎨 Improved: cloud drive type tag colors unified with engine colors for visual consistency
- 🎨 Improved: magnet parse file-row checkbox moved to row start, type badge spacing tuned
- 🐛 Fixed: tapping an already-finished episode no longer skips to the next (clears resume progress on completion)
- 🐛 Fixed: 115 offline task polling throttled to avoid risk control (adaptive backoff + pause when tab hidden)
- 🐛 Fixed: Android external-launch warm start uses homeWidget to switch display, avoiding page stacking
- 🐛 Fixed: upload dialog select-all / deselect-all wording corrected (multi-select = magnet/ED2K)
- 🐛 Fixed: filter bar / screenshot / info bar no longer vanish when all types hidden (real deadlock fix), empty state now shows clear guidance
- 🐛 Fixed: cross-origin iframe magnet sniffing (wrapper-type sites)

</details>

<details>
<summary><b>v1.0.9</b> (2026-09-13)</summary>

- ✨ New: Full Quark cloud drive integration — file browsing, online playback, download management, share-link transfer and transfer records, one-tap switching alongside the 115 drive; with browsing position memory, multi-image preview, multi-select file type filters and recycle-bin deletion
- ✨ New: App-to-app casting — push playback directly between PC and phone on the same network, with device auto-discovery, overlay speed control and cross-device resume; manual IP entry as a fallback, with 115 and DLNA pipelines behavior-aligned
- ✨ New: One-stop cloud-drive share transfer — sniff 115/Quark share links while browsing and optionally save them straight to your own drive (pick a folder and it runs)
- ✨ New: Cookie import login for both cloud drives — an alternative to QR-code login, credentials reusable across devices via clipboard
- ✨ New: LAN favorites quick sync — one-tap sync between devices on the same network
- ✨ New: Player screenshot enhancements — new screenshot entry on mobile, open-screenshot-folder on desktop
- ✨ New: Player keyboard shortcuts rebuilt with desktop enhancements
- ✨ New: Built-in default video background + fixed-background dropdown on mobile, video background can be turned off anytime
- ✨ New: 115 search adds "match score" sorting as the new default
- 🎨 Improved: parallelized async startup to cut first-screen wait
- 🎨 Improved: unified resource/episode/link selection dialogs — type filter, keyword search and ordering, with persisted filter state
- 🎨 Improved: download records — tap completed sub-file rows to play/preview directly, playback-progress border, multi-image browsing
- 🎨 Improved: liquid glass upgrade, clearer navigation, collapsible menu on mobile

</details>

<details>
<summary><b>v1.0.8</b> (2026-08-31)</summary>

- ✨ New: Full web video sniffing pipeline — auto-detect videos while browsing (m3u8/MP4/extensionless CDN links)
- ✨ New: Web link favorites — one-tap parse saved URLs, hybrid favorite cards show resource counts
- ✨ New: Series collection quick favorite — auto-extract page episodes and save all (may not be fully stable)
- ✨ New: Ad blocking full rewrite — anti-AD 100k+ domains + EasyList CSS rules + network-layer interception + smart scoring; off by default for new installs (may false-positive some page popups)
- ✨ New: Liquid glass UI — unified liquid-glass bottom/top navigation, swipe left/right to switch modes/categories across four main pages
- ✨ New: Video dynamic background — local MP4 loop playback with mute toggle icon
- ✨ New: Resource dialog type filter — multi-select magnet/URL/ED2K chips, with persistence
- ✨ New: Register as a system video player (pick this app to play videos from other apps on Android/Windows)
- ✨ New: One-tap QQ group entry in settings, cancelable WebView loading with a stop button
- 🎨 Improved: zero-blocking save on player exit, control bar auto-hide extended to 10s, marquee scrolling for long top-bar titles
- 🎨 Improved: faster WebView script injection cache, blocking autoplay on web pages, faster HLS playback
- 🎨 Improved: subscription update check now covers web links and series sub-links, with dual-track merge
- 🐛 Fixed: LAN transfer failing on multi-NIC machines due to wrong local IP, multiple magnets swallowed by the same page title

</details>

<details>
<summary><b>v1.0.7</b> (2026-08-15)</summary>

- ✨ New: DLNA casting to TV, works with P2P, VOD, 115 cloud drive and local files
- ✨ New: Subscription update check for favorites — revisit the source page and new magnets get a red badge, ready to merge; can be toggled per item
- ✨ New: Subtitle search & mount rewritten — one dialog with top tabs (subtitle tracks / online search), more online subtitle sources
- ✨ New: 115 smart naming dialog, lossless block-based renaming; the push-to-folder dialog can now favorite and mark as downloaded
- 🎨 Improved: web navigation bar shows the page title, cleaner input box and overflow menu
- 🎨 Improved: player UI rework, muting during episode switches to kill audio artifacts

</details>

<details>
<summary><b>v1.0.6</b> (2026-08-01)</summary>

- ✨ New: Upload images and covers to 115, jump to the folder after upload; create new folders right in the directory picker
- ✨ New: Shared search history dropdown across explore, favorites, 115, history and new tab
- ✨ New: Play mode switching — sequential / shuffle, speed limit raised to 5x and remembered
- ✨ New: Copy magnet link button on the parse page top bar, inject torrent name in the magnet dialog
- ✨ New: 4:3 vertical layout for the image grid
- 🎨 Improved: no more flicker on the progress bar / elapsed time, stutter fixes, episode picker, landscape and auto-next tweaks
- 🎨 Improved: mute before exiting the player to avoid async-release echo, loading screen shows speed/peers uniformly
- 🎨 Improved: 115 file type filter supports multi-select, image preview remembers the path (back returns to the album list)
- 🎨 Improved: 115 jump-to-folder anchoring, endless pagination fixed
- 🐛 Fixed: VOD hanging on first play / episode switch (wait for sub-files before returning the proxy URL)
- 🐛 Fixed: playback covers now only come from exit/episode-switch screenshots (removed whatslink override and first-frame capture), sparse file progress misjudgment
- 🐛 Fixed: media_kit phantom track filtering and a batch of code audit findings (P0-P3)

</details>

<details>
<summary><b>v1.0.5</b> (2026-07-24)</summary>

- ✨ New: 115 cloud drive integration — browse your drive in-app after login, videos play in original quality online (embedded subtitles preserved), one-tap offline download
- ✨ New: Drive linked with local data — 115 files join the unified download / playback history, jump from a local record to the file's folder
- ✨ New: Online image wallpaper — set any online picture as the app background
- ✨ New: Top mode switch on the search page (subscription / local), explore sources support GET-link search config
- ✨ New: External playback — Android launches the system player, desktop copies the playback link
- ✨ New: 115 tree structure + resumable transfers on the records page, unified download task styling
- ✨ New: Browsing history, quickly return to recently visited pages
- 🎨 Improved: more reliable resume position, remembered playback speed, MPV log level follows preference, more accurate progress stats
- 🎨 Improved: WebView cover / background picking (reuse decoded bytes, removed pick-on-tap)
- 🎨 Improved: friendlier 115 error messages, session expiry triggers a single re-login prompt
- 🐛 Fixed: Android 10 storage permission compatibility, subtitle 403, login not persisting and more

</details>

<details>
<summary><b>v1.0.4</b> (2026-07-01)</summary>

- ✨ New: Magnet streaming playback — VOD (Android only) and P2P (all platforms), with multi-file selection
- ✨ New: Player — subtitle search/settings, screenshot, resume, audio/subtitle track switching, video adjustment (brightness/contrast/saturation), lock screen
- ✨ New: Download management — multi-file selection, task cards (collection + sub-files), pause/resume/delete, independent progress
- ✨ New: Playback history — auto progress record and resume, auto cover, multi-select delete
- ✨ New: Cover management — saveBase64 switch, network image disk cache
- ✨ New: Android notification bar — playback progress / download details, VOD/P2P mode badge
- ✨ New: Desktop system tray — minimize to tray, close confirm, ESC to go back
- ✨ New: Changelog rendered from Markdown with image support
- 🎨 Improved: Tracker CDN mirrors, full-screen magnet parse page, LAN discovery
- 🐛 Fixed: subtitle settings / track sync, fake P2P completion, crash on empty input, Android release crash

</details>

<details>
<summary><b>v1.0.3</b> (2026-04-21)</summary>

- ✨ New: Avatar upload and cropping
- ✨ New: Image cropping on all platforms
- ✨ New: Config management system (local + subscription mode)
- ✨ New: Import config from URL
- ✨ New: Global scaling support (80%-120%)
- ✨ New: Explore page UI improvements
- ✨ New: Favorites sorting (random shuffle + opacity)
- ✨ New: Resource list (type badge + size + auto open)
- ✨ New: Magnet/ED2K link detection and filtering
- ✨ New: Fullscreen background (glass overlay + blur)
- ✨ New: Image compression settings
- ✨ New: Favorite categories saved
- ✨ New: Cache separation (app / browser)
- ✨ New: Custom cache directory on Windows
- ✨ New: Auto-scrolling tabs
- ✨ New: Generic external app picker
- 🎨 Improved: design token system, code split into 13 components
- 🎨 Improved: RegExp caching, unified icons
- 🎨 Improved: list interactions, image loading performance
- 🐛 Fixed: background image file leak
- 🐛 Fixed: 32-bit Base32 magnet links
- 🐛 Fixed: ED2K links not opening
- 🐛 Fixed: magnet link detection and double-tap to open
- 🐛 Fixed: pagination, opacity and scaling slider issues
- 🐛 Fixed: favorite category filter and backup path issues
- 🐛 Fixed: SQL syntax errors
- 🐛 Fixed: 64-bit architecture in the installer

</details>

<details>
<summary><b>v1.0.2</b> (2026-03-14)</summary>

- ✨ New: Hand magnet downloads off to Baidu or Quark cloud drive apps (requested by 小黑盒-疯狂大马猴zd)
- ✨ New: User-defined display scaling (requested by QQ-氨基酸奶)
- 🎨 Improved: mobile browser URL input interaction
- 🎨 Improved: backup dialog now uses the dynamic theme color instead of hardcoded blue
- 🎨 Improved: settings page refresh logic, no more scroll position reset
- ⚡ Improved: backup loading performance, unmatched backup files are skipped fast
- 🐛 Fixed: Windows title bar buttons invisible
- 🔒 New: privacy policy confirmation dialog
- 🔧 Changed: disabled the bundled Google Analytics

</details>

<details>
<summary><b>v1.0.1</b> (2026-03-11)</summary>

- 🎨 Improved: favorites filter UI, added download status filter
- 🎨 Improved: PC favorites layout, window size is saved
- 🎨 Improved: update check mechanism with rate limiting for manual checks
- 🎨 Improved: removed display limits in the backup detail and diff dialogs
- 🐛 Fixed: ED2K link share format
- 🐛 Fixed: merge import logic, code structure cleanup

</details>

<details>
<summary><b>v1.0.0</b> (2026-03-09)</summary>

- 🎉 First release
- ✨ Magnet / ED2K link collection management
- 📂 Category management
- 💾 Data backup and restore
- 📡 LAN transfer
- 🌍 Multi-language (Chinese / English)

</details>

---

<div align="center">

**If this software helps you, please give it a ⭐ Star!**

Made with ❤️ by 咕噜咕噜大法师

</div>
