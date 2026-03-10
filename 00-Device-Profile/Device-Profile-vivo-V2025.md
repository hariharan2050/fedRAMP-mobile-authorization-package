# DEVICE PROFILE — EXTRACTED VIA ADB ON 2026-03-10

## Extracted from: vivo V2025 (USB Serial: fc2014f4)

---

## DEVICE IDENTITY

| Attribute | Value |
|-----------|-------|
| Manufacturer | vivo |
| Brand | vivo |
| Model | V2025 |
| Product Name | 2025T |
| Funtouch Model ID | PD2039F_EX |
| Device Codename | 2025 |
| Board | atoll |
| USB Vendor ID | 0x2d95 |
| USB Product ID | 0x6002 |
| Serial Number | fc2014f4 |
| Android ID | 48b931864fa09f79 |

## OPERATING SYSTEM

| Attribute | Value |
|-----------|-------|
| OS | Android 13 (API Level 33) |
| Custom OS | Funtouch OS 13 Global (vOS 4.0) |
| Build ID | TP1A.220624.014 |
| Build Fingerprint | vivo/2025T/2025:13/TP1A.220624.014/compiler09111518:user/release-keys |
| Build Type | user (production) |
| Build Date | Thu Sep 11 15:18:11 CST 2025 |
| Security Patch Level | **2023-10-01** (**29 months behind — CRITICAL FINDING**) |
| Vendor Security Patch | 2023-10-01 |
| Kernel | Linux 4.14.190-perf+ #1 SMP PREEMPT Thu Sep 11 15:42:34 CST 2025 |
| Kernel Compiler | clang 10.0.7 for Android NDK |

## CHIPSET / HARDWARE

| Attribute | Value |
|-----------|-------|
| SoC | Qualcomm SM7125 (Snapdragon 720G) |
| Platform | atoll |
| CPU | AArch64 (Kryo 465), 8 cores |
| CPU ABI | arm64-v8a, armeabi-v7a, armeabi |
| CPU Implementer | 0x51 (Qualcomm) |
| CPU Part | 0x805 |
| Baseband Modem | SS.AT.4.4.c5-00072-RENNELL_GEN_PACK-1.4768.34 |
| RIL | Qualcomm RIL 1.0 |
| Display | 1080 × 2400, 440 DPI, 61 Hz |
| HDR | HDR10, HDR10+, HLG |
| RAM | 7,729,960 KB (~8 GB) |
| Storage | 128 GB total (109 GB usable), 100 GB used, ~8.5 GB free (93% utilization) |

## SECURITY POSTURE

| Attribute | Value | FedRAMP Assessment |
|-----------|-------|--------------------|
| Encryption State | **Encrypted** (File-Based Encryption) | Partial — FBE present but not FIPS 140-3 validated |
| Encryption Algorithm | AES-256-CTS (filenames) | Algorithm acceptable; module not FIPS-validated |
| Verified Boot State | **green** (locked bootloader) | PASS — device has not been tampered with |
| SELinux | **Enforcing** | PASS — mandatory access control active |
| TEE | Qualcomm QSEE (TrustZone) — /dev/qseecom | Present but not FIPS 140-3 certified as standalone module |
| Hardware Keymaster | Version 1 (hardware-backed) | Present — keys stored in TEE |
| Hardware Gatekeeper | Running | Present — brute-force protection in hardware |
| StrongBox | **NOT AVAILABLE** | FAIL — no certified tamper-resistant hardware SE |
| Secure Element (SE) | OMAPI UICC (SIM-based only) | Limited — SIM SE only, no embedded SE |
| Secure Boot | ro.secure=1 | PASS |
| ADB Secure | 1 (but USB debugging currently ENABLED) | **WARNING**: USB debugging must be disabled |
| Performance Hardening | perf_harden=1 | PASS |
| Screen Lock | PIN + Password configured | Present (not PIV/CAC — FAIL for FedRAMP HIGH) |
| Biometrics - Fingerprint | **Yes** (android.hardware.fingerprint) | Present — but not FIPS-validated biometric |
| Biometrics - Face | **Yes** (android.hardware.biometrics.face, vendor.vivo) | Present — but not FIPS-validated biometric |

## CONNECTIVITY

| Interface | Status | Details | FedRAMP Assessment |
|-----------|--------|---------|-------------------|
| Wi-Fi | **Active** | 802.11ac (Wi-Fi 5), 5 GHz, 433 Mbps, SSID: "Airtel_hari_8080", WPA2-PSK | WARNING: WPA2-PSK, not WPA3/Enterprise |
| Wi-Fi MAC | 96:9c:f1:92:c2:e8 | | |
| Wi-Fi IP | 192.168.1.2 | Local network | |
| Wi-Fi Direct | Supported | | |
| Wi-Fi Passpoint | Supported | | |
| Bluetooth | **Available** | Classic + BLE | Present |
| BT MAC | 30:AF:CE:D4:FC:D6 | | |
| NFC | **NOT PRESENT** | No NFC hardware | N/A — removes NFC attack surface |
| Cellular | **Active** | Dual SIM DSDS, LTE | |
| SIM 1 | Airtel | LTE | Personal carrier — not Federal |
| SIM 2 | BSNL Mobile | Unknown | Personal carrier — not Federal |
| IPsec Tunnels | Supported | android.software.ipsec_tunnels | Capability present |
| USB | USB 2.0 (480 Mbps) | MTP mode; USB debugging enabled | |

