<div align="center">
  <a href="https://www.suntekai.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SUNTEK-Official/.github/main/profile/assets/logo-dark.png">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/SUNTEK-Official/.github/main/profile/assets/logo-light.png">
      <img alt="SUNTEK Technology Co., Ltd." src="https://raw.githubusercontent.com/SUNTEK-Official/.github/main/profile/assets/logo-light.png" height="44">
    </picture>
  </a>

  <h1>SUNTEK MDM Cloud &mdash; Customer Documentation</h1>

  <p>
    <strong>Enterprise Android Fleet Operations, Software Distribution, Geofencing &amp; Compliance</strong> &middot; <em>Enjoy Smarter Service</em><br>
    Official Customer Edition User Manual and operational guides for <strong>SUNTEK MDM Cloud</strong> by <strong>SUNTEK Technology Co., Ltd.</strong>
  </p>

  <p>
    <a href="./LICENSE"><img src="https://img.shields.io/badge/License-Apache--2.0-172A88?style=for-the-badge" alt="License"></a>
    <a href="https://github.com/SUNTEK-Official/suntek-mdm-docs/releases/tag/v4.3.0"><img src="https://img.shields.io/badge/Manual-v4.3-2563EB?style=for-the-badge" alt="Manual Version"></a>
    <img src="https://img.shields.io/badge/OS-Android%2014--16%20GMS%20EDLA%20%26%20AOSP-0F766E?style=for-the-badge" alt="Supported OS">
    <img src="https://img.shields.io/badge/Console-5%20Languages-F39800?style=for-the-badge" alt="Console Languages">
    <a href="https://www.suntekai.com"><img src="https://img.shields.io/badge/Website-suntekai.com-18339F?style=for-the-badge" alt="Website"></a>
  </p>

  <img src="./assets/console-fleet-dashboard.png" alt="SUNTEK MDM Cloud Fleet Overview Dashboard" width="100%">
</div>

---

## Why SUNTEK MDM Cloud

**SUNTEK MDM Cloud** unifies zero-touch onboarding, instant remote control, staged OTA delivery, anti-theft geofencing, and GDPR-aligned governance for distributed commercial Android terminals from a modern web console.

| Engineering Pillar | What It Delivers for Fleet Operations |
| :--- | :--- |
| **Dual-Mode OS Governance** | Manage the full **SUNTEK Android 14–16** commercial terminal portfolio—unifying **GMS EDLA** (Android Enterprise Device Owner) terminals alongside **AOSP (System-Signed)** units inside a single device hierarchy and console. |
| **Verified Closed-Loop Execution** | The platform **never fabricates success**. Commands and software rollouts transition strictly through `Queued -> Dispatched -> Acknowledged -> Finished` with per-SN execution receipts and error codes. |
| **Deployment Flexibility** | Adopt turnkey **multi-tenant Cloud SaaS** with strict organization isolation, or deploy in an **enterprise private environment** (VPC or on-premises intranet) for regulated workloads. |

```mermaid
flowchart LR
    Admin["Customer Web Console"] -->|"1. Queued"| Broker["MQTT & API Dispatch"]
    Broker -->|"2. Dispatched"| Terminal["SUNTEK Android Terminal (GMS DO / AOSP)"]
    Terminal -->|"3. Acknowledged"| Action["Policy, OTA, Kiosk, or Diagnostics"]
    Action -->|"4. Finished (Verified Receipt)"| Admin
```

> [!NOTE]
> Commercial server and device-agent source code for **SUNTEK MDM Cloud** are proprietary enterprise software of **SUNTEK Technology Co., Ltd.** This public repository hosts the official **Customer Edition User Manual (v4.3)**, capability matrices, and enrollment/compliance guides.

---

## Modern Web Console Experience

Built for daily store operations and distributed IT teams, the web management portal minimizes operator friction while safeguarding high-impact fleet actions:

