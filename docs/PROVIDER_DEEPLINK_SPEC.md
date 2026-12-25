# SimplyPlay (`simplyplay://add`) Provider Portal & File-Open Integration Spec

> **Brand & Compliance Note (BYOP Neutrality):** SimplyPlay (by [TheWizardApps.com](https://thewizardapps.com) · [SimplyPlay Official Page](https://thewizardapps.com/apps/simplyplay)) is a **100% neutral Bring-Your-Own-Playlist (BYOP) media player** with **zero bundled channels, zero pre-configured portals, and zero affiliate revenue share**. This specification documents the open `simplyplay://` URI scheme and Android file/share MIME intents so any legal broadcaster, corporate IPTV/intranet admin, FAST channel aggregator, or WHMCS customer portal can give their subscribers a **1-tap Phone -> TV onboarding flow**.
>
> Support & developer inquiries: `info@thewizardapps.com`

---

## 1. The 12-Second Phone + TV Flow

Instead of asking customers to type 80-character `http://...` M3U links with a TV remote:

1. **Phone Tap (or WhatsApp/Telegram/Email `.m3u`/`.m3u8` Tap):** User taps **"Open in SimplyPlay"** on their Android phone.
2. **1-Tap Anti-CSRF Sheet:** SimplyPlay opens directly to a confirmation sheet showing the host name, optional Xtream API upgrade toggle, and editable provider title. User taps **Add & Load Now**.
3. **Phone-to-TV Bridge:** Immediately after import completes on a phone/tablet, SimplyPlay offers **Scan TV QR Now**. The user scans the QR code shown on SimplyPlay (Android TV / Google TV) and the TV clones providers, favorites, playlists, and subtitle keys over local Wi-Fi in seconds.

---

## 2. `simplyplay://add` Deep-Link Reference

### A. M3U / M3U8 URL Mode

```text
simplyplay://add?url=<PERCENT_ENCODED_M3U_URL>&name=<DISPLAY_NAME>&epg=<PERCENT_ENCODED_XMLTV_URL>&ua=<CUSTOM_USER_AGENT>
```

| Parameter | Required | Notes |
| :--- | :---: | :--- |
| `url` (alias `m3u`) | **Yes** | Percent-encoded `http://` or `https://` playlist URL. Plain `http://` and `https://` only; `javascript:`, `file://`, and `content://` URLs inside `url=` are rejected. |
| `name` (alias `title`) | No | Friendly provider display name (up to 64 printable characters; control characters stripped). Defaults to the URL host. |
| `epg` (alias `xmltv`) | No | Percent-encoded `http://` or `https://` XMLTV guide URL (`xmltv.xml` or `.xml.gz`). |
| `ua` (alias `user_agent`) | No | Custom HTTP `User-Agent` header stored on the provider profile. |

> **Automatic Xtream Detection:** If `url` points to a standard `get.php?username=...&password=...` M3U endpoint, SimplyPlay automatically detects the server credentials and offers a toggle in the confirmation sheet to connect via native Xtream API for faster Movies, Series, and Catch-Up metadata.

### B. Native Xtream Mode

```text
simplyplay://add?type=xtream&server=<PERCENT_ENCODED_BASE_URL>&username=<USER>&password=<PASS>&name=<DISPLAY_NAME>&epg=<OPTIONAL_XMLTV_URL>&ua=<OPTIONAL_USER_AGENT>
```

| Parameter | Required | Notes |
| :--- | :---: | :--- |
| `type` | Recommended | Set to `xtream` (auto-inferred if `server` + `username` + `password` are present). |
| `server` (alias `host`) | **Yes** | Base portal URL (`https://portal.example.com:8443`). Stored credentials use OS Keystore/Vault encryption at rest. |
| `username` (alias `user`) | **Yes** | Subscriber username (max 4,096 chars total URI budget). |
| `password` (alias `pass`) | **Yes** | Subscriber password. Masked by default in the 1-tap confirmation dialog with an explicit reveal eye toggle. |
| `name` (alias `title`) | No | Friendly provider name shown in SimplyPlay. |
| `epg` (alias `xmltv`) | No | Optional override XMLTV URL if different from the server's default `xmltv.php`. |
| `ua` (alias `user_agent`) | No | Optional custom `User-Agent`. |

### C. Personal Jellyfin Server Mode

```text
simplyplay://add?type=jellyfin&server=<PERCENT_ENCODED_JELLYFIN_URL>&user=<USERNAME>&pass=<OPTIONAL_PASSWORD>&name=<DISPLAY_NAME>
```

| Parameter | Required | Notes |
| :--- | :---: | :--- |
| `type` | Recommended | Set to `jellyfin`. |
| `server` (alias `host` / `url`) | **Yes** | Base Jellyfin URL (e.g. `http://192.168.1.50:8096` or `https://media.example.com`). Trailing `/web` or `/web/index.html` paths are stripped automatically. |
| `username` (alias `user`) | **Yes** | Jellyfin user name. |
| `password` (alias `pass`) | No | Optional for local/LAN Jellyfin accounts configured without a password. |
| `name` (alias `title`) | No | Friendly server display name shown in SimplyPlay. |

### D. Virtual-MAC STB Portal Mode

```text
simplyplay://add?type=stalker&portal=<PERCENT_ENCODED_PORTAL_URL>&mac=<VIRTUAL_MAC>&name=<DISPLAY_NAME>&sn=<OPTIONAL_SN>&device_id=<OPTIONAL_DEV_ID>&device_id2=<OPTIONAL_DEV_ID2>&signature=<OPTIONAL_SIG>&epg=<OPTIONAL_XMLTV_URL>&ua=<OPTIONAL_USER_AGENT>
```

| Parameter | Required | Notes |
| :--- | :---: | :--- |
| `type` | Recommended | Set to `stalker` (alias `stb`). |
| `portal` (alias `server` / `url`) | **Yes** | Portal base URL (`http://portal.example.com/c/`). |
| `mac` | **Yes** | User-supplied virtual MAC profile identifier (`00:1A:79:XX:XX:XX`). SimplyPlay never reads device hardware MAC addresses. |
| `name` (alias `title`) | No | Friendly portal display name. |
| `sn` (alias `serial_number`) | No | Optional virtual STB serial number override (defaults to blank). |
| `device_id` (alias `dev_id`) | No | Optional virtual Device ID override (defaults to blank). |
| `device_id2` (alias `dev_id2`) | No | Optional virtual Device ID 2 override (defaults to blank). |
| `signature` (alias `sig`) | No | Optional virtual STB signature override (defaults to blank). |
| `epg` (alias `xmltv`) | No | Optional override XMLTV URL if different from the portal's native `get_epg_info` guide. |
| `ua` (alias `user_agent`) | No | Optional custom HTTP `User-Agent`. |

---

## 3. Android Chrome `intent://` Button with Automatic Play Store Fallback

Modern mobile browsers (Chrome, Edge, Samsung Internet) support `intent://` links that launch SimplyPlay if installed and fall back cleanly to Google Play if not:

```html
<!-- Raw deep link (works everywhere SimplyPlay is installed, e.g. WebViews, WhatsApp, emails) -->
<a href="simplyplay://add?url=https%3A%2F%2Fexample.com%2Fplaylist.m3u8%3Ftoken%3Dabc&amp;name=Example%20TV&amp;epg=https%3A%2F%2Fexample.com%2Fguide.xml.gz">
  Open in SimplyPlay
</a>

<!-- Chrome Android Intent URI with automatic Google Play Store fallback -->
<a href="intent://add?url=https%3A%2F%2Fexample.com%2Fplaylist.m3u8%3Ftoken%3Dabc&amp;name=Example%20TV#Intent;scheme=simplyplay;package=com.thewizard.simplyplay.iptv;S.browser_fallback_url=https%3A%2F%2Fplay.google.com%2Fstore%2Fapps%2Fdetails%3Fid%3Dcom.thewizard.simplyplay.iptv;end">
  1-Tap Open in SimplyPlay (Android)
</a>
```

---

## 4. WHMCS / Client Portal Templates (Smarty / PHP / HTML)

### WHMCS Service Details Card (M3U Mode)

```smarty
{assign var="m3uEncoded" value=$service_m3u_url|escape:'url'}
{assign var="epgEncoded" value=$service_xmltv_url|escape:'url'}
{assign var="nameEncoded" value=$product_name|escape:'url'}

<a class="btn btn-primary btn-block"
   href="intent://add?url={$m3uEncoded}&amp;name={$nameEncoded}&amp;epg={$epgEncoded}#Intent;scheme=simplyplay;package=com.thewizard.simplyplay.iptv;S.browser_fallback_url=https%3A%2F%2Fplay.google.com%2Fstore%2Fapps%2Fdetails%3Fid%3Dcom.thewizard.simplyplay.iptv;end">
  Launch in SimplyPlay (1-Tap Phone + TV QR)
</a>
```

### WHMCS Service Details Card (Native Xtream Mode)

```smarty
{assign var="serverEncoded" value=$xtream_server_url|escape:'url'}
{assign var="userEncoded" value=$service_username|escape:'url'}
{assign var="passEncoded" value=$service_password|escape:'url'}
{assign var="nameEncoded" value=$product_name|escape:'url'}

<a class="btn btn-success btn-block"
   href="intent://add?type=xtream&amp;server={$serverEncoded}&amp;username={$userEncoded}&amp;password={$passEncoded}&amp;name={$nameEncoded}#Intent;scheme=simplyplay;package=com.thewizard.simplyplay.iptv;S.browser_fallback_url=https%3A%2F%2Fplay.google.com%2Fstore%2Fapps%2Fdetails%3Fid%3Dcom.thewizard.simplyplay.iptv;end">
  Connect Xtream in SimplyPlay
</a>
```

---

## 5. File Open & Share Intents (`.m3u`, `.m3u8`, `.siptv`, `.m3u.gz`)

SimplyPlay registers Android `ACTION_VIEW` (both `content://` and `file://` schemes) and `ACTION_SEND` (`EXTRA_STREAM` + `EXTRA_TEXT`) handlers for:

- **MIME types:**
  - `audio/x-mpegurl`, `application/x-mpegurl`, `audio/mpegurl`, `application/vnd.apple.mpegurl`, `application/mpegurl`, `application/x-scpls`, `audio/x-scpls`
  - `application/json`, `application/octet-stream` (matched by extension / header inspection)
- **File extensions:** `.m3u`, `.m3u8`, `.siptv` (case-insensitive, including `.M3U`, `.M3U8`, `.SIPTV`)
- **Limits & Safety Checks:**
  - Hard 35 MB decompressed read budget to guard against ZIP/gzip bombs or out-of-memory imports.
  - Binary files accidentally routed through `*/*` (MP4, MKV, PDF, ZIP) are detected via NUL-byte inspection and cleanly rejected.
  - Automatic `.m3u.gz` gzip decompression and UTF-8 BOM stripping.
  - Files sent via WhatsApp, Telegram, Gmail, or Android Files always open the **1-Tap confirmation dialog** before mutating the local library (no silent background overwrites).
