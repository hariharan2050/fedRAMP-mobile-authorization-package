# SSP ATTACHMENT: INTEGRATED INVENTORY WORKBOOK

## FedRAMP Authorization Package — Document 9 of 28

| Field | Value |
|-------|-------|
| **Document Title** | Integrated Inventory Workbook |
| **Information System Name** | Mobile Device Information System (MDIS) |
| **System Identifier** | MDIS-HIGH-2026-001 |
| **Date** | March 10, 2026 |
| **Version** | 1.0 |

---

## 1. PURPOSE

This workbook provides a comprehensive inventory of all hardware, software, and firmware components within the MDIS authorization boundary, as required by CM-8 (System Component Inventory) for FedRAMP HIGH.

---

## 2. HARDWARE INVENTORY

| Asset ID | Component | Manufacturer | Model | Serial # | Location | Owner | IP/MAC Address | Function | Criticality | Scan Target | Status |
|----------|-----------|-------------|-------|----------|----------|-------|---------------|----------|-------------|------------|--------|
| HW-001 | Mobile Phone (Primary IS) | vivo | V2025 (2025T / PD2039F_EX) | fc2014f4 | Mobile (user possession) | Hariharan | Wi-Fi MAC: 96:9c:f1:92:c2:e8 | Primary computing platform | Critical | Yes | Active |
| HW-002 | UICC Secure Element (SIM-based) | [SIM Vendor via Airtel/BSNL] | SE OMAPI UICC | Embedded in SIM | Internal to HW-001 SIM tray | Hariharan | N/A | SIM-based cryptographic operations | Critical | N/A (embedded) | Active |
| HW-003 | Trusted Execution Environment | Qualcomm (QSEE / ARM TrustZone) | SM7125 integrated TEE | Built-in | Internal to HW-001 SoC | Hariharan | N/A | Secure execution, keymaster, gatekeeper | Critical | N/A (embedded) | Active |
| HW-004 | Fingerprint Sensor | [Qualcomm/Goodix] | Integrated in HW-001 | Built-in | Internal to HW-001 | Hariharan | N/A | User authentication (biometric) | Critical | N/A (embedded) | Active |
| HW-005 | Face Recognition Camera (Front) | [vivo / Foxlink] | V2025 front camera module | Built-in | Internal to HW-001 | Hariharan | N/A | User authentication (face biometric) | Critical | N/A (embedded) | Active |
| HW-006 | Qualcomm Cellular Modem (LTE) | Qualcomm | SM7125 integrated (atoll) | Built-in | Internal to HW-001 | Hariharan | SIM 1: Airtel LTE, SIM 2: BSNL | Dual SIM DSDS cellular connectivity | High | N/A | Active |
| HW-007 | Wi-Fi Radio (802.11ac) | Qualcomm | SM7125 integrated Wi-Fi 5 | Built-in | Internal to HW-001 | Hariharan | MAC: 96:9c:f1:92:c2:e8 | Wi-Fi connectivity (5 GHz, 433 Mbps) | High | N/A | Active |
| HW-008 | Bluetooth Radio (Classic + BLE) | Qualcomm | SM7125 integrated BT | Built-in | Internal to HW-001 | Hariharan | BT MAC: 30:AF:CE:D4:FC:D6 | Peripheral connectivity (BT/BLE) | High | N/A | Active |
| HW-009 | ~~NFC Controller~~ | N/A | **NOT PRESENT** | N/A | N/A | N/A | N/A | **Device has no NFC hardware** | N/A | N/A | **N/A** |
| HW-010 | Internal Storage (UFS) | [Samsung/SK Hynix] | 128 GB UFS | Built-in | Internal to HW-001 | Hariharan | N/A | FBE-encrypted data storage (AES-256-CTS), 93% utilized | Critical | N/A | Active |
| HW-011 | Peripheral Device #1 | [Manufacturer] | [Model] | [Serial] | Mobile | Hariharan | BT MAC: [XX:XX:XX:XX:XX:XX] | Receive transferred data (BT) | High | Yes | Pending |
| HW-012 | Peripheral Device #2 | [Manufacturer] | [Model] | [Serial] | Mobile | Hariharan | USB ID: [VID:PID] | Receive transferred data (USB) | High | Yes | Pending |
| HW-013 | Peripheral Device #3 | [Manufacturer] | [Model] | [Serial] | Mobile | Hariharan | MAC: [XX:XX:XX:XX:XX:XX] | Receive transferred data (Wi-Fi Direct) | High | Yes | Pending |
| HW-014 | PIV/CAC Smart Card | [To be procured] | [Model] | [Serial] | User possession | Hariharan | N/A | External authenticator (REQUIRED for FedRAMP HIGH) | Critical | N/A | **NOT YET PROCURED** |