- **Four-Domain Grouped Sidebar & Live Alert Badges:** Organizes workflows across **Overview & Devices**, **Operations & Delivery**, **Security & Compliance**, and **Customers & System**, with real-time red and amber badges surfacing geofence breaches, Lost Mode locks, pipeline stages awaiting approval, pending dual-approval diagnostics, and overdue privacy SLAs.
- **Global Command Palette (`Cmd+K` / `Ctrl+K`):** Instantly search terminals by SN or IMEI (with recent-device history), jump to any permitted workspace, launch quick actions, or switch theme and language from the keyboard.
- **Five-Language International UI & Personal Timezones:** Switch seamlessly between **English**, **Simplified Chinese**, **Spanish**, **Portuguese**, and **French**, with **Light / Dark / System** themes, personal **IANA timezone** rendering, and configurable date formats.
- **Background Jobs & Unsaved-Changes Guard:** Track long-running **Blueprint** convergence runs and **Audit Logs** ZIP exports from the top-bar job popover, while dirty-form confirmation prompts prevent accidental loss of unsaved policy edits.

---

## Core Platform Capabilities

### 1. Fleet Visibility, Provenance & Zero-Touch Provisioning

- **Executive Fleet Overview:** Real-time online availability, Device Owner (`% DO`) coverage, 7-day command SLA sparklines, 24-hour hardware telemetry (`Battery & temp`, `CPU & RAM`, `Signal`), and clickable **P0 / P1 risk indicators** (**Lost mode**, **Geofence breaches**, **Hardware mismatch**, **Critical battery <15%**, **Missing identifiers**) linked directly to the **Triage Workbench**.
- **Master Device Ledger & Provenance:** Multi-token SN/IMEI/MAC/ICCID paste search, 7 smart-view tabs, transactional CSV **Bulk import** (up to 5,000 rows with client + server dry-run precheck), and factory-vs-reported hardware ID tamper checks.
- **Zero-Touch GMS Provisioning:** Generate **OOBE QR codes**, **Signed MQTT config QR / `.mdmcfg`**, and **NTAG216 NFC NDEF** bump payloads (with an 840-byte counter) for factory-reset Android 14–16 GMS EDLA terminals, plus **Offline ADB fallback** instructions for bench use.

<p align="center">
  <img src="./assets/console-device-cockpit.png" alt="Device Details Cockpit showing live telemetry curves and Security Compliance scorecard" width="96%">
</p>

### 2. Instant Remote Control & Storefront Kiosk Lockdown

- **20 Immediate Control Commands:** Dispatch across **Lifecycle** (Reboot, Shut down, Lock screen, dual-confirmed Factory wipe), **Kiosk** (Kiosk mode with custom 4–12 digit exit PIN, Default launcher, Auto start), **Apps** (Uninstall, Enable, Disable, App managed config JSON), **System** (Send message, Set timezone, Set language, Wi-Fi configuration with 25-second connectivity verification and auto-rollback, NTP server, Network time sync), and **Security & logs** (Lost mode, POS hardening & FRP, Capture logs).
- **7-Tab Batch Configuration:** Apply persistent policies across up to 500 online devices per batch—covering **Kiosk Mode**, **App Allowlist & Blocklist**, **Display & System Bars** (including **Auto Power** schedules and **Launcher Hide**), **POS Hardening & FRP** (screen capture, USB MTP/PTP, physical media mount, ADB, Android 16+ Thread network, unknown sources local install with timed auto re-lock `30 min` / `2 h` / `24 h` / `Permanent`, custom or cleared policy block support notice, client `v6.2.0+` version gating, and Google FRP binding), **App Managed Config**, **Lost Mode**, and **Log Capture**.

### 3. Safe OTA Delivery, Blueprints & Staged Rollout Pipelines

- **Integrity-Verified Resource Library:** Host **Firmware** (`.zip` up to 4 GB), **App** (`.apk` / `.xapk` up to 100 MB), and **Wallpaper** assets with **MD5 / SHA-256** verification (`Hash verified` gate) and active-reference deletion protection.
- **Release Tasks with Maintenance Windows:** Run preflight target validation and let devices pre-download payloads immediately while deferring installation until off-peak hours (with overnight windows, AC power checks, and minimum battery thresholds).
- **Declarative Blueprints:** Define desired group baselines, run **Drift scans** (`Actual` vs. `Desired` field diffs), preview **Converge plans**, and apply remediation deliberately.
- **Staged Rollout Pipelines:** Roll out upgrades safely in **Canary -> Pilot -> Batch** waves with health gates (**Min success rate** / **Max failure rate**), **automatic circuit breakers** (`Auto-pause on breach`), settle windows, and optional **manual stage approvals**.

