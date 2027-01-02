# SimplyPlay — Troubleshooting & Sideload FAQ

> Published by [**TheWizard Studio — TheWizardApps.com**](https://thewizardapps.com) · [Official SimplyPlay Page](https://thewizardapps.com/apps/simplyplay) · [Reddit (`r/SimplyPlayIPTV`)](https://www.reddit.com/r/SimplyPlayIPTV/) · Support: [`info@thewizardapps.com`](mailto:info@thewizardapps.com)

---

## "App not installed as package conflicts with an existing package"

**Why this happens:** Android requires an update to use the exact same signing key as the installed app.
- Apps downloaded from **Google Play** are signed by Google's Play App Signing key.
- The **Direct Universal APK** on GitHub Releases is signed directly by TheWizard Studio's upload/release certificate (`d927b55f...`).

Because the package ID (`com.thewizard.simplyplay.iptv`) is identical, Android blocks installing one directly over the other.

**How to switch cleanly without losing your playlists or favorites:**
1. Open your currently installed SimplyPlay -> **Settings -> Backups -> Export `.siptv` Backup** (save the file to *Downloads* or *Documents*, with an optional encryption password).
2. Uninstall the existing SimplyPlay app.
3. Install the new Direct APK (or Google Play version).
4. Open SimplyPlay -> **Settings -> Backups -> Restore `.siptv` Backup** (or simply tap the `.siptv` file in your file manager and pick **Open with SimplyPlay**).

> Future updates within the **Direct APK** line always use the same certificate (`d927b55f...`) and install cleanly on top without uninstalling.

---

## Black Screen, Audio-Only, or Stuttering on Older TV Boxes / Projectors

Some budget AOSP TV sticks or older Fire TV devices struggle with certain hardware HEVC/H.265/MPEG-TS codecs.

1. While watching the channel, open the **Player Quick Menu / Settings**.
2. Switch **Video Decoder** from **Auto / Hardware** to **Software** (saved per channel).
3. If live streams buffer intermittently on unstable Wi-Fi, adjust the playback buffer profile or enable **Adaptive Anti-Freeze Buffering** in Player Settings.

---

## Audio and Video Out of Sync (Lip-Sync Offset)

1. Open the in-player **Audio & Sync** controls while the channel or movie is playing.
2. Adjust **Audio Delay** from **`-1000 ms` to `+2000 ms`** in real time — SimplyPlay remembers this offset per channel/item.

---

## Phone-to-TV Wi-Fi QR Sync Cannot Connect

1. Make sure both your phone and TV are connected to the **same Wi-Fi network / subnet** (not mobile data, a guest Wi-Fi network with AP client isolation, or a phone VPN).
2. Confirm your router does not block local LAN port traffic between wireless clients.
3. **Instant Offline Workaround:** Export a `.siptv` backup file on your phone and transfer it to the TV via USB drive or *LocalSend*, then open it in SimplyPlay on the TV.

---

## My Playlist Shows Empty Channels or Fails to Parse

1. Test your playlist syntax locally in your browser using the zero-upload validator at [**thewizardapps.com/tools/m3u-validator**](https://thewizardapps.com/tools/m3u-validator).
2. Double-check whether your source is an **M3U/M3U8 URL**, **Xtream Codes** (`Server URL + Username + Password`), **STB Portal** (`Portal URL + Virtual MAC`), or **Jellyfin** (`Server URL + Username + optional Password`) and select the matching tab when adding the source.
3. Never share private playlist URLs, tokens, or Xtream credentials in public GitHub issues.

---

## STB Portal Returns HTTP 404 or HTTP 423 (Locked)

Starting in **`v1.1.6`**, SimplyPlay leaves `Serial Number`, `Device ID`, `Device ID 2`, and `Signature` **blank by default** (matching portals bound to blank STB profiles), sends requests sequentially for single-connection firewalls, and automatically probes `/c/` redirects and `/c/xpcom.common.js` (`ajax_loader`) endpoints.

- **If your portal returns `HTTP 423 (Locked)`:**
  1. Keep **Advanced STB IDs** blank first — most portals accept blank IDs and reject mismatched synthetic ones.
  2. If your provider specifically requires non-blank MAG hardware IDs, open the source settings, expand **Advanced STB IDs**, and tap **Fill Virtual MAG IDs** (or enter the exact `SN` / `Device ID` / `Device ID 2` / `Signature` assigned by your provider).
  3. Close any other active session on the same MAC address before retrying, as single-connection panels temporarily lock simultaneous logins.
- **If your portal returns `HTTP 404`:** Confirm the base portal URL (for example `http://portal.example.com/c/` or `http://portal.example.com/stalker_portal/c/`) and verify that your virtual MAC address is active with your provider.
- **If channels load but Live TV, Movies, or Series won't play:** Update to **`v1.1.7+`**, which forwards portal cookies (`mac`, `PHPSESSID`, balancer affinity), `X-User-Agent`, and `Referer` across stream redirects and HLS segments, protects single-use `play_token` Live streams from being opened twice by Disk DVR, and resolves Ministra 5.3+ multi-level VOD/Series file handles.

---

## MPD / DASH / DRM Streams or Custom Headers Fail to Open

Starting in **`v1.2.0`**, SimplyPlay parses extensionless `#KODIPROP:inputstream.adaptive.manifest_type=mpd|dash|hls|ism`, `drm_legacy`, Widevine / PlayReady / ClearKey (including multi-key Hex, Base64, Base64URL, and JWK), URL pipe headers (`|Origin=...&User-Agent=...`), `#EXTHTTP`, `#EXTVLCOPT` (`http-origin`, `http-cookie`), and DRM `license_key` pipe headers (`|Headers|R{SSM}|`) across Mobile Fullscreen, Multi-View, Cast, and Android TV Live Mini-Preview.

- Make sure your stream uses a valid ClearKey pair (`kidHex:keyHex` or Base64/JWK) or a reachable Widevine/PlayReady license URL.
- Hardware Widevine L1/L3 support depends on your specific device/ROM; ClearKey works on Android 7.0+ without vendor provisioning.

---

## Verifying the APK SHA-256 Checksum

Before installing on any device, you can confirm the downloaded `.apk` matches the official release hash for `v1.2.10`:

- **Expected SHA-256 (`SimplyPlay-universal.apk` / `SimplyPlay-v1.2.10-universal.apk`):**
  `8c93df73a959862cad55cdce4557d9a6f8adacca0f9160419fe2bf66728141c7`

### Linux / macOS
```bash
sha256sum SimplyPlay-universal.apk
# or on macOS:
shasum -a 256 SimplyPlay-universal.apk
```

### Windows (PowerShell)
```powershell
Get-FileHash .\SimplyPlay-universal.apk -Algorithm SHA256
```

### Android Certificate Verification (`apksigner`)
```bash
apksigner verify --print-certs SimplyPlay-universal.apk
# Signer #1 certificate SHA-256 digest: d927b55f9423bc3afe661c9de80f8fcd054f28d7d28a2edeadf1662265adab67
```