---

## 3. SOFTWARE INVENTORY

| Asset ID | Software | Publisher | Version | License | Install Date | Function | Category | Approved | FIPS Mode | Status |
|----------|----------|-----------|---------|---------|-------------|----------|----------|----------|-----------|--------|
| SW-001 | Android 13 (Funtouch OS 13 Global, vOS 4.0) | vivo / Google | 13 (API 33), Build TP1A.220624.014, Patch 2023-10-01 | OEM | 2025-09-11 | Operating System | OS | Yes | Partial (FBE not FIPS-validated) | Active — **PATCH CRITICALLY OUTDATED** |
| SW-002 | [MDM Agent — to be deployed] | [VMware/Microsoft/Ivanti] | [Version] | Enterprise | [Pending] | Device management | Security | Pending | N/A | **NOT INSTALLED** |
| SW-003 | [VPN Client — to be deployed] | [Cisco/Palo Alto/Zscaler] | [Version] | Enterprise | [Pending] | Encrypted network tunnel | Security | Pending | Pending | **NOT INSTALLED** |
| SW-004 | [MTD — to be deployed] | [Lookout/Zimperium/CrowdStrike] | [Version] | Enterprise | [Pending] | Mobile threat defense | Security | Pending | N/A | **NOT INSTALLED** |
| SW-005 | [DLP Agent — to be deployed] | [Vendor] | [Version] | Enterprise | [Pending] | Data loss prevention | Security | Pending | N/A | **NOT INSTALLED** |
| SW-006 | [PKI Middleware — to be deployed] | [DISA/Vendor] | [Version] | Government | [Pending] | Certificate management | Security | Pending | Pending | **NOT INSTALLED** |
| SW-007 | Signal (org.thoughtcrime.securesms) | Signal Foundation | [Current] | Open Source | Installed | End-to-end encrypted messaging | Communication | Pending review | Yes (Signal Protocol) | Active |
| SW-008 | Zoho Suite (People, Sheet, Meeting, etc.) | Zoho Corporation | [Current] | Enterprise/Free | Installed | Productivity / data processing | Productivity | Pending review | N/A | Active |
| SW-009 | Google Workspace (Docs, Sheets, Classroom) | Google LLC | [Current] | Free/Enterprise | Installed | Document processing | Productivity | Pending review | N/A | Active |
| SW-010 | Android Enterprise Work Profile | Google / vivo | Android 13 managed_users | OEM | Built-in | Work profile containerization | Security | Yes (capability) | N/A | **NOT CONFIGURED** |
| SW-011 | Audit Logging (Android system + to be enhanced) | Google | Android 13 | OEM | Built-in | Log collection and forwarding | Compliance | Partial | N/A | Active (basic) |
| SW-012 | Brave Browser | Brave Software | [Current] | Open Source | Installed | Web browsing with privacy features | Utility | Pending review | N/A | Active |
| SW-013 | **Tor Browser (FLAGGED)** | The Tor Project | [Current] | Open Source | Installed | Anonymous browsing — **REQUIRES REVIEW / REMOVAL** | **Unauthorized** | **NO** | N/A | **FLAGGED** |
| SW-014 | **Free VPN (FLAGGED)** (com.fast.free.unblock.secure.vpn) | Unknown | [Current] | Free | Installed | Consumer VPN — **NOT Federal-grade; REMOVE** | **Unauthorized** | **NO** | No | **FLAGGED** |
| SW-015 | **DiskDigger (FLAGGED)** | Defiant Technologies | [Current] | Free | Installed | Data recovery tool — **SECURITY RISK** | **Unauthorized** | **NO** | N/A | **FLAGGED** |