<p align="center">
  <img src="./assets/console-rollout-pipeline.png" alt="Rollout Pipeline workbench drawer showing stage stepper and gate evaluation" width="96%">
</p>

### 4. Privacy-First Geofencing & Anti-Theft

- **Strict Opt-In Governance:** Geofence policies are disabled by default, breadcrumb history is off by default (capped at 90 days server-side), and automatic factory wipe on geofence breach is strictly prohibited.
- **Three-Tier Positioning & Anti-Drift Anchors:** Combines **GNSS GPS** (circle & polygon fences), **Wi-Fi BSSID auto-anchor** (prevents false indoor drift alerts by binding approved store router MACs), and **IP / GeoIP fallback** for fixed kiosks.
- **Automated Escalation & Lost Mode:** Supports `L0`–`L3` breach actions including fullscreen **Lost Mode** lockdown with custom recovery messages and contact details, plus a **Rule simulator** for dry-run coordinate/BSSID/IP testing.

<p align="center">
  <img src="./assets/console-geofencing-map.png" alt="Geofence and Anti-Theft map overview with legend filters and breach alerts" width="96%">
</p>

### 5. Remote Diagnostics Without Site Visits

- **On-Demand Troubleshooting:** Capture **Logcat / System logs / Bug reports** (previewing the first 256 KB directly in the **Log inspector** drawer) and remote **JPG / PNG screenshots** without dispatching store technicians.
- **Two-Person Shell Ceremony:** High-risk allowlisted read-only **Shell** diagnostics (AOSP System-Signed) require **dual approval**—requesters cannot self-approve, ensuring a second authorized administrator reviews the command payload before dispatch.

### 6. Multi-Tenant Isolation, RBAC/MFA & GDPR Compliance

- **Granular RBAC & Step-Up Security:** Built-in **Customer Admin**, **Device Operator**, and **Viewer** presets with per-permission overrides, **TOTP MFA** enforcement, per-device **MQTT credential rotation / 24h recovery windows**, and three-scope session revocation (`Sign out`, `Sign out all other sessions`, `Sign out all devices`).
- **Full Audit Logs & GDPR Workflows:** Search across **31 object categories** with whole-result KPIs, pivot filters (`Actor`, `IP`, `Request ID`), and async ZIP exports; track **72-hour data breach incidents** and **30-day Data Subject Access Requests (DSARs)** with 12-category data inventory and retention cleanup controls.

---

## Supported Hardware Ecosystem

**SUNTEK MDM Cloud** supports the **entire SUNTEK Android 14–16 commercial terminal portfolio**—unifying **GMS EDLA (Android Enterprise Device Owner)** and **AOSP (System-Signed)** deployments inside a single fleet console.

| Product Line | Form Factor & Typical Scenarios | Supported OS & Client Modes |
| :--- | :--- | :--- |
| **Mobile & Handheld POS** | Smart handheld POS & field-service terminals (with GNSS GPS & Wi-Fi) | **Android 14–16** &middot; GMS EDLA (Device Owner) / AOSP (System-Signed) |
| **Desktop & Countertop POS** | Smart desktop checkout, dual-screen counter POS & commercial tablets | **Android 14–16** &middot; GMS EDLA (Device Owner) / AOSP (System-Signed) |
| **Self-Service Kiosks** | Countertop & floor-standing self-service ordering and checkout kiosks | **Android 14–16** &middot; GMS EDLA (Device Owner) / AOSP (System-Signed) |
| **Biometric, Access & Attendance** | Facial recognition, access control & enterprise attendance terminals | **Android 14–16** &middot; AOSP (System-Signed) |
| **Specialized Commercial & Edge Devices** | **KDS** (Kitchen Display Systems), **AI Box**, **Ticket Validators** & custom OEM Android terminals | **Android 14–16** &middot; Capability-Driven Device Profiles |

