<p align="center">
  <img src="https://raw.githubusercontent.com/BS1388/GhostShare/main/Logo/logo.png" width="128" alt="GhostShare Logo" />
</p>

<p align="center">
  <b>GhostShare</b><br />
  <strong>System-level LSPosed module that removes tracking parameters from URLs in real time.</strong>
</p>

<p align="center">
  <a href="https://github.com/BS1388/GhostShare/releases/latest"><img src="https://img.shields.io/github/v/release/BS1388/GhostShare?label=Version&color=0A66C2&style=flat-square" alt="Latest Release" /></a>
  <img src="https://img.shields.io/badge/Platform-Android%209%2B-3DDC84?style=flat-square" alt="Android 9+" />
  <img src="https://img.shields.io/badge/API-libxposed%20102-4285F4?style=flat-square" alt="libxposed API 102" />
  <a href="https://github.com/BS1388/GhostShare/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-GPLv3-F57C00?style=flat-square" alt="GPLv3 License" /></a>
</p>

---

**Overview**

**GhostShare** (`io.github.bs1388.ghostshare`) is an LSPosed privacy module that runs directly inside `system_server`. Rather than running a persistent background service or accessibility listener, it intercepts link operations at the system level and strips tracking, referral, and affiliate parameters while preserving functional query parameters.

**How It Works**

* **Clipboard Interception:** Hooks `ClipboardService` (`setPrimaryClip` variants) inside `system_server`. Non-URL text bypasses immediately on a fast path, re-entrancy is isolated with `ThreadLocal` guards, and a silent 5-second notification offers one-tap **Undo** to restore the exact original link without re-cleaning.
* **Share Sheet Interception (Optional, Off by Default):** Hooks `ActivityTaskManagerService` / `ActivityManagerService` to clean URLs inside `ACTION_SEND`, `ACTION_SEND_MULTIPLE`, and `ACTION_CHOOSER` intents (`EXTRA_TEXT`, `EXTRA_HTML_TEXT`, `ClipData`, and nested `EXTRA_INTENT`) before delivery to the receiving app, without altering media streams or custom `Parcelable` extras.
* **Instagram `/share/` Resolution (Optional, Off by Default):** Resolves `instagram.com/share/` short links asynchronously on a background thread using cookie-free `HTTPS` `HEAD` requests (strict timeouts, hop limit, and `instagram.com` domain allowlist), extracting `next=` when redirected to a login page. A sequence counter and clipboard check ensure newer copies or undone clips are never overwritten.

**Cleaning & Rule Priority Logic**

1. **App Scope:** Checks the calling package against *Per-App Mode* (clean only selected apps) and *Bypass Mode* (never clean selected apps).
2. **Exception Domains:** Links from excluded domains and their subdomains are left untouched across clipboard cleaning, redirect unwrapping, short-link resolution, and share interception.
3. **Redirect Unwrapping:** Wrapper links (`l.facebook.com`, `google.com/url`, `youtube.com/redirect`, `out.reddit.com`, etc.) are unwrapped (up to 3 nested levels within a 40 ms time budget) and the real destination is cleaned.
4. **Site Rules:** Per-domain and subdomain **Always Keep** and **Also Remove** rules apply next. **Always Keep** always wins over **Also Remove** and the global parameter list. A lone `*` matches all parameters on that site.
5. **Tracking Parameters:** Remaining query and fragment parameters (including nested URLs) are matched against exact names and trailing-`*` prefix wildcards. Functional parameters (such as YouTube `v`, `t`, `start`, `list`, `index` and Reddit `context`) are preserved, and deleted defaults stay suppressed even after online updates.

**Key Features**

* **Rule Management:** Add, edit, pin, and bulk-manage parameters, exception domains, site rules, and redirect rules.
* **Online Rule Sources:** Fetch rules on demand from GhostShare, AdGuard, ClearURLs, or custom URLs (custom sources can be edited, reordered, and deleted). Network access happens only when you trigger an update or enable short-link resolution.
* **Link Tester:** Paste a link inside the app to preview the cleaned URL, removed parameters, unwrapped redirects, and short-link resolution using your active settings.
* **JSON Backup & Restore:** Export and import your configuration via the system file picker in Overwrite or Merge mode.
* **Quick Settings Tile:** Toggle the 5-second restore notification directly from Android Quick Settings.
* **Localization & Updates:** Full Persian and English interface with Material You dynamic colors and an in-app GitHub Releases update check.

**Installation**

1. Install an LSPosed-compatible framework supporting **libxposed API 101–102** (such as [LSPosed](https://github.com/LSPosed/LSPosed)).
2. Download and install the APK from the [latest release](https://github.com/BS1388/GhostShare/releases/latest).
3. Enable **GhostShare** in **LSPosed Manager** with scope set to **System Framework (`system`)** only.
4. Reboot once to load the module into `system_server`.

---

**License**

Copyright (C) 2026 [BS1388](https://github.com/BS1388). Licensed under the [GNU GPLv3](https://github.com/BS1388/GhostShare/blob/main/LICENSE).