---

## 4. FIRMWARE INVENTORY

| Asset ID | Firmware | Manufacturer | Version | Component | Signed | Secure Boot | Last Update | Status |
|----------|----------|-------------|---------|-----------|--------|-------------|-------------|--------|
| FW-001 | Boot Loader (Verified Boot - green) | vivo / Qualcomm | Locked, verified boot state: green | HW-001 | Yes (OEM key) | Yes | 2025-09-11 | Active |
| FW-002 | Baseband Firmware | Qualcomm | SS.AT.4.4.c5-00072-RENNELL_GEN_PACK-1.4768.34 | HW-006 | Yes | Yes | 2025-09-11 | Active |
| FW-003 | UICC SE Firmware (SIM) | [SIM Card Vendor] | [Embedded in SIM] | HW-002 | Yes (vendor key) | N/A | [SIM issue date] | Active |
| FW-004 | QSEE TEE Firmware (TrustZone) | Qualcomm | SM7125 TEE, Keymaster v1 | HW-003 | Yes | Yes | 2025-09-11 | Active |
| FW-005 | Wi-Fi Firmware | Qualcomm | SM7125 integrated 802.11ac | HW-007 | Yes | N/A | 2025-09-11 | Active |
| FW-006 | Bluetooth Firmware | Qualcomm | SM7125 integrated BT Classic/BLE | HW-008 | Yes | N/A | 2025-09-11 | Active |
| FW-007 | ~~NFC Firmware~~ | N/A | **NFC NOT PRESENT on device** | N/A | N/A | N/A | N/A | **N/A** |

---

## 5. CRYPTOGRAPHIC MODULE INVENTORY

| Module ID | Module Name | Vendor | CMVP Cert # | FIPS 140 Level | Algorithm(s) | Used For | Status |
|-----------|------------|--------|-------------|----------------|-------------|----------|--------|
| CM-001 | Android FBE (File-Based Encryption) — AES-256-CTS | Google / vivo | **NOT FIPS 140-3 VALIDATED** (no CMVP cert for this build) | N/A — **GAP** | AES-256-CTS | Storage encryption (filenames), FBE | Active — **COMPLIANCE GAP** |
| CM-002 | UICC SE Crypto (SIM-based) | [SIM vendor] | [Pending verification] | Varies by SIM | AES-256, RSA | SIM-based operations | Active |
| CM-003 | VPN Crypto Module | [To be deployed] | [Pending] | [Pending] | AES-256-GCM, SHA-384, ECDHE | VPN tunnel encryption | **NOT INSTALLED** |
| CM-004 | Bluetooth Crypto | Qualcomm (SM7125 BT) | [Integrated] | **NOT separately FIPS-certified** | AES-CCM (BLE Secure Connections) | BLE encryption | Active — **NO FIPS CERT** |

---

## 6. INVENTORY MANAGEMENT

| Process | Frequency | Responsible Role | Tool |
|---------|-----------|-----------------|------|
| Hardware inventory review | Monthly | ISSO | MDM inventory report |
| Software inventory review | Weekly | ISSO | MDM app inventory |
| Firmware version check | Monthly | ISSO | MDM compliance check |
| Peripheral device inventory | Monthly | System Owner | Manual + MDM |
| Unauthorized software detection | Continuous | Automated | MDM + MTD |
| CMVP certificate validity check | Quarterly | ISSO | NIST CMVP database |

---

## 7. APPROVALS

| Role | Name | Signature | Date |
|------|------|-----------|------|
| System Owner | | | |
| ISSO | | | |

---

*End of Document 9 — Integrated Inventory Workbook*
