# Changelog — SimplyPlay Direct Edition

All official non-Play-Store universal APK releases of **SimplyPlay** (`com.thewizard.simplyplay.iptv`) by [**TheWizardApps.com**](https://thewizardapps.com).

## `v1.2.10` (Build `41`) — 2027-01-02

### What's New in `v1.2.10` *(cumulative release since `v1.2.1`)*
- **Background Audio (Screen Off) & Lock-Screen Controls:** Opt-in foreground `mediaPlayback` service with Media3 `MediaSession` lock-screen/notification controls, automatic video-track disabling with screen off to save battery, live-edge reconnect on resume, and player/settings toggles.
- **Group Channel Qualities (`+N`):** Collapses duplicate `UHD / FHD / HD / SD / HEVC / Backup` live channel feeds into expandable rows across Mobile and Android TV, saved in Settings and `.siptv` backups.
- **Multi-Source Provider Filtering:** Source filter bars across Mobile & TV to browse Live TV, Movies, Series, Search, and bulk category hide/show actions per provider or across `All Sources`.
- **Unified Cinema Ratings Scorecard & Native TV Details Panel:** Live IMDb, Rotten Tomatoes, and Metacritic ratings on Mobile & TV (with optional BYOK OMDb key or live proxy), smarter multi-season TV series matching with rich cast/writer/awards/network/status fallback, balanced 1-score card layouts, and a native 10-foot **Details, Cast & Ratings** dialog on TV with non-focusable QR companion (zero browser/YouTube kickout).
- **Episode Back Navigation & Restored Mobile Trailer Button:** Pressing Back during episode playback returns straight to that Series' detail page on both Mobile and TV, and the **Trailer** button is restored on Mobile Movie & Series detail sheets.
- **Sports Hub Overhaul, Instant EPG Filter & Compatibility Fixes:** Zero-typing team/league follow picker, hidden-category recovery, inline QR switcher, Unicode title noise stripping, instant `Only with EPG` TV Guide filtering, HTTP 503 custom User-Agent fallback, Xtream session cookie handshake, and Play Vitals OOM/ANR hardening across all 22 bundled languages.

### Checksums & Signing
- **Package:** `com.thewizard.simplyplay.iptv` (`versionCode = 41`)
- **Size:** `7.2 MB` (`7,511,637 bytes`)
- **APK SHA-256:** `8c93df73a959862cad55cdce4557d9a6f8adacca0f9160419fe2bf66728141c7`
- **Signing Certificate SHA-256:** `d927b55f9423bc3afe661c9de80f8fcd054f28d7d28a2edeadf1662265adab67`

## `v1.2.1` (Build `32`) — 2026-12-29

### What's New in `v1.2.1`
- **2-Phase Progressive Xtream Sync & Fast SQLite Inserts:** Live TV commits and opens immediately while Movies, Series, Account Info, and EPG finish syncing in the background. Adds a `64 KB` streaming read buffer, zero-regex `XtreamClient` metadata/year/trailer/Base64 parsing, and fast direct SQLite inserts on initial imports (preserving enriched metadata via `COALESCE` on refreshes) to eliminate long waits on large Xtream servers and Android TV boxes.
- **Android TV Hero Banner D-Pad Up Scroll Fix:** Fixed TV Home, Movies, Series, Sports, and Settings scrolling so pressing D-pad Up snaps cleanly to the top hero banner (including after async hero banner loading).

### Checksums & Signing
- **Package:** `com.thewizard.simplyplay.iptv` (`versionCode = 32`)
- **Size:** `6.7 MB` (`7,034,213 bytes`)
- **APK SHA-256:** `df11e4d12e7a47ff5a51ae1b1343b45c983650d55807b2d92264548146b1890e`
- **Signing Certificate SHA-256:** `d927b55f9423bc3afe661c9de80f8fcd054f28d7d28a2edeadf1662265adab67`

## `v1.2.0` (Build `31`) — 2026-12-28

### What's New in `v1.2.0`
- **Full Real-World DRM / MPD / DASH / SmoothStreaming & Custom Stream Headers:** Supports extensionless `#KODIPROP:inputstream.adaptive.manifest_type=mpd|dash|hls|ism`, URL pipe headers (`|Header=Val&...`), `inputstream.adaptive.stream_headers`/`manifest_headers`, `#EXTHTTP:{...}`, `#EXTVLCOPT:http-origin`/`http-cookie`, Widevine/PlayReady/remote-ClearKey `license_key` pipe syntax (`|Headers|R{SSM}|`), Kodi 21+ `drm_legacy=<scheme>|<key>`, PlayReady, and multi-key/Hex/Base64/Base64URL/JWK ClearKey across Fullscreen Player, Multi-View, Cast, and **Android TV Live Mini-Preview** (fixing TV mini-preview ignoring DRM), while automatically bypassing local Disk DVR on DRM/DASH/SmoothStreaming streams.
- **Clean, Non-Disruptive, Right-Aligned Wall Clock:** Tabular-digit clock respecting device 12h/24h format with exact minute rollover across Mobile, Tablet, Fullscreen Player (controls visible & hidden), Multi-View, and 10-foot Android TV (`statusBarsPadding()` safe on AOSP boxes), configurable in Settings (`Always Visible` / `Player & TV` / `Hidden`) and included in `.siptv` backups across all 22 UI languages.
- **Recently Watched Channels Shelf on Mobile Home:** Brings Mobile Home to parity with Android TV Home with quick-resume cards and active channel border highlighting.
- **Active Channel Highlight & Badge (`● ACTIVE`):** Remembers and highlights the currently in-use/last active channel across Live playback, zapping, archive replay, and TV mini-preview with an inline **`● ACTIVE`** badge in channel lists.
- **Retractable Groups & Categories Side Menu:** Vertical sidebar with instant group filter search on Mobile/Tablet Live TV (auto-retracting slide-over drawer on phones without popping up the keyboard, split-pane sidebar on tablets), plus a collapsible `Pane 1` rail on Android TV Live TV with compact icon-only command pill so all 6 action pills fit unclipped at 1080p.
- **270,000+ Item Playlist Parse & Sync Speedup:** Zero-regex attribute parsing and series-title fast-reject, lightweight 2-column SQLite queries, single-pass M3U entry partitioning, and `4,000`-row batched DB/FTS sync commits for dramatically faster processing of huge playlists.

### Checksums & Signing
- **Package:** `com.thewizard.simplyplay.iptv` (`versionCode = 31`)
- **Size:** `6.7 MB` (`7,017,829 bytes`)
- **APK SHA-256:** `ca46649c1886ee4477e56a0404ca65caf6c2c7149c810bf86c220e8e3e6c7968`
- **Signing Certificate SHA-256:** `d927b55f9423bc3afe661c9de80f8fcd054f28d7d28a2edeadf1662265adab67`

## `v1.1.9` (Build `30`) — 2026-12-27

### What's New in `v1.1.9`
- **7–14 Day Multi-Protocol TV Archive Browser:** Browse and replay up to 7–14 days of past broadcasts per channel with `Today`, `Yesterday`, and date chips, an `All N days` cross-day search bar, and automatic 1-hour replay slots on days without EPG titles. Accessible from the in-player **TV Archive** chip, the **Archive (history/clock)** button on catch-up channel rows, channel long-press -> **Browse Archive**, and **Browse Archive** inside the TV Guide (EPG). Supports **Xtream Codes** (`timeshift` + multi-day `get_simple_data_table`), **M3U / M3U8** (`catchup="default|append|shift|flussonic|xc"`, `catchup-days` / `tvg-rec`, and `catchup-source` templates), and **Stalker / Ministra STB Portals** (`tv_archive=1` paginated `get_simple_data_table` + `create_link` playback), backed by 14-day local EPG retention across all 22 UI languages.
- **Large-Playlist Memory, TV Stick & Startup Stability:** Zero-regex pure-Kotlin channel name normalizer and `4K / FHD / HD / Backup` duplicate channel indexer eliminate native Android ICU regex heap churn and `OutOfMemoryError`s on 40,000+ channel lists and low-RAM TV sticks; startup and WorkManager database maintenance now run strictly on background `Dispatchers.IO` threads to prevent startup and background-sync ANRs.

### Checksums & Signing
- **Package:** `com.thewizard.simplyplay.iptv` (`versionCode = 30`)
- **Size:** `6.7 MB` (`6,987,977 bytes`)
- **APK SHA-256:** `79f044a1a29cc830dff7a06cecc8a46eae4d76f8c336b6345703c279c3c37ce2`
- **Signing Certificate SHA-256:** `d927b55f9423bc3afe661c9de80f8fcd054f28d7d28a2edeadf1662265adab67`

## `v1.1.7` (Build `28`) — 2026-12-25

### What's New in `v1.1.7`
- **Stalker / Ministra Stream Playback Fixes (Live TV, Movies & Series):**
  - **Authenticated Header & Cookie Forwarding:** Forwards `Cookie: mac=...; stb_lang=en; timezone=UTC` plus sticky session and load-balancer `Set-Cookie` values, `X-User-Agent`, `User-Agent`, and post-redirect `Referer` across ExoPlayer, TV Mini-Preview, Multi-View, redirects, and HLS segments.
  - **Single-Use `play_token` Protection:** Disables the separate local Disk DVR pre-reader for Stalker Live TV streams so single-use playback tokens are never consumed before ExoPlayer opens the stream.
  - **Ministra 5.3+ Multi-Level VOD & Series File Resolution:** Resolves `has_files=1` movies via `movie_id` lookup and 3-level series episodes (`movie_id` → `season_id` → `episode_id`) directly to the real `/media/file_<id>.mpg` handle without misusing episode row IDs or `series=` parameters, with `type=series` → `type=vod` episode listing fallback.
  - **Prefix-Only `cmd`, Direct `use_http_tmp_link=0`, & Malformed Link Recovery:** Handles prefix-only commands (`"ffmpeg "`) using `cmds[]` entries and `link_id` fallback, honors explicit `use_http_tmp_link=0` / `use_load_balancing=0` direct URLs, rejects broken `?stream=&` or empty-filename responses, and retries with `/ch/<link_id>_` or omitting `forced_storage`.

### Checksums & Signing
- **Package:** `com.thewizard.simplyplay.iptv` (`versionCode = 28`)
- **Size:** `6.6 MB` (`6,939,029 bytes`)
- **APK SHA-256:** `a0afbf31b5ea030a1c8d6ae54185fa40cb3c9023038c7912567e812062552acb`
- **Signing Certificate SHA-256:** `d927b55f9423bc3afe661c9de80f8fcd054f28d7d28a2edeadf1662265adab67`

## `v1.1.6` (Build `27`) — 2026-12-25

### What's New in `v1.1.6`
- **75+ World Subtitle & Audio Languages + Custom ISO Codes:** Searchable D-pad and touch language picker covering 75 world languages (including **Romanian (`Română`)**, Central/Eastern European, Nordic, Balkan, South/Southeast Asian, and Middle Eastern languages) across Settings and Online Subtitles (SubDL), custom ISO-639 code entry, pinned quick-chips, and automatic `Windows-1250`..`1257` legacy subtitle encoding repair.
- **Strict Stalker / Ministra STB Portal Compatibility (`404` & `423` Fixes):** Defaults Serial Number and Device IDs to blank (`""`) so blank-profile portals no longer return `HTTP 423 Locked`, adds expandable **Advanced STB IDs (`SN` / `Device ID` / `Device ID 2` / `Signature`)** with 1-tap **Fill Virtual MAG IDs** and **Clear** chips (100% virtual — zero hardware MAC/ID reads), echoes `handshake` `prehash` + `random` inside `get_profile` `metrics`, maintains sticky session cookies, runs catalog discovery sequentially, discovers HTTP `3xx` / HTML `/c/` redirects and `/c/xpcom.common.js` (`ajax_loader`) endpoints, preserves `423`/`401`/`403` errors across all 22 UI languages, forwards post-redirect `Referer` headers to streams, syncs native 24h `get_epg_info` portal EPG data, and supports `sn`/`device_id`/`device_id2`/`signature` on `simplyplay://add?type=stalker` deep links.

### Checksums & Signing
- **Package:** `com.thewizard.simplyplay.iptv` (`versionCode = 27`)
- **Size:** `6.6 MB` (`6,922,645 bytes`)
- **APK SHA-256:** `457a8c39894f6defd7e5ff9bde11cf6cee99a8890096932b6b564c0381f1a6be`
- **Signing Certificate SHA-256:** `d927b55f9423bc3afe661c9de80f8fcd054f28d7d28a2edeadf1662265adab67`

## `v1.1.5` (Build `26`) — 2026-12-23

### What's New in `v1.1.5`
- **Personal Jellyfin Home Server Support:** Connect directly to your own Jellyfin server (`Live TV`, native `TV Guide` EPG, `Movies`, and `Series` with dynamic episode loading, poster/backdrop artwork, selective library folder pre-sync, passwordless local accounts, and `simplyplay://add?type=jellyfin` 1-tap deep links).
- **Streamlined Online & Local Subtitles:** Removes the OpenSubtitles consumer API key flow so end users are never prompted for blocked third-party consumer keys, keeping free **SubDL** online subtitle lookup alongside embedded tracks and local `.srt`/`.vtt`/`.ass` files.
- **Stability & Performance Fixes:** Eliminates synchronous main-thread channel-index stalls on 30,000+ channel playlists, hardens local LAN Wi-Fi QR socket timeout handling, and avoids duplicate Live TV HLS playback handoffs on `#EXT-X-ENDLIST` streams.
- **UI & 22-Language Polish:** Wider mobile provider dialogs with single-line labels and embedded password eye toggles, cleaner passwordless deep-link confirmation cards, and accurate singular/plural counts (`1 title`, `1 show`, `Search 1 category…`, `1 item`) across all 22 bundled languages.

### Checksums & Signing
- **Package:** `com.thewizard.simplyplay.iptv` (`versionCode = 26`)
- **Size:** `6.5 MB` (`6,866,745 bytes`)
- **APK SHA-256:** `7de4d09c02ab9273b6e4fcb37f8f58486f62c111dc42b42c46c50d08a35ae822`
- **Signing Certificate SHA-256:** `d927b55f9423bc3afe661c9de80f8fcd054f28d7d28a2edeadf1662265adab67`

## `v1.1.4` (Build `25`) — 2026-12-19

### What's New in `v1.1.4`
- **Personalized BYOP Sports Hub:** Organizes sports channels from your own playlist across **Live**, **Schedule**, and **Channels** with compact search, 1-tap region/prefix chips, followed teams, collapsible category sections with preview caps, and 1-tap category/channel hiding. Includes display-name EPG fallback, numeric `tvg-id` matching, inline kickoff schedule parsing, and standby/empty-slot filtering.
- **Stream Quality Ranking & Auto-Failover:** Matches duplicate streams across your playlists, ranks higher-quality streams, switches automatically on playback errors, and adds an in-player `Sources (N)` selector.
- **Pre-Sync & Bulk Category / Channel Visibility Filters:** Selective category picker before downloading large playlists, bulk `Hide All` / `Show All` / `Only Matching` actions, fixed Show/Hide eye icons, and a Live TV `Show hidden channels (N)` toggle with per-channel eye controls.
- **Virtual-MAC STB Portal Support:** Adds Stalker/STB portal source onboarding using strictly user-supplied or generated virtual MAC identifiers (zero hardware MAC address reads).
- **EPG & SQLite Stability Fixes:** Resolves SQLDelight `NullPointerException` issues on EPG window queries and improves streaming XMLTV parsing reliability.

### Checksums & Signing
- **Package:** `com.thewizard.simplyplay.iptv` (`versionCode = 25`)
- **Size:** `6.5 MB` (`6,831,009 bytes`)
- **APK SHA-256:** `ff9eb4da3615a4c5e879ec0d26a762a7c5920f68d17fb4b5377f49358322bd79`
- **Signing Certificate SHA-256:** `d927b55f9423bc3afe661c9de80f8fcd054f28d7d28a2edeadf1662265adab67`

## `v1.1.3` (Build `22`) — 2026-12-17

### Direct Edition Highlights
- **100% Pure Empty-Shell BYOP:** Ships completely empty with zero bundled channels, zero pre-filled playlists, and zero built-in third-party directory URLs — matching full Bring-Your-Own-Playlist compliance.
- **Universal Non-Play Compatibility:** Tailored for Amazon Fire TV Stick/Cube, Huawei devices without GMS, AOSP TV boxes, and de-Googled Android (`Android 7.0+ / API 24+`). Hides Play Store rating/review prompts and routes studio links cleanly to `https://thewizardapps.com`.
- **All 22 Languages Bundled Offline:** Instant language switching across all 22 supported locales on Phone, Tablet, and TV without Play Core dynamic splits.
- **Core Media3 1.11.1 & TV Features:** Adaptive anti-freeze buffering, `#KODIPROP` ClearKey/Widevine DRM, Live TV Disk DVR timeshift, 2–4 screen Multi-View, LAN Wi-Fi QR Phone-to-TV cloning, `simplyplay://add` 1-tap onboarding, and AES-256-GCM encrypted `.siptv` backups.

### Checksums & Signing
- **Package:** `com.thewizard.simplyplay.iptv` (`versionCode = 22`)
- **Size:** `6.1 MB` (`6,369,709 bytes`)
- **APK SHA-256:** `beb2c46c980fd7158d461db2fe5ac744be2d7307c626dd13cb27f8db7d17d838`
- **Signing Certificate SHA-256:** `d927b55f9423bc3afe661c9de80f8fcd054f28d7d28a2edeadf1662265adab67`
