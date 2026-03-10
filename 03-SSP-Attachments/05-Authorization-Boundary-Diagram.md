# SSP ATTACHMENT: AUTHORIZATION BOUNDARY DIAGRAM

## FedRAMP Authorization Package — Document 5 of 28

| Field | Value |
|-------|-------|
| **Document Title** | Authorization Boundary Diagram |
| **Information System Name** | Mobile Device Information System (MDIS) |
| **System Identifier** | MDIS-HIGH-2026-001 |
| **Date** | March 10, 2026 |
| **Version** | 1.0 |

---

## 1. PURPOSE

This document provides the Authorization Boundary Diagram for the MDIS, clearly delineating all components within the FedRAMP authorization scope versus external dependencies.

---

## 2. AUTHORIZATION BOUNDARY DIAGRAM

```
╔══════════════════════════════════════════════════════════════════════════╗
║                    MDIS AUTHORIZATION BOUNDARY                          ║
║                    FedRAMP HIGH — MDIS-HIGH-2026-001                    ║
║                                                                          ║
║  ┌────────────────────────────────────────────────────────────────────┐  ║
║  │                     MOBILE PHONE (Primary IS)                      │  ║
║  │                                                                    │  ║
║  │  ┌──────────────────────────────────────────────────────────┐     │  ║
║  │  │  HARDWARE LAYER                                          │     │  ║
║  │  │  ┌──────────┐ ┌───────┐ ┌──────┐ ┌──────────────────┐  │     │  ║
║  │  │  │ SoC      │ │UICC  │ │QSEE  │ │ Communication    │  │     │  ║
║  │  │  │(Snapdrgn │ │SE    │ │TEE   │ │ Radios           │  │     │  ║
║  │  │  │ 720G     │ │(SIM) │ │(TZ)  │ │ ┌────┐ ┌──────┐ │  │     │  ║
║  │  │  └──────────┘ └───────┘ └──────┘ │ │Cell│ │Wi-Fi │ │  │     │  ║
║  │  │  ┌──────────┐ ┌───────────────┐  │ │LTE │ │ ac   │ │  │     │  ║
║  │  │  │Biometric │ │Internal       │  │ └────┘ └──────┘ │  │     │  ║
║  │  │  │Sensors   │ │Storage        │  │ ┌────┐ ┌──────┐ │  │     │  ║
║  │  │  │(FP/Face) │ │(128GB,FBE)   │  │ │ BT │ │ N/A  │ │  │     │  ║
║  │  │  └──────────┘ └───────────────┘  │ └────┘ │NO NFC│ │  │     │  ║
║  │  │  ┌──────────────────────────┐    │ ┌──────┴──────┐ │  │     │  ║
║  │  │  │ Display 1080x2400 440dpi │    │ │ USB 2.0 MTP │ │  │     │  ║
║  │  │  │ Display / Touchscreen    │    │ └──────────────┘ │  │     │  ║
║  │  │  └──────────────────────────┘    └──────────────────┘  │     │  ║
║  │  └──────────────────────────────────────────────────────────┘     │  ║
║  │                                                                    │  ║
║  │  ┌──────────────────────────────────────────────────────────┐     │  ║
║  │  │  FIRMWARE LAYER                                          │     │  ║
║  │  │  ┌─────────────┐ ┌──────────────┐ ┌─────────────────┐  │     │  ║
║  │  │  │ Boot Loader │ │ Baseband     │ │ SE Firmware     │  │     │  ║
║  │  │  │ (Verified)  │ │ Firmware     │ │ (Signed)        │  │     │  ║
║  │  │  └─────────────┘ └──────────────┘ └─────────────────┘  │     │  ║
║  │  └──────────────────────────────────────────────────────────┘     │  ║
║  │                                                                    │  ║
║  │  ┌──────────────────────────────────────────────────────────┐     │  ║
║  │  │  OS LAYER — Android 13 (Funtouch OS 13) — Patch 2023-10-01    │     │  ║
║  │  │  ┌───────────┐ ┌──────────┐ ┌────────┐ ┌────────────┐  │     │  ║
║  │  │  │ Kernel    │ │ SELinux  │ │ Crypto │ │ File-Based │  │     │  ║
║  │  │  │ 4.14.190  │ │Enforcing │ │ Module │ │ Encryption │  │     │  ║
║  │  │  └───────────┘ └──────────┘ │(NO FIPS│ │ AES-256-CTS│  │     │  ║
║  │  │                             │ CERT)  │ └────────────┘  │     │  ║
║  │  │                             └────────┘                  │     │  ║
║  │  └──────────────────────────────────────────────────────────┘     │  ║
║  │                                                                    │  ║
║  │  ┌──────────────────────────────────────────────────────────┐     │  ║
║  │  │  SECURITY & MANAGEMENT LAYER   >> ALL NOT INSTALLED <<  │     │  ║
║  │  │  ┌─────────┐ ┌──────────┐ ┌──────┐ ┌───────┐ ┌──────┐ │     │  ║
║  │  │  │ MDM     │ │ VPN      │ │ MTD/ │ │ DLP   │ │ PKI/ │ │     │  ║
║  │  │  │ NEEDED  │ │ NEEDED   │ │ AV   │ │ NEEDED│ │ Cert │ │     │  ║
║  │  │  └─────────┘ └──────────┘ └──────┘ └───────┘ └──────┘ │     │  ║
║  │  └──────────────────────────────────────────────────────────┘     │  ║
║  │                                                                    │  ║
║  │  ┌──────────────────────────────────────────────────────────┐     │  ║
║  │  │  WORK PROFILE / SECURE CONTAINER                         │     │  ║
║  │  │  ┌──────────────┐ ┌──────────────┐ ┌─────────────────┐ │     │  ║
║  │  │  │ Federal App  │ │ Federal App  │ │ Federal App     │ │     │  ║
║  │  │  │ 1 (Download/ │ │ 2 (Process/  │ │ 3 (Transfer/    │ │     │  ║
║  │  │  │  Ingest)     │ │  Execute)    │ │  Export)        │ │     │  ║
║  │  │  └──────────────┘ └──────────────┘ └─────────────────┘ │     │  ║
║  │  │                                                         │     │  ║
║  │  │  ┌─────────────────────────────────────────────────┐   │     │  ║
║  │  │  ENCRYPTED DATA STORE (**NOT** FIPS 140-3, AES-256-CTS) │   │     │  ║
║  │  │  │  [Federal Data] [Processed Output] [Audit Logs] │   │     │  ║
║  │  │  │  [Credentials] [Configuration] [Transfer Queue] │   │     │  ║
║  │  │  └─────────────────────────────────────────────────┘   │     │  ║
║  │  └──────────────────────────────────────────────────────────┘     │  ║
║  └────────────────────────────────────────────────────────────────────┘  ║
║                                                                          ║
║  ┌─────────────────── CONNECTED PERIPHERALS ──────────────────────────┐  ║
║  │                                                                    │  ║
║  │  ┌──────────────────┐  ┌──────────────────┐  ┌────────────────┐  │  ║
║  │  │ Peripheral #1    │  │ Peripheral #2    │  │ Peripheral #3  │  │  ║
║  │  │ (Bluetooth 5.x)  │  │ (USB-C Wired)    │  │ (Wi-Fi Direct) │  │  ║
║  │  │                  │  │                  │  │                │  │  ║
║  │  │ Type: [Printer/  │  │ Type: [Laptop/   │  │ Type: [Tablet/ │  │  ║
║  │  │  Display/Other]  │  │  Workstation]    │  │  Display]      │  │  ║
║  │  │ Auth: Cert+PIN   │  │ Auth: Cert+PIN   │  │ Auth: Cert+PIN │  │  ║
║  │  │ Encrypt: AES-CCM │  │ Encrypt: AES-GCM │  │ Encrypt: WPA3  │  │  ║
║  │  └──────────────────┘  └──────────────────┘  └────────────────┘  │  ║
║  └────────────────────────────────────────────────────────────────────┘  ║
╚══════════════════════════════════════════════════════════════════════════╝

  ┌──────────────────────── OUTSIDE BOUNDARY ────────────────────────────┐
  │                                                                      │
  │  ┌──────────────────┐  ┌──────────────────┐  ┌────────────────────┐ │
  │  │ Federal Data     │  │ MDM Server       │  │ SIEM / SOC        │ │
  │  │ Source           │  │ Infrastructure   │  │                    │ │
  │  │ (Separate ATO)   │  │ (FedRAMP Auth'd) │  │ (FedRAMP Auth'd)  │ │
  │  └──────────────────┘  └──────────────────┘  └────────────────────┘ │
  │                                                                      │
  │  ┌──────────────────┐  ┌──────────────────┐  ┌────────────────────┐ │
  │  │ Cellular Carrier │  │ Wi-Fi Network    │  │ Federal PKI / CA  │ │
  │  │ Network          │  │ Infrastructure   │  │                    │ │
  │  │ (Common Carrier) │  │ (Network layer)  │  │ (Trust anchor)     │ │
  │  └──────────────────┘  └──────────────────┘  └────────────────────┘ │
  └──────────────────────────────────────────────────────────────────────┘
```

