# Telegram SafeMode, Channel Feeds & Built-in WS Proxy (Android Client Mod)

[![License: GPL-2.0](https://img.shields.io/badge/License-GPL%20v2-blue.svg)](https://www.gnu.org/licenses/gpl-2.0)
[![Platform](https://img.shields.io/badge/Platform-Android-green.svg)](https://developer.android.com)
[![Base: Official Telegram](https://img.shields.io/badge/Base-DrKLO%2FTelegram-blue.svg)](https://github.com/DrKLO/Telegram)

A privacy-focused, anti-censorship, and feature-enhanced modification for the official Telegram Android client.

This mod introduces four major integrated subsystems:
1. **SafeMode (Stealth Privacy System & Centralized Hub):** Completely hide selected chats, folders, feeds, proxy settings, contacts, call history, and notifications behind a zero-footprint, search-bar-activated secret mode, managed via a dedicated, unified settings hub.
2. **In-App GitHub OTA Updates (Stealth Auto-Updater):** Native update engine synced with GitHub Releases API, featuring complete stealth suppression in Safe Mode, atomic `.tmp` staging, and intelligent download caching.
3. **Feeds in Folders (Aggregated Channel Streams):** Seamlessly aggregate multiple channels into clean, unified, and scrollable chronological news feeds attached directly to your chat folders.
4. **Built-in Native WS Proxy (Anti-Censorship Engine):** Embedded high-performance WebSocket/MTProto proxy daemon based on [tg-ws-proxy-android](https://github.com/amurcanov/tg-ws-proxy-android) with Cloudflare CDN balancing, independent proxy routing, and upload stall recovery.

<img width="484" height="1010" alt="SafeMode" src="https://github.com/user-attachments/assets/a59d16c7-9359-41da-ba41-1ec05ba780c2" />

---

## 📑 Table of Contents

- [Features](#-features)
  - [1. SafeMode & Stealth Privacy](#1-safemode--stealth-privacy)
  - [2. In-App GitHub OTA Updates](#2-in-app-github-ota-updates)
  - [3. Feeds in Folders (Channel Aggregation)](#3-feeds-in-folders-channel-aggregation)
  - [4. Built-in Native WS Proxy (Anti-Censorship Engine)](#4-built-in-native-ws-proxy-anti-censorship-engine)
- [Quick Start Guide](#-quick-start-guide)
  - [Step 1: Set Up Secret Mode](#step-1-set-up-secret-mode)
  - [Step 2: Configure Centralized SafeMode Hub & Stealth Rules](#step-2-configure-centralized-safemode-hub--stealth-rules)
  - [Step 3: Check and Install OTA Updates](#step-3-check-and-install-ota-updates)
  - [Step 4: Create and Manage Feeds](#step-4-create-and-manage-feeds)
  - [Step 5: Configure Built-in Proxy](#step-5-configure-built-in-proxy)
  - [Step 6: Hide / Reveal Content](#step-6-hide--reveal-content)
  - [Step 7: Export & Sync Across Devices](#step-7-export--sync-across-devices)
  - [Step 8: Lock & Return to Safe Mode](#step-8-lock--return-to-safe-mode)
- [Commands Reference](#-commands-reference)
- [How to Build from Source](#-how-to-build-from-source)
- [Technical Architecture](#-technical-architecture)
- [Credits & Acknowledgements](#-credits--acknowledgements)
- [Disclaimer & License](#-disclaimer--license)

---

## ✨ Features

### 1. SafeMode & Stealth Privacy

* **Centralized SafeMode Settings Hub:** A dedicated settings activity (`SafeModeSettingsActivity`) consolidated directly into main Telegram Settings. Houses mode status, password management, auto-lock timers, security toggles, proxy settings, and updater controls with theme-adaptive, underlined input fields.
* **Zero-Footprint Activation:** No lock icons, PIN prompts, or suspicious UI artifacts in SafeMode. Activation and unlocking can be triggered via the Settings search bar (`*/<password>`) or directly from the SafeMode settings screen.
* **Cryptographic Security:** Passwords are hashed using salted `PBKDF2-HMAC-SHA1` (65,536 iterations, computed asynchronously) with timing-attack mitigations (`MessageDigest.isEqual`) and an automatic lockout cooldown after 5 failed attempts.
* **Deep System-Wide Sanitization:** When SafeMode is active (locked), all hidden items are completely filtered out from:
  * Chat lists, folder tabs, and search suggestions.
  * In-chat forward menus (`ShareAlert`), frequent hints, and recent forwarding targets.
  * Call history log (`CallLogActivity`) and active group call banners.
  * Local and global message search results (with pagination auto-recovery).
  * Contacts, birthday reminders, and shortcut widgets.
  * Shared media tabs (common groups, channel recommendations, audio, docs, links, and polls).
  * Saved Messages 2.0 (messages forwarded from or referencing hidden channels/chats are stripped while preserving local database caches).
  * System home screen widgets (Chats, Contacts, and Feed widgets).
  * Android direct share targets and dynamic app shortcuts.
* **Notification Masking & Suppression:** Push notifications, previews, and vibration/sound from hidden chats are blocked while in safe mode. Unread counters for hidden chats are subtracted from app icon badges.
* **Cross-Device Encrypted Backup & Sync (`*/export`):** Securely export your entire hidden configuration (chats, folders, feeds, proxy parameters, and timers) into an AES-256-GCM encrypted `.tgsm` file sent directly to Saved Messages. Completely hidden in Safe Mode; tap on the file in Secret Mode to restore or merge settings seamlessly.
* **Storage & Cache Concealment:** Exact byte-for-byte concealment of hidden media files in "Data and Storage" and "Storage Usage", with instantaneous 0 ms calculation without jumps, lags, or metadata leaks.
* **Independent Stealth Visibility Rules:** Granular, separate toggles to hide the SafeMode Settings hub, News Feeds, and Proxy controls in Safe Mode independently.
* **Folder Settings Stealth:** Hidden folders are completely hidden from the "Chat Folders" settings list in Safe Mode, with quick toggle controls and secret dot badges in Secret Mode.
* **OS-Level Screen Protection (`FLAG_SECURE`):** Configurable toggles in SafeMode Settings to block screenshots/screen recordings and blackout app preview snapshots in the Android task switcher (Recents).
* **Audio Focus & Background Playback:** Transient audio focus management prevents background players (such as YouTube) from losing volume permanently after listening to voice notes.
* **Hardware Volume Key Protection:** Disabled unexpected auto-playback of round videos and voice messages triggered by accidental volume button clicks.
* **Configurable Auto-Lock Timers:** Automatically reverts to safe mode after a configurable background timeout or upon switching accounts.
* **Full Multi-Language Localization:** 100% native translations for all SafeMode menus, feeds, proxy options, and updater dialogs across 10 languages (EN, RU, UK, DE, ES, IT, PT-BR, NL, AR, KO).

---

### 2. In-App GitHub OTA Updates

* **Direct GitHub Releases Sync:** Automated and manual release checker connected directly to the official GitHub repository releases API (`GitHubUpdateController`).
* **Stealth Guard Protection:** Update notifications and release popups are completely silenced in Safe Mode by default, preventing unexpected dialogs from revealing that a modified client is installed. An optional toggle allows notifications in Safe Mode if desired.
* **Safe Atomic Downloads:** APKs are downloaded to temporary `.tmp` files with size verification and multi-hop HTTP redirect handling before being renamed to `.apk`.
* **Smart Download Cache:** If the update APK has already been downloaded and verified via package archive inspection, the updater skips re-downloading and immediately prompts to "Install".
* **Automatic Storage Cleanup:** Deletes older downloaded update APKs upon fetching a new release, ensuring installation packages do not accumulate on device storage.
* **Permission Guard Recovery:** Seamlessly handles Android 8.0+ `REQUEST_INSTALL_PACKAGES` permissions, guiding the user to system settings and automatically launching the package installer upon returning to the app without requiring repeated clicks.

---

### 3. Feeds in Folders (Channel Aggregation)

* **One Feed per Folder:** Pin a dedicated, virtual news feed at the top of any folder (or the main "All Chats" list).
* **Multi-Channel Chronological Stream:** Merges posts from all chosen channels in real time with exact time-based sorting.
* **Composite SQL Pagination:** Uses a composite cursor `(date, uid, mid)` for SQLite queries, preventing missing posts or duplicate items across channels.
* **Native Forward Headers:** Feed items dynamically render author and channel tags using native Telegram headers (`fwd_from`), eliminating redundant UI elements.
* **Window-Based Fast Loading:** Opens directly on the oldest unread post across all sources rather than forcing a full download from the latest post.
* **Bi-directional History & Gap Healing:** Seamlessly scrolls forward and backward through time without jitter or unexpected scroll jumps upon touch release. Detects and patches message sequence gaps on the fly without network spikes.
* **Two-Way Read Synchronization:** Scrolling through the feed marks messages as read in the underlying source channels, updating unread counters locally and syncing with the server.
* **Reactions & Discussion Comments:** Native reaction assignment and direct opening of discussion/comment threads for individual feed posts.
* **Player Aspect Ratio Fix:** Videos playing within feeds and chats preserve their original aspect ratio on wide and folding displays without edge cropping.
* **Full Feed Profile & Shared Media Aggregation:**
  * **Channels Tab (`TAB_FEED_CHANNELS`):** Manage channel sources with a "Select All" toggle directly from the feed profile.
  * **Posts / Stories Tab (`TAB_FEED_POSTS`):** View aggregated channel stories/posts in a multi-column grid with pinch-to-zoom support.
  * **Media, Audio, Files, Links, GIFs & Polls:** Aggregated tabs pull from all feed sources simultaneously, supported by a flood-protected, rate-limited queue with tail buffering.
* **Custom Playlists:** Unified audio and voice message playlist queues that span across all channels in the feed.

---

### 4. Built-in Native WS Proxy (Anti-Censorship Engine)

* **Embedded Native Core:** Integrated Rust-based proxy daemon (`libtgwsproxy.so`) connected via JNA, based on [tg-ws-proxy-android](https://github.com/amurcanov/tg-ws-proxy-android). Runs entirely locally on `127.0.0.1`.
* **Zero External Dependencies:** No third-party VPN apps or external proxy clients required; works out of the box on `arm64-v8a`, `armeabi-v7a`, and `x86_64` architectures.
* **Independent Proxy Operation:** Fully decoupled from Telegram's standard "Use Proxy" switch. Toggling external proxies or connecting through a system VPN will never unexpectedly turn off or hijack your built-in proxy settings.
* **Anti-Censorship & Cloudflare Balancing:**
  * Auto-balancing across 20+ built-in Cloudflare CDN edge endpoints.
  * Supports custom Cloudflare reverse-proxy domains.
  * Obfuscates MTProto traffic into standard TLS/WebSocket connections (`dd...` secret format).
* **Upload Stall Recovery:** Detects stalled media upload streams and automatically recycles hung socket connections without restarting the whole client.
* **Stealth Integration (Ghost Proxy Mode):**
  * Option to hide the proxy top-bar icon and settings in SafeMode (**Settings $\rightarrow$ SafeMode Settings $\rightarrow$ Hide proxy in safe mode**).
  * In Ghost Mode, the proxy continues running silently in the background to maintain connectivity without revealing its presence in the UI.
* **Full Tuning & Diagnostics:**
  * Customizable bind port (default: `1443`).
  * Configurable connection pool size (`2`, `4`, or `6` WebSocket streams).
  * Non-destructive random MTProto secret key generator.
  * Thread-safe built-in live log viewer with severity filters (`ALL`, `INFO`, `ERROR`) and one-tap clipboard export.

---

## 🚀 Quick Start Guide

> **Tip:** It is strongly recommended to disable battery optimization for this application in your system settings (Set to **"No restrictions" / "No limits"**).

### Step 1: Set Up Secret Mode
1. Open the app and go to **Settings**.
2. Tap the **Search** (🔍) icon in the top right.
3. Type `*/your_password` (e.g., `*/alpha123`) and press **Enter / Search** on your keyboard.
4. You will see a confirmation toast: *Password set! Mode activated*.
5. A **Lock** icon will appear in the main chat screen action bar, indicating that Secret Mode is currently **unlocked**.

---

### Step 2: Configure Centralized SafeMode Hub & Stealth Rules
1. Open **Settings** and tap the new **SafeMode Settings** section (or unlock it via the search bar).
2. Here you can configure all mod parameters in one place:
   * **Status & Access:** View active mode, enter secret mode, change password with clean underlined fields, and set the auto-lock timer.
   * **Visibility & Stealth:** Set independent visibility toggles:
     * *Hide settings in safe mode:* Hides the entire SafeMode settings row when locked.
     * *Hide feeds in safe mode:* Hides news feeds from chat folders when locked.
     * *Hide proxy in safe mode:* Hides proxy configuration and status icons when locked (maintains background connectivity in Ghost Mode).
   * **Security:** Enable/disable screenshot restrictions and recents window blackouts.

---

### Step 3: Check and Install OTA Updates
1. Go to **Settings** $\rightarrow$ **SafeMode Settings**.
2. Under **App Updates**, tap **Check for updates** to fetch the latest release from GitHub.
3. If an update is available:
   * Tap **Update** to download the APK with a live MB/percentage progress indicator.
   * If already downloaded, the button automatically displays **Install**.
   * If installation permission is required, tap **Settings**, enable *Allow from this source*, and return — installation will launch automatically.
4. Customize update behavior:
   * **Auto-check updates:** Toggle automatic periodic checks in the background.
   * **Alerts in safe mode:** Keep disabled to ensure update popups never appear while in Safe Mode (Stealth Guard).

---

### Step 4: Create and Manage Feeds
1. Long-press on any **Folder Tab** (or the **All Chats** tab).
2. In the popup menu, select **Show news feed**.
3. A pinned **Feed** item will appear at the top of that folder list.
4. Tap the feed to open the aggregated stream, or open its profile to configure channel sources.
5. Long-press the pinned **Feed** item at any time to:
   * Reconfigure channel sources.
   * Toggle visibility (**Hide news feed**).
   * Toggle Secret-Only visibility (**Show only in secret mode** / **Show always**).

---

### Step 5: Configure Built-in Proxy
1. Go to **Settings** $\rightarrow$ **SafeMode Settings** (or tap the **Shield / Proxy** icon in the top bar of the main chat list).
2. Enable **Use built-in proxy**.
3. Tap **Built-in proxy settings** to customize:
   * Local port and connection pool size (2 / 4 / 6).
   * Cloudflare CDN balancing and custom domain.
   * Generate a fresh MTProto secret key (`dd...`).
   * View live connection logs.

---

### Step 6: Hide / Reveal Content
* **Hiding Chats & Channels:** Select one or more chats $\rightarrow$ tap the **Block / Hide (🚫)** icon in the top action bar.
* **Hiding Folders:** Long-press a folder tab $\rightarrow$ tap **Hide folder**.
* **Visual Marker:** When unlocked in Secret Mode, all hidden items (chats, folders, feeds) display a discreet purple indicator dot (`●`).

---

### Step 7: Export & Sync Across Devices
1. While in Secret Mode, open **Settings** and tap the **Search (🔍)** icon.
2. Type `*/export` and press **Enter / Search**.
3. An encrypted configuration file (`SafeMode_Backup.tgsm`) is created and sent to your **Saved Messages**.
4. On your second device, enter Secret Mode, open **Saved Messages**, and tap the `.tgsm` file to review and apply or merge your settings.
*(Note: In Safe Mode, this message is completely invisible in Saved Messages and searches).*

---

### Step 8: Lock & Return to Safe Mode
To instantly lock the app and hide all protected items:
* Tap the **Lock** icon in the top action bar of the main chat list.
* Or enter `*/<your_password>` into the Settings search bar.
* Or let the **Auto-Lock Timer** lock the app automatically after minimizing.

---

## 🛠 Commands Reference

Type these commands directly into the **Settings Search Bar** and press **Enter / Search** on your keyboard:

| Command | Description | Example |
| :--- | :--- | :--- |
| `*/<password>` | Initial password setup **OR** unlock/lock toggle | `*/mysecret123` |
| `*/<old_pass> <new_pass>` | Change existing password | `*/mysecret123 newpass456` |
| `*/export` | Export encrypted settings backup (`.tgsm`) to Saved Messages | `*/export` |
| `*/time <minutes>` | Set the background auto-lock timeout | `*/time 1.5` *(90 seconds)* |
| `*/time 0` | Lock immediately when the app is minimized | `*/time 0` |
| `*/time 0.25` | Lock after 15 seconds in the background | `*/time 0.25` *(or `*/time 0,25`)* |
| `*/time -1` | Disable automatic background locking | `*/time -1` |

---

## 🔨 How to Build from Source

This patch is built against the official Telegram for Android open-source repository.

### Prerequisites
* **Android Studio** (Koala / Ladybug or newer).
* **JDK 17** & **Android SDK Platform 35+**.
* **NDK:** Version `27.2.12479018` (configured in `build.gradle`).
* **Telegram API Credentials:**
  1. Log in to [my.telegram.org](https://my.telegram.org).
  2. Navigate to **API development tools**.
  3. Create an application to obtain your `APP_ID` and `APP_HASH`.
* **Firebase Project** (optional, required for Google FCM push notifications without Google Play Store distribution).
* **Signing Key** (`release.keystore`) for generating release APKs.

---

### Build Steps

#### 1. Clone the Official Telegram Repository (with Submodules)
> ⚠️ **Important:** Telegram uses nested Git submodules for sub-components (such as `jlatexmath`). You **must** clone with `--recursive --shallow-submodules` for the project to compile properly.

```bash
git clone --recursive --shallow-submodules https://github.com/DrKLO/Telegram.git Telegram
cd Telegram
```

#### 2. Apply the SafeMode & WS Proxy Patch
Place your patch file (e.g. `Telegram-SafeMode.patch`) in the root directory of the repository and apply it:

```bash
git apply Telegram-SafeMode.patch
```

*(Alternatively: `patch -p1 < Telegram-SafeMode.patch`)*

#### 3. Native Libraries & Dependencies
The patch includes the pre-compiled `libtgwsproxy.so` binaries in `TMessagesProj/jni/` for the following ABIs:
* `arm64-v8a`
* `armeabi-v7a`
* `x86_64`

JNA runtime bindings (`net.java.dev.jna:jna:5.16.0@aar`) and ProGuard keep-rules are automatically configured in `TMessagesProj/build.gradle` and `proguard-rules.pro`.

#### 4. Configure API Credentials
Open `TMessagesProj/src/main/java/org/telegram/messenger/BuildVars.java` and enter your credentials:

```java
public static int APP_ID = 1234567; // Replace with your APP_ID
public static String APP_HASH = "0123456789abcdef0123456789abcdef"; // Replace with your APP_HASH
```

#### 5. Configure Firebase Push Notifications (Google FCM)
> Skipping this step keeps notifications working via Telegram's built-in Keep-Alive service, while configuring FCM enables native Google Play Services push delivery.

1. Open [Firebase Console](https://console.firebase.google.com/), create a single project, and add your Android apps matching your build variants (by default: `org.telegram.messenger`, `org.telegram.messenger.beta`, and `org.telegram.messenger.web`).
2. Verify that **Firebase Cloud Messaging API (V1)** is enabled under **Project Settings $\rightarrow$ Cloud Messaging**.
3. Download the unified `google-services.json` from **Project Settings $\rightarrow$ General** and place it in:
   * `TMessagesProj/google-services.json`
   * `TMessagesProj_App/google-services.json`
   * `TMessagesProj_AppStandalone/google-services.json`
   * `TMessagesProj_AppHockeyApp/google-services.json` *(if building beta variants)*
4. Under **Project Settings $\rightarrow$ Service accounts**, click **Generate new private key** to download the Admin SDK JSON key file.
5. Log in to [my.telegram.org](https://my.telegram.org) $\rightarrow$ **API development tools**, paste/upload this Service Account JSON into **Push credentials $\rightarrow$ FCM**, and save changes.

#### 6. Signing, Compilation & Run
1. Place your signing key into `TMessagesProj/config/release.keystore` (or configure `RELEASE_KEY_*` in `gradle.properties`, or enter passwords directly in the Android Studio signing wizard).
2. Open the project in **Android Studio** and let Gradle sync complete.
3. **For Release APK:** Navigate to **Build $\rightarrow$ Generate Signed App Bundle or APK**, select module **`TMessagesProj_App`**, and choose:
   * **`afatRelease`**: Standard universal APK (package `org.telegram.messenger`), with ProGuard/R8 enabled. Best for general distribution.
   * **`afatStandalone`**: Independent release APK (package `org.telegram.messenger.web`), can be installed alongside the official Telegram client.
4. **For Debugging:** Select build variant **`afatDebug`** and click **Run**.

---

## 🔬 Technical Architecture

```
                                ┌────────────────────────┐
                                │  SecretModeController  │
                                └───────────┬────────────┘
                                            │
         ┌───────────────────┬──────────────┴──────┬───────────────────┬───────────────────┐
         ▼                   ▼                     ▼                   ▼                   ▼
┌──────────────────┐┌──────────────────┐┌──────────────────┐┌──────────────────┐┌──────────────────┐
│   Stealth Mode   ││  SafeMode Hub &  ││  Virtual Feeds   ││ Native WS Proxy  ││   OTA Updates    │
│  - Hiding Engine ││   Settings UI    ││  - Virtual Peers ││  - WsProxyCtrl   ││  - GitHub API    │
│  - Push Firewall ││  - Password/Lock ││  - SQL Composite ││  - JNA Bridge    ││  - Stealth Guard │
│  - FLAG_SECURE   ││  - Visibility    ││  - Read Tracker  ││  - CDN/Recovery  ││  - Auto-Installer│
└──────────────────┘└──────────────────┘└──────────────────┘└──────────────────┘└──────────────────┘
```

* **Virtual Peer Isolation:** Feeds use virtual IDs calculated as `VIRTUAL_FEED_ALL_ID - folderId` (`-99990000000000L`). All network calls directed at these virtual IDs are intercepted and blocked at the controller layer, preventing invalid MTProto requests (`400 CHANNEL_INVALID`).
* **Composite SQL Cursors:** Historical feed data is queried from SQLite using `(date, uid, mid)` composite comparisons, preventing gaps when combining channels with overlapping internal message IDs.
* **Tail Buffer Aggregation:** Media loading across multiple channels uses dynamic tail buffers (`feedMediaTails`) synchronized against a moving `safeDate` threshold, preventing dense channels from starving slower channels.
* **Adaptive Rate Limiter:** An internal queue (`feedSendRequest`) restricts parallel server calls (`FEED_MEDIA_PARALLEL = 4`) and enforces burst intervals to avoid triggering Telegram's `FLOOD_WAIT` limits.
* **Native Proxy Bridge:** `WsProxyController` interacts with `libtgwsproxy.so` through JNA interfaces (`StartProxy`, `StopProxy`, `SetCfProxyConfig`, `GetStats`). It handles upload socket stall recovery and routes traffic independently from Telegram's standard external proxy settings.

---

## 🤝 Credits & Acknowledgements

* **Base Client:** Official [Telegram for Android](https://github.com/DrKLO/Telegram) by Telegram Messenger LLP.
* **Proxy Core:** [tg-ws-proxy-android](https://github.com/amurcanov/tg-ws-proxy-android) by [@amurcanov](https://github.com/amurcanov) for the native WebSocket/MTProto proxy daemon implementation.

---

## ⚠️ Disclaimer & License

### Disclaimer
This is an independent, open-source modification. It is not affiliated with, maintained, authorized, endorsed, or sponsored by Telegram Messenger Inc. Use at your own discretion.

### License
This modification is distributed under the terms of the **GNU General Public License v2.0 (GPLv2)**, consistent with the upstream licensing of the official [Telegram for Android](https://github.com/DrKLO/Telegram) client.
