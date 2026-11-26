# Sanyo hi352l (HiSilicon Hi3751V350) - TV Setup & Restore Guide

This TV has been debloated and upgraded with a clean, native Apple TV style launcher (`com.gathin.tvhome`).

---

## 1. Summary of Changes

* **Active Primary Home Screen**: **Couch TV** (`app.couchtv.launcher`) — Scenic rotating 3D glass clock backgrounds, people profiles, and Watch Next shelf.
* **Alternative Home Screen Installed**: Apple TV style launcher (`com.gathin.tvhome`) with custom mountain lake wallpaper and frosted glass dock.
* **To Switch Primary Launchers Anytime**:
  * Set **Couch TV** as primary:
    ```powershell
    .\tools\venv\Scripts\python.exe tools\tv.py "cmd package set-home-activity --user 0 app.couchtv.launcher/.MainActivity"
    ```
  * Set **Apple TV Launcher** as primary:
    ```powershell
    .\tools\venv\Scripts\python.exe tools\tv.py "cmd package set-home-activity --user 0 com.gathin.tvhome/.MainActivity"
    ```
  * Restore **Original Sanyo Stock Home**:
    ```powershell
    .\tools\venv\Scripts\python.exe tools\tv.py "pm enable --user 0 com.vstv.Taurus.launcher; cmd package set-home-activity --user 0 com.vstv.Taurus.launcher/.activity.MainActivity"
    ```
* **Dock Apps (4 slots)**:
  1. YouTube TV (`com.google.android.youtube.tv`)
  2. Media Center (`com.vstv.mediacenterhis`)
  3. Prime Video (`com.amazon.avod.thirdpartyclient`)
  4. NetMirror (`app.netmirror.newtv`)
* **Grid Apps (Scroll Down)**: Aptoide TV (`cm.aptoidetv.pt`), Miracast, Browser, Settings, etc.
* **Inputs Pill (Top Right)**: Direct access to TV inputs (HDMI 1, HDMI 2, AV, DTH source picker via `com.vstv.input`).
* **Settings & Wi-Fi Pills**: Frosted pill buttons top right.
* **AdGuard Private DNS**: Configured to `dns.adguard-dns.com` to block ad trackers across apps.
* **Debloated Packages (Disabled for user 0, never uninstalled)**:
  - `com.facebook.katana` (Facebook Watch)
  - `com.vs.phone.remote.search.assistants` (Search assistants)
  - `com.vs.phoneremote.google` (Phone Remote Google)
  - `com.vstv.tv.assistant` (VsTv Assistant)
  - `com.vstv.tvwizard` (First-time setup wizard)
  - `com.android.bips` (Built-in printer discovery service)
  - `com.android.providers.contacts` (Unused contacts database)
  - `com.android.providers.blockednumber` (Blocked number database)
  - `com.vstv.Taurus.launcher` (Replaced by the Apple TV launcher)

---

## 2. How to Re-enable Any App

To re-enable any disabled package at any time over ADB:
```powershell
$env:TV_HOST = "10.41.160.89"
.\tools\venv\Scripts\python.exe tools\tv.py "pm enable --user 0 <package-name>"
```
For example, to re-enable Facebook Watch:
```powershell
.\tools\venv\Scripts\python.exe tools\tv.py "pm enable --user 0 com.facebook.katana"
```

---

## 3. How to Change Dock Apps, Theme, or Wallpaper

### Changing Themes
You can change themes or wallpapers using the built-in theme script:
```powershell
$env:TV_HOST = "10.41.160.89"

# Apply any included theme:
.\tools\theme.ps1 themes\ambient-glass
.\tools\theme.ps1 themes\minimal
.\tools\theme.ps1 themes\aurora

# Or switch back to the custom Apple TV glass theme:
.\tools\theme.ps1 work\apple-tv-theme
```

### Changing Wallpapers
Replace `work\apple-tv-theme\wallpaper.jpg` with any 1920x1080 or 1280x720 JPG image, then run:
```powershell
.\tools\theme.ps1 work\apple-tv-theme
```

### Changing Dock Apps or Order
Edit `work\apple-tv-theme\config.json` and change the `"dock_apps"` array to your preferred packages and order, then run:
```powershell
.\tools\theme.ps1 work\apple-tv-theme
```

---

## 4. Full Restore to Factory Stock Setup

To completely restore the stock launcher, re-enable all original packages, and revert DNS:
```powershell
$env:TV_HOST = "10.41.160.89"
.\backup\sanyo-hi352l\restore-sanyo.ps1
```

Or manually:
```powershell
$py = ".\tools\venv\Scripts\python.exe"
$env:TV_HOST = "10.41.160.89"

# Re-enable stock launcher and set as default Home
& $py tools\tv.py "pm enable --user 0 com.vstv.Taurus.launcher"
& $py tools\tv.py "cmd package set-home-activity --user 0 com.vstv.Taurus.launcher/.activity.MainActivity"

# Re-enable all debloated packages
& $py tools\tv.py "pm enable --user 0 com.facebook.katana"
& $py tools\tv.py "pm enable --user 0 com.vs.phone.remote.search.assistants"
& $py tools\tv.py "pm enable --user 0 com.vs.phoneremote.google"
& $py tools\tv.py "pm enable --user 0 com.vstv.tv.assistant"
& $py tools\tv.py "pm enable --user 0 com.vstv.tvwizard"
& $py tools\tv.py "pm enable --user 0 com.android.bips"
& $py tools\tv.py "pm enable --user 0 com.android.providers.contacts"
& $py tools\tv.py "pm enable --user 0 com.android.providers.blockednumber"

# Revert Private DNS
& $py tools\tv.py "settings put global private_dns_mode opportunistic"
& $py tools\tv.py "settings delete global private_dns_specifier"
```

---

## 5. Security & Closing ADB

Since this TV does not enforce `ro.adb.secure` (port 5555 accepts network connections without an on-screen prompt):
1. On your TV, navigate to **Settings → Developer options**.
2. Turn **OFF** **USB debugging** and **Network/ADB debugging** (or Wireless debugging).
3. Reboot your TV.
4. Verify port 5555 is closed by running:
   ```powershell
   .\tools\venv\Scripts\python.exe tools\adb-closed.py 10.41.160.89
   ```

