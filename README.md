# SimplyPlay — IPTV & M3U Player (`com.thewizard.simplyplay.iptv`)

> Published by [**TheWizard Studio — TheWizardApps.com**](https://thewizardapps.com) · [Official SimplyPlay Page](https://thewizardapps.com/apps/simplyplay) · [Reddit Community (`r/SimplyPlayIPTV`)](https://www.reddit.com/r/SimplyPlayIPTV/) · Support & Privacy: [`info@thewizardapps.com`](mailto:info@thewizardapps.com)
>
> **100% Free · Zero Ads · Zero Accounts · 100% Local Bring-Your-Own-Playlist (BYOP)**

SimplyPlay is a fast, lightweight, 100% local M3U, M3U8, Xtream Codes, STB Portal (virtual MAC), personal Jellyfin home server, and XMLTV media player built for **Android phones, tablets, foldables, Google TV, Android TV, and Amazon Fire TV**.

> **Important BYOP Notice:** SimplyPlay does **not** include, host, sell, link to, or endorse any TV channels, live streams, playlists, or media content. It ships 100% empty as a standalone local player utility — you must supply your own legally obtained M3U/M3U8 playlist, Xtream source, STB Portal credentials, or personal Jellyfin server.

---

## Which Download Should I Use?

| Your Device | Recommended Source | Why |
| :--- | :--- | :--- |
| **Devices WITH Google Play Store** *(Android phones, tablets, Google TV, certified Android TV)* | [**Get it on Google Play**](https://play.google.com/store/apps/details?id=com.thewizard.simplyplay.iptv) | Recommended for automatic Play Store updates and Google Play Protect integration. |
| **Devices WITHOUT Google Play Store** *(Amazon Fire TV Stick / Cube, Fire TV Smart TVs, Huawei HarmonyOS / EMUI, AOSP TV Boxes & Projectors, De-Googled Android)* | [**Download Universal APK (`SimplyPlay-universal.apk`)**](https://github.com/TheWizardaaps/simplyplay-iptv/releases/latest/download/SimplyPlay-universal.apk) | Official **Direct Edition** universal APK (`Android 7.0+`, ~7.2 MB, all 22 languages built in, no Google Play services required). |

### Latest Release Direct Links (`v1.2.10` · Build `41`)

- **Fire TV / Android TV Downloader Code** *(always downloads latest universal APK)*:
  **`5043078`** · [`http://aftv.news/5043078`](http://aftv.news/5043078)
- **Permanent Latest APK URL** *(best for Fire TV Downloader & bookmarks)*:
  `https://github.com/TheWizardaaps/simplyplay-iptv/releases/latest/download/SimplyPlay-universal.apk`
- **Version-Pinned `v1.2.10` APK**:
  [`SimplyPlay-v1.2.10-universal.apk`](https://github.com/TheWizardaaps/simplyplay-iptv/releases/download/v1.2.10/SimplyPlay-v1.2.10-universal.apk)
- **SHA-256 Checksum File**:
  [`SimplyPlay-v1.2.10-universal.apk.sha256`](https://github.com/TheWizardaaps/simplyplay-iptv/releases/download/v1.2.10/SimplyPlay-v1.2.10-universal.apk.sha256)
- **All Releases**:
  [github.com/TheWizardaaps/simplyplay-iptv/releases](https://github.com/TheWizardaaps/simplyplay-iptv/releases)

---

## Release Verification Metadata (`v1.2.10`)

| Field | Verified Value |
| :--- | :--- |
| **Package ID** | `com.thewizard.simplyplay.iptv` |
| **Version / Build** | `1.2.10` (`versionCode = 41`) — Direct Edition (Pure BYOP) |
| **Minimum Android** | Android 7.0+ (API 24+) |
| **Supported ABIs** | Universal (`arm64-v8a`, `armeabi-v7a`, `x86`, `x86_64`) |
| **Languages** | 22 languages bundled offline (`en`, `ar`, `de`, `es`, `fa`, `fr`, `hi`, `id`, `it`, `ja`, `ko`, `nl`, `pl`, `pt`, `ru`, `th`, `tr`, `uk`, `ur`, `vi`, `zh-CN`, `zh-TW`) + 75+ subtitle/audio languages |
| **File Size** | `7.2 MB` (`7,511,637 bytes`) |
| **APK SHA-256 Checksum** | `8c93df73a959862cad55cdce4557d9a6f8adacca0f9160419fe2bf66728141c7` |
| **Signing Certificate SHA-256** | `d927b55f9423bc3afe661c9de80f8fcd054f28d7d28a2edeadf1662265adab67` |

> Always verify the SHA-256 checksum on untrusted networks. See [Troubleshooting & Verification FAQ](docs/TROUBLESHOOTING_FAQ.md#verifying-the-apk-sha-256-checksum).

---

## Step-by-Step Sideload Guides

### 1. Amazon Fire TV Stick / Fire TV Cube / Fire TV Smart TVs

1. Install the free **Downloader** app by AFTVnews from the Amazon Appstore on your Fire TV.
2. On your Fire TV, open **Settings -> My Fire TV -> Developer Options**:
   - If *Developer Options* is hidden: go to **Settings -> My Fire TV -> About**, highlight your Fire TV device name, and press the **Select (center)** button **7 times** until *"No need, you are already a developer"* appears, then press Back.
3. Open **Developer Options -> Install unknown apps**, find **Downloader**, and turn it **ON**.
4. Open **Downloader**, enter Downloader code **`5043078`** (or [`http://aftv.news/5043078`](http://aftv.news/5043078) / the full permanent URL below) into the address box, and select **Go**:
   ```text
   5043078
   ```
   *(Direct URL: `https://github.com/TheWizardaaps/simplyplay-iptv/releases/latest/download/SimplyPlay-universal.apk`)*
5. When the download finishes, select **Install**, then **Done** (you can delete the installer `.apk` inside Downloader afterward to save Fire TV storage).

---

### 2. Huawei (AppGallery / HarmonyOS / EMUI) & Non-GMS Android Phones / Tablets

1. Open your mobile browser and tap [**Download `SimplyPlay-universal.apk`**](https://github.com/TheWizardaaps/simplyplay-iptv/releases/latest/download/SimplyPlay-universal.apk).
2. Open the downloaded `.apk` from your browser downloads or **Files** app.
3. If prompted, allow **Install unknown apps** for your browser or file manager, then tap **Install**.
4. **Updating Later:** Future Direct Edition releases use the exact same release signing certificate (`d927b55f...`), so installing a newer version updates in place without erasing your playlists, favorites, or settings.

---

### 3. AOSP Android TV Boxes & Smart Projectors (No Play Store)

1. **Option A (USB Drive):** Download [`SimplyPlay-universal.apk`](https://github.com/TheWizardaaps/simplyplay-iptv/releases/latest/download/SimplyPlay-universal.apk) on a computer or phone, copy it onto a FAT32/exFAT USB flash drive, plug the USB drive into the TV box, and open it with your TV's File Manager to install.
2. **Option B (Local Wi-Fi):** Send the `.apk` from your phone to the TV box over Wi-Fi using *LocalSend* or *Send Files to TV*, then open and install it on the TV.

> **Switching between Google Play and GitHub Direct APK?** Export a `.siptv` backup first — Google Play builds and Direct APK builds use different signing keys. See the [Troubleshooting FAQ](docs/TROUBLESHOOTING_FAQ.md#app-not-installed-as-package-conflicts-with-an-existing-package).

---

## 60-Second First-Launch Setup Guide

1. **12-Second Phone -> TV Wi-Fi QR Clone (Skip Typing on a TV Remote):**
   - Load your M3U playlist or Xtream source on your **phone** first (or tap a `.m3u` / `.m3u8` / `.siptv` file directly in WhatsApp, Telegram, Gmail, or Android Files and choose **"Open with SimplyPlay"**).
   - Open SimplyPlay on your **TV -> Settings -> Phone Wi-Fi QR Sync** to display the pairing QR code.
   - Scan the QR code from SimplyPlay on your phone to securely clone your providers, custom categories, favorites, and subtitle API keys over local Wi-Fi.
2. **Test Playlists Before Adding:** Use the free zero-upload browser checker at [**thewizardapps.com/tools/m3u-validator**](https://thewizardapps.com/tools/m3u-validator).
3. **Full User Guide (22 Languages):** Visit [**thewizardapps.com/apps/simplyplay**](https://thewizardapps.com/apps/simplyplay).

---

## Key Capabilities

- **Universal Playback & Full DRM (`Media3 1.11.1`):** Native HLS, MPEG-DASH (`mpd`/`dash`), RTSP, SmoothStreaming (`ism`), MPEG-TS, MP4, MKV, AVI, MOV, `#KODIPROP` `manifest_type` & `drm_legacy`, Widevine / PlayReady / ClearKey DRM (multi-key, Hex, Base64, Base64URL, JWK), URL/license pipe headers, `#EXTHTTP` & `#EXTVLCOPT` (`http-origin`, `http-cookie`) across fullscreen, Multi-View, Cast, and Android TV Live Mini-Preview, plus adaptive anti-freeze buffering.
- **High-Speed Huge-Playlist Engine (270,000+ Items):** 2-phase progressive Xtream sync (Live TV ready in seconds while Movies, Series, Account Info, and EPG finish in the background), 64 KB streaming reads, zero-regex attribute & `XtreamClient` parsing, fast bulk SQLite inserts (preserving enriched metadata via `COALESCE` on refreshes), lightweight 2-column SQLite queries, single-pass M3U entry partitioning, and chunked `4,000`-row syncs keep massive playlists fast and low-memory on TV sticks and phones.
- **Clean Right-Aligned Wall Clock & Everyday UX:** Non-disruptive tabular clock (`Always Visible` / `Player & TV` / `Hidden`) synced to device 12h/24h format and minute rollover, **Recently Watched Channels** shelf on Mobile & TV Home, persistent **`● ACTIVE`** channel indicator badge, and a **retractable Groups & Categories side menu** (drawer/split-pane on Mobile & Tablet + collapsible `Pane 1` rail on Android TV).
- **Background Audio (Screen Off) & Lock-Screen Controls:** Keep listening to live channels or media with the screen off via a foreground `mediaPlayback` service, automatic video-track disabling to save battery, Media3 lock-screen/notification Play/Pause/Next/Previous controls, and live-edge reconnect on resume.
- **Channel Quality Variant Grouping (`+N`) & Multi-Source Filtering:** Collapse duplicate `UHD / FHD / HD / SD / HEVC / Backup` feeds into clean expandable rows with a `+N` badge across Mobile & TV, and filter Live TV, Movies, Series, and Search by individual source or `All Sources`.
- **Stream Quality Ranking & Auto-Failover:** Ranks duplicate streams from your own playlists, automatically fails over on playback interruption, and provides an in-player `Sources (N)` switcher.
- **Live Cinema Ratings & Native In-App TV Info Panel:** Unified IMDb, Rotten Tomatoes, and Metacritic scorecard on Mobile & Android TV (with optional BYOK OMDb key or live proxy), restored Mobile **Trailer** button, rich native 10-foot TV **Details, Cast & Ratings** modal with static QR companion, and episode playback Back returning straight to the Series page.
- **Personalized BYOP Sports Hub:** Organizes sports channels from your playlist across **Live**, **Schedule**, and **Channels**, with a zero-typing 1-tap team/league follow picker, collapsible sections, and 1-tap region/category filter chips.
- **Pre-Sync & Bulk Category / Channel Visibility Filters:** Choose categories before syncing, toggle visibility in bulk (`Hide All` / `Show All` / `Only Matching`), and hide/restore individual channels with per-channel eye toggles.
- **Personal Jellyfin Home Server:** Connect to your own Jellyfin server for Live TV, native TV Guide EPG, Movies, and Series with selective library folder pre-sync and passwordless LAN account support.
- **Custom User-Agent & Xtream Cookie Handshake:** Optional per-source custom User-Agent, automatic HTTP 503 User-Agent fallback, and Xtream session cookie handling for strict panels.
- **STB Portal (Virtual MAC):** Connect to Stalker/Ministra portals using a user-entered or generated virtual MAC ID, blank-by-default or optional virtual `SN`/`Device ID` overrides, automatic redirect/`ajax_loader` discovery, and native 24h portal EPG sync (zero hardware MAC or device ID reads).
- **Per-Channel Controls:** Remembered aspect ratio, Hardware/Software decoder selector, live audio delay lip-sync (`-1000 ms` to `+2000 ms`), remembered audio/subtitle tracks, and SubDL & embedded/local subtitle lookup with a searchable 75+ language picker, custom ISO-639 codes, and automatic `Windows-1250`..`1257` encoding repair.
- **Live TV Guide & DVR:** 15-minute bucketed XMLTV EPG grid with instant `Only with EPG` filtering, FTS4 full-text search with parental hidden-category enforcement, **7–14 day multi-protocol TV Archive browser**, server catch-up, local disk DVR live rewind, and 2–4 screen Multi-View.
- **10-Foot TV UX:** D-pad 3-pane Live TV + inline mini-preview, `0–9` channel number jump, last-channel recall, and 12h background provider/EPG sync.
- **Encrypted Backups & Local Security:** Full `.siptv` backup/restore with optional password-based **AES-256-GCM + PBKDF2-HMAC-SHA256** encryption; Android Keystore encryption at rest for subtitle keys; minimal permissions (`INTERNET`, `ACCESS_NETWORK_STATE`, plus optional media playback foreground service, wake lock, and notification permissions for screen-off Background Audio).

---

## Documentation & Support

- [Official Reddit Community (`r/SimplyPlayIPTV`)](https://www.reddit.com/r/SimplyPlayIPTV/) — Bug reports, feature requests & TV setup tips *(player discussion only — zero IPTV providers or playlists)*
- [Troubleshooting & Sideload FAQ](docs/TROUBLESHOOTING_FAQ.md)
- [Provider Portal Deep-Link & File-Open Spec (`simplyplay://add`)](docs/PROVIDER_DEEPLINK_SPEC.md)
- [Release Changelog](CHANGELOG.md)
- Support & Privacy Inquiries: [`info@thewizardapps.com`](mailto:info@thewizardapps.com) · [TheWizardApps.com](https://thewizardapps.com)
