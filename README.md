# Sparrow Player

**Android TV / Google TV IPTV Player** — built and tuned for the **Hisense U8K (75")** and Google TV devices.

> **Based on [StreamVault](https://github.com/Davidona/StreamVault-IPTV)** by **David Nashash (Davidona)**.
> - Original GitHub repository: https://github.com/Davidona/StreamVault-IPTV
> - Support / donation page: https://ko-fi.com/davidona

Sparrow Player combines a **TiviMate-style Live TV & EPG guide** with a **Netflix / Disney+-style Movies & Series** experience, built natively in **Kotlin** with **AndroidX Leanback**, **Media3 / ExoPlayer**, **Room**, **OkHttp**, and **Coil**.

> **Disclaimer:** Sparrow Player is a media player only. It does **not** supply, host, or include any IPTV channels, movies, series, playlists, or EPG data. You must provide your own Xtream Codes or M3U / XMLTV playlist.

---

## Highlights

### Live TV & Electronic Program Guide (EPG)
- **TiviMate-style guide:** Top-left live mini player (with seamless zero-reload handoff to/from full screen), live programme info pane, 36-hour forward guide browsing, and lazy per-row programme loading.
- **Channel & group management:** Pinned **★ Favourites** group, custom user groups, multi-select tick mode (Copy, Move, Delete, Hide), channel/group renaming, hidden channels/groups manager, custom **Opening Channel**, and **Last Channel** recall (short press swaps previous channel; hold opens recent 5).
- **Xtream Codes & M3U / XMLTV:** Supports multiple playlists with quick switching and inline login editing from either side bar or `Settings -> Playlists`, plus **Library Counts** (IPTV vs Sparrow).

### Movies & Series (VOD)
- **Streaming-style discovery:** Personalized home rows, **Continue Watching** with direct full-screen resume (and automatic Next Up episode launch for series), **My List**, **The Holidays**, genre pages, release-year collections, **Trending Now**, **Top Rated**, and **Random Pick**.
- **Ratings & recommendations:** Provider star ratings alongside your own **Sparrow Rating** (0.5–10) and **Loved / Liked / Disliked** verdicts, plus optional **TMDB** age ratings and metadata enrichment.
- **Smart movie fallback:** Automatically tries alternate copies of the same film when a stream fails (`Try Next Copy Automatically`), remembers the working copy (`Remember The Copy That Plays`), and automatically hides non-working copies while keeping them out of Continue Watching (`Auto-Hide Non-Working Copies`).

### Full-Screen Player & Audio Engine
- **Unified TV controls:** High-contrast Blue & Red focus controls (`CC`, `Mute`, `Settings Cog`), persistent mute state across full screen and mini player (with Volume Up/Down auto-unmute), 15-second Rewind / Fast-Forward, Next Episode countdown, and live VOD title bar.
- **In-player `Player Settings` (Cog menu):** Switch Audio tracks, Subtitles, Video Quality, preferred Audio Language, Hide Title / Channel, **Network and Buffering** (Live Stream Format, Buffer Profile, Test & Optimise My Connection, Auto-Reconnect), **Try Next Copy** settings, plus **Set As Opening Channel** and **Add/Remove Favourite** on Live TV.
- **Optional FFmpeg software audio decoder:** CI-built Media3 FFmpeg extension (`ac3`, `eac3`, `mlp`, `truehd`, `dca`, `mp2`, `mp3`, `aac` — LGPL) so devices like Chromecast HD play surround tracks cleanly while hardware decoders stay first on capable TVs.
- **Device-aware memory & resolution limits:** Automatically adapts resolution caps and ExoPlayer / Coil memory limits for both flagship 4K TVs and low-RAM streaming sticks.

### Sports Hub (NHL)
- Dedicated **Sports** tab (adult profiles) with favourite NHL clubs, live/upcoming game hero card, division standings, schedules, results, and automatic EPG/broadcaster channel matching.

### Profiles, Backup & 2-TV Live Sync
- **Multi-profile support:** Separate watch history, Continue Watching, ratings, My List, and hidden VOD items per profile, optional 4-digit PIN lock, and **Kids** age filtering backed by TMDB certifications.
- **Carbon-copy Backup & LAN Live Sync:** Export/restore full setups (playlists, profiles, custom groups, Live TV favourites, hidden items, ratings, themes, and settings) via file backup or direct Wi-Fi **Live Sync** using a TV-native 4-digit code pad with automatic Restore Point safety net.
- **Themes & TV input:** Built-in high-contrast dark themes + custom colour picker, native TV keyboard + voice search (`Hold OK`), and full air-mouse back-keyboard support.

---

## Remote Controls Quick Reference

| Area | Controls |
|---|---|
| **Live TV Guide** | `←` / `→` browse programmes up to 36 h ahead (`Back` jumps back to now); `↑` / `↓` channels; `OK` tunes / enters full screen; **Hold `OK`** opens Channel Options; `CH±` pages through channels; `↑` from first channel focuses the mini player |
| **Side Panels** | `←` at left edge (or `Back` in Live TV) steps sequentially: `EPG -> Channel Groups -> Main Left Tab -> Exit`; `→` closes one panel and returns to your last selection |
| **Full Screen (Live TV)** | `↑` / `↓` or `CH±` zap channels (2-click Up/Down guard while controls are open); `0–9` channel number; `OK` / D-pad wakes `[ CC ] [ Mute ] [ ⚙ ]`; `Back` hides controls first, then returns to EPG; **Media Previous (Rewind)** = Last Channel (hold = last 5) |
| **Full Screen (Movies & Series)** | Media3 transport bar (`Rewind 15` / `Play-Pause` / `FFWD 15` / Time Bar) + `[ CC ] [ Mute ] [ ⚙ ]`; `Back` hides controls first, then returns to previous screen |
| **Movies & Series** | `OK` opens Title Info (or plays directly from **Continue Watching**); **Hold `OK`** opens See All (or Continue Watching menu) |

---

## Building & Installing

### 1. GitHub Actions (Recommended)
This repository builds automatically via GitHub Actions:
- **APK build (`.github/workflows/build.yml`):** Triggers on push or manual dispatch. Picks the highest `versionCode` among `SparrowPlayer*.zip` archives in the repo root, runs JUnit unit tests (`gradle testDebugUnitTest`), builds `app-debug.apk` with **JDK 17** and **Gradle 8.12**, and publishes `SparrowPlayer.apk` under the **`latest`** GitHub Release.
- **Optional FFmpeg audio decoder (`.github/workflows/build-ffmpeg.yml`):** Run manually (*Actions -> Build FFmpeg audio decoder -> Run workflow*) to compile `media3-decoder-ffmpeg-1.10.1.aar` (LGPL, `armeabi-v7a` + `arm64-v8a`) and publish it under the **`ffmpeg-aar`** release. `build.yml` bundles it automatically when present.

### 2. Local Build (Android Studio / CLI)
- **Toolchain:** JDK 17 · Gradle 8.12 · Android Gradle Plugin 8.10.1 · Kotlin 2.2.0 · KSP 2.2.0-2.0.2 · Room 2.8.4 · Media3 1.10.1 · `compileSdk 36` · `targetSdk 34` · `minSdk 24`.
- Unzip the latest `SparrowPlayer-v*.zip` and run inside `SparrowPlayer/`:
  ```bash
  gradle testDebugUnitTest --no-daemon
  gradle assembleDebug --no-daemon
  ```
- Install over ADB onto your Android TV / Google TV:
  ```bash
  adb connect <tv-ip>:5555
  adb install -r app/build/outputs/apk/debug/app-debug.apk
  ```
  *(Builds share a fixed signing key so updates install cleanly over previous versions without losing playlists, profiles, or settings.)*

---

## Tech Stack & Architecture
- **Language & UI:** Kotlin, AndroidX Leanback, ViewBinding, custom Canvas EPG (`ui/epg/EpgView.kt`), D-pad-first popups (`ui/menus/Popup.kt`).
- **Playback:** AndroidX Media3 / ExoPlayer `1.10.1` (MPEG-TS, HLS, DASH, RTSP, progressive VOD) + optional CI-built Media3 FFmpeg audio extension.
- **Storage & Networking:** Room `2.8.4`, OkHttp `4.12.0`, Coil `2.7.0`, Kotlin Coroutines.
- **Testing:** Pure JVM JUnit 4 unit tests (`app/src/test/`) covering EPG math, panel & focus navigation, copy fallback, Continue Watching, search, ratings, profiles, backup/restore parity, and player controls.

---

## Credits & Licence

Sparrow Player is **based on StreamVault**.
- **Original developer:** David Nashash (also known as **Davidona**)
- **Original GitHub repository:** https://github.com/Davidona/StreamVault-IPTV
- **Support / donation page:** https://ko-fi.com/davidona

Sparrow Player is free, non-commercial, and released under the **StreamVault Source-Available License (Non-Commercial)**. The full licence text is included in `LICENSE` inside the project archive and inside the app under **Settings -> Data, Backup & About -> About -> Licence text**.

### Third-Party Notices
- **FFmpeg (optional audio decoder):** Built from https://git.ffmpeg.org/ffmpeg.git under **LGPL v2.1 or later** (compiled **without** `--enable-gpl`) together with the AndroidX Media3 FFmpeg extension (Apache 2.0, https://github.com/androidx/media). The complete build recipe is in `.github/workflows/build-ffmpeg.yml`.
- **TMDB:** This product uses the TMDB API but is not endorsed or certified by TMDB.