> [!TIP]
> **One Console for Mixed Fleets:** Deployments combining Android 14, 15, and 16 terminals across GMS EDLA and AOSP architectures can be managed together by store or region. The console automatically adapts available commands and policies (such as OOBE QR/NFC provisioning, Lost Mode, and POS hardening & FRP) to each terminal's verified capability profile.

---

## Documentation Library & Downloads

| Resource | Format | Audience | Link |
| :--- | :---: | :--- | :--- |
| **SUNTEK MDM Cloud User Manual (Customer Edition v4.3)** | PDF (65 pages) | Customer Admins, Device Operators & Viewers | [`pdf/SUNTEK-MDM-Cloud-Customer-User-Manual-EN.pdf`](./pdf/SUNTEK-MDM-Cloud-Customer-User-Manual-EN.pdf) &middot; [GitHub Release v4.3.0](https://github.com/SUNTEK-Official/suntek-mdm-docs/releases/tag/v4.3.0) |
| **Platform Capabilities & 20-Command Matrix** | Markdown | Fleet Operations & IT Administrators | [`docs/platform-capabilities.md`](./docs/platform-capabilities.md) |
| **Device Enrollment, RBAC & Compliance Guide** | Markdown | Field Engineers & Security Admins | [`docs/enrollment-and-security.md`](./docs/enrollment-and-security.md) |
| **Release History** | Markdown | All Users | [`CHANGELOG.md`](./CHANGELOG.md) |

Verify the PDF checksum after downloading from GitHub Releases:

```bash
shasum -a 256 -c SHA256SUMS.txt
```

<details>
<summary><b>Customer Edition User Manual v4.3 — Full Table of Contents (6 Parts, 18 Chapters, 3 Appendices)</b></summary>

1. **Part 1: Getting Started**
   - Chapter 1: Platform Overview, Console Layout & Core Concepts
   - Chapter 2: Account Roles & Access Matrix
   - Chapter 3: Signing In, MFA & Session Security
   - Chapter 4: Quick Task Navigation Guide
2. **Part 2: Fleet Monitoring & Operations**
   - Chapter 5: Dashboard &mdash; Fleet Overview
   - Chapter 6: Device Management
   - Chapter 7: GMS Device Provisioning
   - Chapter 8: Device Tasks & Execute Command
3. **Part 3: Software Distribution & Automation**
   - Chapter 9: Resource Files
   - Chapter 10: Release Tasks
   - Chapter 11: Blueprints
   - Chapter 12: Rollout Pipelines
4. **Part 4: Diagnostics & Anti-Theft Geofencing**
   - Chapter 13: Diagnostics
   - Chapter 14: Multi-Terminal Geofencing & Anti-Theft
5. **Part 5: Organization Accounts, Audit & Privacy**
   - Chapter 15: Users & Roles and Read-Only Organization Views
   - Chapter 16: Audit Logs
   - Chapter 17: Privacy Compliance
   - Chapter 18: Personal Settings
6. **Part 6: Reference Appendices**
   - Appendix A: Complete Device Command Matrix
   - Appendix B: Status & Error Code Glossary
   - Appendix C: Self-Service Troubleshooting & Pre-Operation Checklist

</details>

---

## Support

- **Enterprise Fleet & Onboarding Support**: [support@suntekai.com](mailto:support@suntekai.com)
- **Security & Privacy Inquiries**: [support@suntekai.com](mailto:support@suntekai.com)
- **Official Website**: [https://www.suntekai.com](https://www.suntekai.com)

> When contacting technical support, please include: (1) exact timestamp and timezone, (2) **Task ID** / **Session ID** / **Device SN**, (3) the error banner or error code, and (4) the corresponding **Request ID** from **Audit Logs**.

---

<div align="center">
  <img src="https://raw.githubusercontent.com/SUNTEK-Official/.github/main/profile/assets/banner-about-factory.webp" alt="SUNTEK Smart Manufacturing Facility" width="100%">
  <br><br>
  <strong>SUNTEK Technology Co., Ltd.</strong> &mdash; <em>Smart Commercial Terminal Hardware Manufacturer Since 2010</em><br>
  <sub>80+ Export Countries &middot; 5,000,000+ Terminals Shipped &middot; ISO 9001 / ISO 27001 / CE / RoHS</sub>
</div>