---

## 3. BOUNDARY COMPONENT INVENTORY

### 3.1 Components INSIDE Authorization Boundary

| # | Component | Type | Description | Criticality |
|---|-----------|------|-------------|-------------|
| 1 | Mobile Phone | Hardware | Primary computing device (smartphone) | Critical |
| 2 | SoC (System on Chip) | Hardware | Qualcomm Snapdragon 720G (SM7125) — CPU Kryo 465, GPU Adreno 618 | Critical |
| 3 | Secure Element (SE) | Hardware | UICC SE (SIM-based OMAPI) — **no embedded SE / no StrongBox** | Critical |
| 4 | TEE | Hardware/Firmware | Qualcomm QSEE (ARM TrustZone) — Keymaster v1 | Critical |
| 5 | Biometric Sensors | Hardware | Fingerprint reader + Face recognition camera | Critical |
| 6 | Internal Storage | Hardware | 128 GB UFS, FBE encrypted (93% utilized) | Critical |
| 7 | Cellular Radio | Hardware | LTE modem (Snapdragon 720G integrated) — Dual SIM DSDS | High |
| 8 | Wi-Fi Radio | Hardware | 802.11ac (Wi-Fi 5) — MAC: 96:9c:f1:92:c2:e8 | High |
| 9 | Bluetooth Radio | Hardware | Bluetooth Classic + BLE — MAC: 30:AF:CE:D4:FC:D6 | High |
| 10 | ~~NFC Controller~~ | ~~Hardware~~ | **NOT PRESENT on vivo V2025** | N/A |
| 11 | USB 2.0 Port (Micro-USB) | Hardware | Wired data/power interface — MTP mode, 480 Mbps | High |
| 12 | Boot Firmware | Firmware | Secure/verified boot chain | Critical |
| 13 | Baseband Firmware | Firmware | Cellular modem firmware | High |
| 14 | SE Firmware | Firmware | UICC SE firmware (SIM-based) | Critical |
| 15 | Mobile OS | Software | Android 13 / Funtouch OS 13 (patch 2023-10-01) | Critical |
| 16 | MDM Agent | Software | **NOT INSTALLED — TO BE DEPLOYED** | Critical |
| 17 | VPN Client | Software | **NOT INSTALLED — TO BE DEPLOYED** | Critical |
| 18 | MTD/AV Agent | Software | **NOT INSTALLED — TO BE DEPLOYED** | Critical |
| 19 | DLP Agent | Software | **NOT INSTALLED — TO BE DEPLOYED** | High |
| 20 | PKI Middleware | Software | **NOT INSTALLED — TO BE DEPLOYED** | Critical |
| 21 | Federal App 1 | Software | Data download/ingest application | High |
| 22 | Federal App 2 | Software | Data processing/execution application | High |
| 23 | Federal App 3 | Software | Data transfer/export application | High |
| 24 | Peripheral #1 | Hardware | Bluetooth-connected device | High |
| 25 | Peripheral #2 | Hardware | USB-connected device | High |
| 26 | Peripheral #3 | Hardware | Wi-Fi Direct-connected device | High |
| 27 | Federal Data (at rest) | Data | Encrypted Federal HIGH data on device | Critical |
| 28 | Federal Data (in transit) | Data | Data being transferred via any channel | Critical |

