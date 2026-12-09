# SUNTEK MDM Cloud — Platform Capabilities & Command Matrix

This guide summarizes the operational modules and remote command compatibility documented in the **SUNTEK MDM Cloud User Manual (Customer Edition v4.3)**. For step-by-step screenshots, error glossaries, and troubleshooting procedures, see [`SUNTEK-MDM-Cloud-Customer-User-Manual-EN.pdf`](../pdf/SUNTEK-MDM-Cloud-Customer-User-Manual-EN.pdf).

---

## 1. Command & Policy Entry Points

| Use Case | Console Entry Path | Operational Notes |
| :--- | :--- | :--- |
| **Immediate single or multi-device command** | **Device Tasks -> Create task**, **Devices** (select rows) **-> Execute command**, or **Device details -> Quick command** | Opens the **Execute command** drawer (20 command tiles). Multi-group selections automatically split into one task per device group. |
| **Fleet-wide persistent policy batch** | **Devices -> More / Bulk dock -> Batch Configuration** | Seven policy tabs across up to 500 online devices per batch: Kiosk, App Allowlist & Blocklist, Display & System Bars (Auto Power / Display / Launcher Hide), POS hardening & FRP, App managed config, Lost mode, and Capture new logs. |
| **Single-unit display, Lost Mode, or logs** | **Device details -> Apps & Kiosk / Location & geofence / Commands & remote ops** | Opens **Configure display**, **Lost Mode controls**, or **New capture** with live 256 KB log inspection. |
| **Desired-state convergence / Wallpapers / Fences** | **Blueprints** / **Release Tasks** / **Geofencing** | Manage declarative baselines, wallpaper delivery, and geofence bindings. |

---

## 2. Remote Command Compatibility Matrix

**SUNTEK MDM Cloud** automatically enables or disables command tiles across **SUNTEK Android 14–16** terminals based on each target device's **Client mode** (**Standalone GMS DPC (EDLA)** vs. **AOSP (System-Signed)**, labeled *Legacy system-signed (AOSP)* in the console) and global **Device type** capability profile:

| Command | Category | Client Support | Key Parameters & Operational Guardrails |
| :--- | :--- | :---: | :--- |
| **Reboot device** | Lifecycle | GMS + AOSP | Delay `0–120` min; interrupts active POS or kiosk sessions immediately on execution. |
| **Shut down device** | Lifecycle | AOSP (disabled on GMS DO by default) | Delay `0–120` min; remote power-on requires hardware RTC **Auto power** or physical power button. |
| **Lock screen** | Lifecycle | GMS + AOSP | Immediate temporary lock screen (local unlock methods remain if configured). |
| **Factory wipe device** | Lifecycle | **GMS DPC (DO) only** | Irreversible; optional external storage wipe (default ON) and FRP clear (default OFF). Requires typing SN or `WIPE` to confirm. |
| **Kiosk mode** | Kiosk | GMS + AOSP | Single foreground package + optional 4–12 digit exit PIN (default `123456`). |
| **Default launcher** | Kiosk | GMS + AOSP | Target Android launcher package name. |
| **Auto start** | Kiosk | GMS + AOSP | Boot-application Android package name. |
| **Uninstall / Enable / Disable apps** | Apps | GMS + AOSP | Protected MDM client packages cannot be uninstalled or disabled. Use **Release Tasks** to install new APKs. |
| **App allowlist & blocklist** | Apps | GMS + AOSP | Configured in **Batch Configuration** / **Blueprints**; allowlist suspends unlisted third-party apps and requires explicit confirmation. |
| **Launcher hide** | Kiosk | GMS + AOSP | Configured in **Batch Configuration** / **Blueprints**; hides icons while keeping packages installed for system services. |
| **Display & System Bars** | System | GMS (subset) / AOSP (full) | GMS supports full screen, status bar hide, brightness, and screen-off timeout (`15s–24h`); AOSP adds navigation bar, rotation, and launcher layout. |
| **Auto power** | System | Hardware RTC dependent | Schedule power-on (`08:00`), power-off (`22:00`), and repeat days in **Batch Configuration**. |
| **Send message** | System | GMS + AOSP | Displays up to 500 characters on the terminal screen. |
| **Set timezone** | System | GMS + AOSP | Valid IANA timezone (e.g., `America/New_York`, `UTC`). |
| **Set language / NTP server** | System | AOSP (disabled on GMS by default) | Language (`en-US` / `zh-CN`); reachable NTP hostname or IP. |
| **Network time sync** | System | GMS + AOSP | Enable or disable network clock synchronization. |
| **Wi-Fi configuration** | System | **GMS DPC (DO) only** | SSID (`<=64` chars), Security (`WPA2-PSK (AES)` / `WPA-PSK` / `OPEN`), optional **Connect immediately** (verifies connectivity within 25s and rolls back automatically on failure). |
| **App managed config** | Apps | **GMS DPC (DO) only** | Package name + JSON object (`<=64` keys, `<=16 KiB`, depth `<=3`); secret-like keys are masked in audit logs. |
| **POS hardening & FRP** | Security | **GMS DPC (DO) only** | Tri-state restrictions (Screen capture, USB file transfer, USB mount, ADB debugging, Thread network, Unknown sources local install), timed auto re-lock (`30m` / `2h` / `24h` / `Permanent` when allowing ADB or unknown sources), policy block support notice (`<=200` single-line chars or clear to system default; unknown sources, timed auto re-lock, and support notice options require client `v6.2.0+`), and Google FRP bind (`<=10` IDs) or clear. |
| **Lost mode** | Security | **GMS DPC (DO) only** | Fullscreen lock hiding status bar and blocking local Kiosk PIN exit until unlocked remotely; requires typing SN or `LOST` to enable. |
| **Capture logs** | Diagnostics | GMS + AOSP | Log level, categories, local retention (`10–50 MB` / `1–5` files), and auto-upload switch. |

---

## 3. Software Distribution, Automation & Diagnostics

- **Resource Files:** Supports **Firmware** (`.zip` up to 4 GB), **App** (`.apk` / `.xapk` up to 100 MB), and **Wallpaper** images (`.jpg` / `.jpeg` / `.png` / `.webp` up to 10 MB) via direct upload or external `http://` / `https://` URLs with **MD5 / SHA-256** verification (`Hash verified` state required before rollout).
- **Release Tasks:** Preflight validation filters out offline, `Pending`/`Disabled`, client-mode-incompatible, or base-version-mismatched targets; supports **Maintenance windows** (background pre-download with off-peak install), **Retry** (up to 3 per device), **Redeliver** (on `TASK_TIMEOUT`), and audited **Manual verify (Reconcile)**.
- **Blueprints:** Long-lived desired configuration state per **Device group** with **Drift scan** (`Actual` vs. `Desired` field diffing), **Converge plan** preview, and explicit **Apply plan** execution.
- **Rollout Pipelines:** Multi-stage upgrades (such as **Canary 10% -> Stage 2 100%**) with **Min success rate** (default `95%`), **Max failure rate** (default `5%`), settle windows, **Auto-pause on breach** circuit breakers, and optional **Manual stage approval**.
- **Diagnostics:** On-demand **Log capture** (Logcat, System logs, Bug report) and **Screenshot** (`JPG`/`PNG`), plus dual-approved allowlisted read-only **Shell** sessions for AOSP (System-Signed) devices (requesters cannot approve their own session).
- **Geofencing & Anti-Theft:** Opt-in **GPS/GMS circle**, **GPS/GMS polygon**, and **IP / GeoIP fallback** policies with **Wi-Fi BSSID auto-anchor** (anti-drift for indoor stores), a **Rule simulator**, and `L0`–`L3` breach actions.

---

## Support

- Enterprise Fleet Support: [support@suntekai.com](mailto:support@suntekai.com)
- Official Website: [https://www.suntekai.com](https://www.suntekai.com)