## DEVICE MANAGEMENT

| Attribute | Value | FedRAMP Assessment |
|-----------|-------|--------------------|
| Device Admin Feature | Supported | PASS — capability present |
| Managed Users (Work Profile) | Supported | PASS — capability present |
| MDM Enrolled | **NO** | **CRITICAL FAIL** — No MDM solution deployed |
| Active Device Admins | None (User 0) | No management |
| VPN Active | **NO** | **CRITICAL FAIL** — No Federal VPN tunnel |
| Work Profile | **NOT CONFIGURED** | **CRITICAL FAIL** — No work/personal separation |
| Users | User 0 (Owner), User 999 (DOUBLE_APP — vivo dual-app) | |

## INSTALLED APPLICATIONS (User-Installed — 68 packages)

### Messaging & Social
- com.whatsapp (WhatsApp)
- com.instagram.android (Instagram)
- org.telegram.messenger (Telegram)
- org.thoughtcrime.securesms (Signal)
- im.thebot.messenger

### AI & Productivity
- com.anthropic.claude (Claude)
- com.openai.chatgpt (ChatGPT)
- ai.x.grok (Grok)
- ai.perplexity.app.android (Perplexity)
- com.google.android.apps.bard (Gemini)

### Browsers
- com.brave.browser (Brave)
- org.torproject.torbrowser (**Tor Browser** — anonymization tool)

### Work / Enterprise
- com.zoho.people, com.zoho.sheet.android, com.zoho.zohooneuser, com.zoho.primeum.stable, com.zoho.entranz, com.zoho.meeting (Zoho Suite)
- com.google.android.apps.docs (Google Docs)
- com.google.android.apps.docs.editors.sheets (Google Sheets)
- us.zoom.videomeetings (Zoom)
- com.linkedin.android (LinkedIn)

### Education
- com.google.android.apps.classroom (Google Classroom)
- org.coursera.android, org.edx.mobile, com.udemy.android
- com.pocketprep.android.itcybersecurity (IT Cybersecurity Cert Prep)
- com.learnaws.app (AWS Learning)
- com.duolingo (Duolingo)

### VPN / Privacy
- com.fast.free.unblock.secure.vpn (**Free consumer VPN** — NOT Federal)
- org.torproject.torbrowser (**Tor Browser**)

### Utilities / Shopping / Other
- com.flipkart.android, in.amazon.mShop.android.shopping, com.myntra.android, com.olx.southasia
- com.phonepe.app (PhonePe payments)
- in.startv.hotstar (Disney+ Hotstar)
- com.defianttech.diskdigger (**DiskDigger** — data recovery tool)
- org.videolan.vlc (VLC)
- com.medium.reader, com.reddit.frontpage
- Various others

**Total packages (system + user): 365**

## CRITICAL FEDRAMP COMPLIANCE GAPS

| # | Gap | Severity | Control(s) Affected |
|---|-----|----------|-------------------|
| 1 | **Security patch 29 months behind** (2023-10-01 vs current 2026-03) | **CRITICAL** | SI-2, CM-3 |
| 2 | **No MDM solution enrolled** | **CRITICAL** | CM-2, CM-6, CM-7, AC-19 |
| 3 | **No Federal VPN active** | **CRITICAL** | SC-7, SC-8, SC-13 |
| 4 | **No work profile / container isolation** | **CRITICAL** | AC-4, SC-7, MP-2 |
| 5 | **No PIV/CAC authentication** | **CRITICAL** | IA-2, IA-2(1), IA-2(2), IA-2(12) |
| 6 | **USB debugging enabled** | **HIGH** | CM-7, AC-19 |
| 7 | **No FIPS 140-3 validated encryption** | **HIGH** | SC-13, SC-28 |
| 8 | **No StrongBox / certified SE** | **HIGH** | SC-12, SC-13 |
| 9 | **Personal apps with no separation** (WhatsApp, Instagram, etc.) | **HIGH** | AC-4, CM-7 |
| 10 | **Consumer free VPN installed** | **HIGH** | SC-7, CM-7 |
| 11 | **Tor Browser installed** | **MODERATE** | CM-7, AU-2 |
| 12 | **DiskDigger (data recovery tool) installed** | **MODERATE** | CM-7 |
| 13 | **WPA2-PSK Wi-Fi (not WPA3/Enterprise)** | **MODERATE** | AC-18 |
| 14 | **No NFC** | **INFO** | Removes NFC attack surface (positive) |
| 15 | **Storage 93% full** | **MODERATE** | CP-2, SI-4 |
| 16 | **Kernel 4.14.190 — end-of-upstream-support** | **HIGH** | SI-2, RA-5 |
| 17 | **Dual SIM personal carriers (Airtel/BSNL)** | **MODERATE** | AC-17, SC-7 |
| 18 | **GPS/Location providers disabled** | **INFO** | Positive for privacy; negative for geofencing |

---
*Extracted: 2026-03-10 via USB ADB from device serial fc2014f4*