### 3.2 Components OUTSIDE Authorization Boundary

| # | Component | Justification for Exclusion | ISA/MOU |
|---|-----------|---------------------------|---------|
| 1 | Federal Data Source | Separate system with own FedRAMP ATO | ISA-001 |
| 2 | MDM Server Infrastructure | Separate FedRAMP-authorized system | ISA-002 |
| 3 | SIEM/SOC | Separate FedRAMP-authorized system | ISA-003 |
| 4 | Cellular Carrier Network | Common carrier; outside organizational control | N/A |
| 5 | Wi-Fi Network Infrastructure | Carrier/provider managed; VPN mitigates | N/A |
| 6 | Federal PKI/CA | Separate Federal trust infrastructure | ISA-004 |

---

## 4. BOUNDARY TRUST ZONES

| Zone | Trust Level | Components | Protection |
|------|------------|-----------|-----------|
| **Zone 1: Hardware Root of Trust** | Highest | SE, TEE, Secure Boot | Hardware-enforced isolation |
| **Zone 2: OS Kernel** | High | Kernel, SELinux/Sandbox, Crypto Module | Mandatory access control |
| **Zone 3: Work Profile Container** | High | Federal apps, encrypted data store | Container isolation + encryption |
| **Zone 4: Security Agents** | High | MDM, VPN, MTD, DLP, PKI | Policy enforcement |
| **Zone 5: Communication Channels** | Medium-High | All radio interfaces with encryption | Encrypted tunnels |
| **Zone 6: Connected Peripherals** | Medium | Authorized receiving devices | Authenticated + encrypted connection |
| **Zone 7: Personal Profile** | Low (untrusted) | Personal apps (if dual-use device) | Isolated from work profile |

---

## 5. APPROVALS

| Role | Name | Signature | Date |
|------|------|-----------|------|
| System Owner | | | |
| ISSO | | | |

---

*End of Document 5 — Authorization Boundary Diagram*
