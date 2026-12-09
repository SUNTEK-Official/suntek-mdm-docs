# SUNTEK MDM Cloud — Device Enrollment, RBAC & Compliance Guide

This guide summarizes terminal enrollment workflows, customer account governance, and privacy controls from the **SUNTEK MDM Cloud User Manual (Customer Edition v4.3)**. Refer to [`SUNTEK-MDM-Cloud-Customer-User-Manual-EN.pdf`](../pdf/SUNTEK-MDM-Cloud-Customer-User-Manual-EN.pdf) for full UI walkthroughs.

---

## 1. Dual-Mode Device Enrollment

**SUNTEK MDM Cloud** manages the full **SUNTEK Android 14–16** commercial terminal portfolio—both **GMS EDLA** terminals (via Device Owner provisioning) and **AOSP (System-Signed)** terminals (labeled *Legacy system-signed (AOSP)* in the console)—within the same organization and device-group hierarchy.

### GMS Device Provisioning (Factory-Reset Android 14–16 EDLA)

Open **Devices -> More -> GMS provisioning** to generate Device Owner (DO) payloads bound to a **Target device group** and an **Active** official **DPC release**:

| Method | Recommended Scenario | Key Steps & Guardrails |
| :--- | :--- | :--- |
| **OOBE QR code** | **Standard production store rollouts** | Tap any empty space on the Android OOBE welcome screen **6 times** and scan the generated QR code. Use the card toggle for **Signed MQTT config QR** or download `.mdmcfg` for broker binding. Keep **Keep system apps enabled (recommended for EDLA)** turned **ON** to preserve OEM hardware services. |
| **NFC NDEF (NTAG216)** | High-speed factory bump provisioning | Provides **Post-Enrollment / Maintenance Config NFC Tag** (`NDEF MIME` JSON / `.mdmcfg`) and **Factory-Reset OOBE NFC Bump** (`.properties`). Monitor the **840-byte NTAG216 limit** counter and trim optional fields if exceeded. |
| **Offline ADB fallback** | **Offline factory / R&D bench only** | Install the APK, run `adb shell dpm set-device-owner ...`, and disable ADB (`adb shell settings put global adb_enabled 0`) before shipping. **Note:** ADB provisioning does not silently grant sensor permissions (`camera`, `microphone`, `location`); always use OOBE QR or NFC NDEF for production deployments. |

### Registering Hardware Ledger Records

- **Single Device (`Add device`):** Register the immutable **Device SN** (`1–128` alphanumeric characters), **Device type**, and **Device group**, plus optional factory hardware IDs (**IMEI 1/2**, **MEID**, **Wi-Fi / Bluetooth / Ethernet MAC**, **ICCID**) to enable automated tamper and mismatch alerts.
- **Bulk Import (`More -> Bulk import`):** Transactional 3-step CSV wizard (**Mode & file -> Pre-check -> Import result**) supporting up to **5,000 rows / 5 MB** in either **Factory hardware-ID enrichment** or **Standard create / update** mode, with client-side Luhn/MAC/format validation and a server dry-run preview before committing.

---

## 2. Account Roles, MFA & Session Security

Customer organizations operate with three permission-backed roles managed under **Users & Roles** (`Account Management`):

| Role | Scope & Visibility | Typical Responsibilities |
| :--- | :--- | :--- |
| **Customer Admin** | Full access across own organization (15 menu items, including read-only **Customers** and **System** reference views) | Manages devices, groups, provisioning, tasks, resources, releases, blueprints, pipelines, diagnostics (including dual approval), geofencing, Lost Mode, Operator/Viewer subaccounts, audit exports, and privacy workflows. |
| **Device Operator** | Operational access across own organization (12 menu items; per-permission grants apply) | Handles daily fleet monitoring, device tasks, resource registration, releases, blueprints, pipelines, diagnostic creation, and geofence operations. |
| **Viewer** | Read-only visibility across authorized operational and compliance modules (12 menu items) | Audits fleet health, task/release execution, geofence status, audit logs, and privacy records without write or dispatch permissions. |

### Authentication & Credential Controls

- **TOTP Multi-Factor Authentication (MFA):** Supported via Google Authenticator, Microsoft Authenticator, or Authy under **Personal Settings -> Security & Sessions**. Customer Admins can perform step-up-verified **Reset MFA** and **Reset password** actions for subaccounts (one-time temporary passwords are shown only once; self-reset in **Users & Roles** is blocked).
- **Three Sign-Out Scopes:** Sign out current browser session only, **Sign out all other sessions**, or **Sign out (all devices)** to revoke every active session immediately.
- **Per-Device MQTT Credential Governance:** In **Device details -> Cockpit & diagnostics**, authorized admins can **Rotate Online** (`Per-Device Secret` mode), open a **24h Recovery Window** (Target-SN recovery token, QR, `.mdmcfg`, NFC NDEF), **Kick Old Session**, or **Cancel Pending Secret**.

---

## 3. Audit Logs & GDPR Privacy Compliance

- **Audit Logs:** Records all account, device, command, resource, release, blueprint, pipeline, diagnostic, geofence, and privacy operations across **31 object categories**, with whole-result KPIs, quick pivot chips (`Actor`, `IP`, `Request ID`), **Include access logs** toggle, and asynchronous `audit_logs_YYYY-MM-DD.zip` exports.
- **Personal Data Breach Incidents (72-Hour SLA):** Tracks discovery timestamps, automatic 72-hour notification deadlines, containment status (`Assessing -> Contained -> Notified / Resolved`), and authority/subject notification records (external notices are sent outside the console).
- **Data Subject Requests (DSAR — 30-Day Fulfillment):** Tracks `Access`, `Rectification`, `Erasure`, `Restriction`, `Portability`, and `Objection` requests with identity-verification gates, JSON data export, confirmed erasure, legal extension logging, and a **Data inventory** across **12 processed data categories** with configurable retention cleanup.

---

## 4. Pre-Operation Safety Checklist

1. Verify target **Device group** boundaries before dispatching bulk commands, batch configs, releases, blueprints, or pipelines.
2. Confirm target **Device type** and **Client mode** (`GMS DPC (DO)` vs. `AOSP (System-Signed)`) compatibility across your Android 14–16 fleet.
3. Pilot high-risk actions (**Kiosk mode**, **Default launcher**, **App allowlist**, **POS hardening & FRP**, **Factory wipe**, and **Firmware** updates) on 1–2 test devices first, and confirm target terminals run client `v6.2.0+` when using unknown-sources local install, timed auto re-lock, or custom policy block notices.
4. Use **Rollout Pipelines** with **Maintenance windows** and automatic circuit breakers for major store-wide upgrades.
5. Verify **Hash verified** status and HTTPS reachability in **Resource Files** before releasing packages.
6. Use **OOBE QR code** or **NFC NDEF** (and disable ADB) for all production store deployments.

---

## Support

- Enterprise Fleet & Security Support: [support@suntekai.com](mailto:support@suntekai.com)
- Official Website: [https://www.suntekai.com](https://www.suntekai.com)
