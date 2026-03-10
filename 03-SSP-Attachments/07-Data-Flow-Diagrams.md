# SSP ATTACHMENT: DATA FLOW DIAGRAMS

## FedRAMP Authorization Package — Document 7 of 28

| Field | Value |
|-------|-------|
| **Document Title** | Data Flow Diagrams |
| **Information System Name** | Mobile Device Information System (MDIS) |
| **System Identifier** | MDIS-HIGH-2026-001 |
| **Date** | March 10, 2026 |
| **Version** | 1.0 |

---

## 1. PURPOSE

This document provides detailed data flow diagrams showing how HIGH-baseline Federal data moves through the MDIS — from download, through processing, to transfer to connected peripheral devices.

---

## 2. DATA FLOW OVERVIEW

```
┌─────────────┐                                              ┌────────────────┐
│ FEDERAL     │    FLOW 1: DOWNLOAD                          │ CONNECTED      │
│ DATA        │ ──────────────────────┐                      │ PERIPHERALS    │
│ SOURCE      │                       │                      │                │
└─────────────┘                       ▼                      │  ┌──────────┐  │
                              ┌───────────────┐              │  │Device #1 │  │
                              │ MOBILE PHONE  │ FLOW 3:      │  │(BT)      │  │
                              │               │ TRANSFER ───►│  └──────────┘  │
                              │  FLOW 2:      │              │  ┌──────────┐  │
                              │  PROCESS/     │ ────────────►│  │Device #2 │  │
                              │  EXECUTE      │              │  │(USB)     │  │
                              │               │ ────────────►│  └──────────┘  │
                              └───────────────┘              │  ┌──────────┐  │
                                      │                      │  │Device #3 │  │
                                      │ FLOW 4: AUDIT        │  │(Wi-Fi)   │  │
                                      ▼                      │  └──────────┘  │
                              ┌───────────────┐              └────────────────┘
                              │ SIEM / SOC    │
                              │ (Audit Logs)  │
                              └───────────────┘
```

---

## 3. FLOW 1: FEDERAL DATA DOWNLOAD

### 3.1 Flow Diagram

```
┌─────────────────────────────────────────────────────────────────────────┐
│ FLOW 1: FEDERAL DATA DOWNLOAD                                          │
│                                                                         │
│  ┌──────────────┐                                                      │
│  │ Federal Data │                                                      │
│  │ Source       │                                                      │
│  │ Server       │                                                      │
│  └──────┬───────┘                                                      │
│         │                                                              │
│         │ Step 1: Mutual TLS 1.3 Handshake                            │
│         │ (x.509 certificate exchange)                                 │
│         │ - Server presents Federal PKI certificate                    │
│         │ - Device presents derived PIV credential                     │
│         ▼                                                              │
│  ┌──────────────┐                                                      │
│  │ TLS 1.3      │                                                      │
│  │ Session       │                                                      │
│  │ Established   │                                                      │
│  └──────┬───────┘                                                      │
│         │                                                              │
│         │ Step 2: User Authentication                                  │
│         │ - MFA challenge (PIV + biometric)                            │
│         │ - Authorization token issued                                 │
│         ▼                                                              │
│  ┌──────────────┐                                                      │
│  │ Data Request │                                                      │
│  │ API Call     │                                                      │
│  │ (HTTPS GET)  │                                                      │
│  └──────┬───────┘                                                      │
│         │                                                              │
│         │ Step 3: Encrypted Data Transfer                              │
│         │ - Data encrypted with TLS 1.3 (AES-256-GCM)                 │
│         │ - Transmitted through VPN tunnel                             │
│         │ - Integrity verified (TLS record MAC)                       │
│         ▼                                                              │
│  ┌──────────────────────────────────────────────────────┐              │
│  │ ON MOBILE DEVICE                                      │              │
│  │                                                       │              │
│  │  Step 4: VPN Tunnel Decryption                       │              │
│  │  ┌──────────────┐                                    │              │
│  │  │ VPN Client   │ Decrypt outer VPN layer             │              │
│  │  └──────┬───────┘                                    │              │
│  │         │                                             │              │
│  │  Step 5: TLS Decryption in Secure Container          │              │
│  │  ┌──────────────┐                                    │              │
│  │  │ Federal App  │ Decrypt TLS payload in TEE          │              │
│  │  │ (Download)   │ Verify data integrity (hash check)  │              │
│  │  └──────┬───────┘                                    │              │
│  │         │                                             │              │
│  │  Step 6: Data Classification & Storage               │              │
│  │  ┌──────────────┐                                    │              │
│  │  │ Encrypted    │ - Apply data classification label   │              │
│  │  │ Storage      │ - Encrypt with file-based key       │              │
│  │  │ (AES-256,    │   (AES-256, hardware-backed)       │              │
│  │  │  FIPS 140-3) │ - Write to work profile storage    │              │
│  │  └──────────────┘ - Generate audit record             │              │
│  │                                                       │              │
│  └──────────────────────────────────────────────────────┘              │
└─────────────────────────────────────────────────────────────────────────┘

DATA CHARACTERISTICS:
- Classification: HIGH (Confidentiality: HIGH, Integrity: HIGH)
- Encryption Layers: VPN (IPsec/TLS) + Application TLS 1.3 + Storage AES-256
- Authentication: Mutual TLS + MFA (PIV + biometric)
- Integrity: TLS MAC + application hash verification + storage integrity check
- Audit: Event logged at each step (timestamp, user, action, data ID, outcome)
```

---

## 4. FLOW 2: DATA PROCESSING / EXECUTION

### 4.1 Flow Diagram

```
┌─────────────────────────────────────────────────────────────────────────┐
│ FLOW 2: DATA PROCESSING / EXECUTION ON MOBILE DEVICE                   │
│                                                                         │
│  ┌──────────────────────────────────────────────────────────────┐      │
│  │ WORK PROFILE / SECURE CONTAINER                              │      │
│  │                                                              │      │
│  │  Step 1: Application Launch                                  │      │
│  │  ┌──────────────┐                                           │      │
│  │  │ User taps    │ - Biometric reauthentication             │      │
│  │  │ Federal App  │ - App integrity verified (signature)      │      │
│  │  │              │ - App permissions validated                │      │
│  │  └──────┬───────┘ - Audit: app_launch event logged         │      │
│  │         │                                                    │      │
│  │  Step 2: Data Retrieval from Encrypted Storage              │      │
│  │  ┌──────────────┐                                           │      │
│  │  │ Encrypted    │ - File decryption key retrieved from TEE  │      │
│  │  │ Storage      │ - Data decrypted in secure memory         │      │
│  │  │              │ - Integrity hash verified                  │      │
│  │  └──────┬───────┘ - Audit: data_access event logged        │      │
│  │         │                                                    │      │
│  │  Step 3: Data Processing in Application                     │      │
│  │  ┌──────────────┐                                           │      │
│  │  │ Federal App  │ - Data processed per application logic    │      │
│  │  │ Processing   │ - Processing occurs in app sandbox        │      │
│  │  │ Engine       │ - No data leakage to other apps           │      │
│  │  │              │ - Screen capture disabled                  │      │
│  │  │              │ - Clipboard restricted to work profile     │      │
│  │  └──────┬───────┘ - Audit: data_process event logged       │      │
│  │         │                                                    │      │
│  │         ├─────────────────────────────────┐                 │      │
│  │         │                                 │                 │      │
│  │  Step 4a: Save Results                Step 4b: Display     │      │
│  │  ┌──────────────┐              ┌──────────────┐            │      │
│  │  │ Re-encrypt   │              │ Render to    │            │      │
│  │  │ processed    │              │ screen       │            │      │
│  │  │ output       │              │ (no screen   │            │      │
│  │  │ Store in     │              │  capture)    │            │      │
│  │  │ encrypted    │              └──────────────┘            │      │
│  │  │ storage      │              Audit: data_display logged  │      │
│  │  └──────────────┘                                          │      │
│  │  New hash generated                                        │      │
│  │  Audit: data_modify event logged                           │      │
│  │                                                              │      │
│  └──────────────────────────────────────────────────────────────┘      │
└─────────────────────────────────────────────────────────────────────────┘

DATA PROTECTION DURING PROCESSING:
- Data only decrypted in application sandbox
- TEE used for cryptographic operations
- Memory protection: data cleared from RAM after processing
- No persistence in swap/page files (encrypted memory)
- DLP monitors for unauthorized data movement
- All operations audited
```

---

## 5. FLOW 3: DATA TRANSFER TO CONNECTED PERIPHERALS

### 5.1 Flow Diagram

```
┌─────────────────────────────────────────────────────────────────────────┐
│ FLOW 3: DATA TRANSFER TO CONNECTED PERIPHERALS                         │
│                                                                         │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │ ON MOBILE DEVICE                                                  │  │
│  │                                                                   │  │
│  │  Step 1: Transfer Initiation                                     │  │
│  │  ┌──────────────┐                                                │  │
│  │  │ User selects │ - User authenticated (MFA)                     │  │
│  │  │ data for     │ - Transfer authorization verified              │  │
│  │  │ transfer     │ - Data classification checked against policy   │  │
│  │  └──────┬───────┘ - DLP policy evaluated (approve/deny)         │  │
│  │         │         - Audit: transfer_initiate event logged        │  │
│  │         │                                                         │  │
│  │  Step 2: Destination Device Verification                         │  │
│  │  ┌──────────────┐                                                │  │
│  │  │ Verify       │ - Is device on authorized inventory?           │  │
│  │  │ peripheral   │ - Device certificate valid?                    │  │
│  │  │ authorization│ - Device compliance status (if MDM-managed)?   │  │
│  │  └──────┬───────┘ - Audit: device_verify event logged           │  │
│  │         │                                                         │  │
│  │         │ [DENIED] ──► Transfer blocked; alert ISSO              │  │
│  │         │                                                         │  │
│  │         │ [APPROVED]                                              │  │
│  │         ▼                                                         │  │
│  │  Step 3: Secure Channel Establishment                            │  │
│  │  ┌──────────────┐                                                │  │
│  │  │ Establish    │                                                │  │
│  │  │ encrypted    │ Protocol depends on connection type:           │  │
│  │  │ channel      │                                                │  │
│  │  └──────┬───────┘                                                │  │
│  │         │                                                         │  │
│  └─────────┼─────────────────────────────────────────────────────────┘  │
│            │                                                            │
│  ┌─────────┼─────────────────────────────────────────────────────────┐  │
│  │         ▼                                                         │  │
│  │  ┌──────────────────────────────────────────────────────────────┐│  │
│  │  │ BLUETOOTH PATH          USB PATH          WI-FI DIRECT PATH ││  │
│  │  │                                                              ││  │
│  │  │ BLE Secure Connection   Device Certificate  WPA3 Handshake  ││  │
│  │  │ (AES-CCM, 128-bit)     Verification        (AES-256-GCM)   ││  │
│  │  │ Mutual Device Auth     App-Layer AES-256    + App-Layer     ││  │
│  │  │ via certificates       -GCM encryption      AES-256-GCM    ││  │
│  │  └──────────────────────────────────────────────────────────────┘│  │
│  │                                                                   │  │
│  │  Step 4: Data Packaging and Transfer                             │  │
│  │  ┌──────────────┐                                                │  │
│  │  │ Package data │ - Generate cryptographic hash of data          │  │
│  │  │ for transfer │ - Include data classification metadata         │  │
│  │  │              │ - Include transfer manifest (ID, timestamp,    │  │
│  │  │              │   source, destination, hash, classification)   │  │
│  │  │              │ - Encrypt package with session key             │  │
│  │  └──────┬───────┘ - Transmit over encrypted channel             │  │
│  │         │                                                         │  │
│  │         ▼                                                         │  │
│  │  ┌──────────────────────────────────────────────────────────────┐│  │
│  │  │ CONNECTED PERIPHERAL                                         ││  │
│  │  │                                                              ││  │
│  │  │  Step 5: Receipt and Verification                           ││  │
│  │  │  ┌──────────────┐                                           ││  │
│  │  │  │ Receive &    │ - Decrypt data with session key           ││  │
│  │  │  │ verify       │ - Verify hash integrity                   ││  │
│  │  │  │              │ - Verify manifest metadata                ││  │
│  │  │  │              │ - Acknowledge receipt to mobile device     ││  │
│  │  │  └──────────────┘                                           ││  │
│  │  │                                                              ││  │
│  │  │  Step 6: Acknowledgment & Logging                           ││  │
│  │  │  ┌──────────────┐                                           ││  │
│  │  │  │ Acknowledge  │ - Receipt ACK sent back to mobile device  ││  │
│  │  │  │ to mobile    │ - Mobile device logs: transfer_complete   ││  │
│  │  │  │              │ - Hash comparison: source vs destination   ││  │
│  │  │  └──────────────┘ - CONFIRMED or MISMATCH logged           ││  │
│  │  └──────────────────────────────────────────────────────────────┘│  │
│  └───────────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────────┘

TRANSFER AUDIT RECORD:
┌────────────────────────────────────────────────────────────┐
│ Transfer ID:      [UUID]                                    │
│ Timestamp:        [ISO 8601 UTC]                           │
│ Operator:         [User Identity]                          │
│ Source Device:    [Mobile Phone Serial/ID]                  │
│ Destination:      [Peripheral Serial/ID + Type]            │
│ Connection Type:  [Bluetooth/USB/Wi-Fi Direct]             │
│                   (NFC NOT available on vivo V2025)         │
│ Data ID:          [File/Object Identifier]                 │
│ Classification:   HIGH                                      │
│ Data Size:        [bytes]                                  │
│ Source Hash:      [SHA-384]                                │
│ Destination Hash: [SHA-384]                                │
│ Hash Match:       [CONFIRMED / MISMATCH]                   │
│ Encryption:       [Algorithm + Key ID]                     │
│ DLP Decision:     [APPROVED]                               │
│ Status:           [COMPLETE / FAILED / ABORTED]            │
└────────────────────────────────────────────────────────────┘
```

---

## 6. FLOW 4: AUDIT LOG FLOW

```
┌─────────────────────────────────────────────────────────────────────────┐
│ FLOW 4: AUDIT LOG COLLECTION AND FORWARDING                            │
│                                                                         │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │ ON MOBILE DEVICE — AUDIT SOURCES                                  │  │
│  │                                                                   │  │
│  │  ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐ ┌──────┐    │  │
│  │  │ OS  │ │ MDM │ │ VPN │ │ MTD │ │ DLP │ │ Apps│ │Periph│    │  │
│  │  │Logs │ │Logs │ │Logs │ │Logs │ │Logs │ │Logs │ │ Logs │    │  │
│  │  └──┬──┘ └──┬──┘ └──┬──┘ └──┬──┘ └──┬──┘ └──┬──┘ └──┬───┘    │  │
│  │     └───────┴───────┴───────┴───────┴───────┴───────┘          │  │
│  │                             │                                     │  │
│  │                             ▼                                     │  │
│  │                 ┌──────────────────────┐                         │  │
│  │                 │ LOCAL AUDIT AGENT    │                         │  │
│  │                 │                      │                         │  │
│  │                 │ - Aggregate all logs │                         │  │
│  │                 │ - Normalize format   │                         │  │
│  │                 │ - Encrypt locally    │                         │  │
│  │                 │ - Buffer if offline  │                         │  │
│  │                 └──────────┬───────────┘                         │  │
│  │                            │                                      │  │
│  │                 ┌──────────┴───────────┐                         │  │
│  │                 │ LOCAL ENCRYPTED LOG  │                         │  │
│  │                 │ STORE                │                         │  │
│  │                 │ (Append-only,        │                         │  │
│  │                 │  AES-256 encrypted)  │                         │  │
│  │                 └──────────┬───────────┘                         │  │
│  └────────────────────────────┼──────────────────────────────────────┘  │
│                               │                                         │
│                    ┌──────────┴───────────┐                             │
│                    │ TLS 1.3 (port 6514)  │                             │
│                    │ Syslog over TLS      │                             │
│                    │ Mutual certificate   │                             │
│                    │ authentication        │                             │
│                    └──────────┬───────────┘                             │
│                               │                                         │
│                    ┌──────────▼───────────┐                             │
│                    │ SIEM / SOC           │                             │
│                    │ (FedRAMP Authorized) │                             │
│                    │                      │                             │
│                    │ - Correlation rules  │                             │
│                    │ - Real-time alerting │                             │
│                    │ - Long-term storage  │                             │
│                    │   (1+ year retention)│                             │
│                    │ - Forensic analysis  │                             │
│                    └─────────────────────-┘                             │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. FLOW 5: MDM MANAGEMENT FLOW

```
┌─────────────────────────────────────────────────────────────────────────┐
│ FLOW 5: MDM MANAGEMENT                                                  │
│                                                                         │
│  ┌──────────────────┐       TLS 1.3        ┌──────────────────────┐   │
│  │ MDM Server       │◄════════════════════►│ MDM Agent on Device  │   │
│  │ (FedRAMP Auth'd) │  Mutual Cert Auth     │                      │   │
│  └──────────────────┘                       └──────────────────────┘   │
│                                                                         │
│  Inbound to Device (Server → Device):                                  │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │ - Security policy profiles                                       │  │
│  │ - Configuration profiles (Wi-Fi, VPN, email, restrictions)       │  │
│  │ - Application deployment (install, update, remove)               │  │
│  │ - Compliance rules and actions                                   │  │
│  │ - Remote lock / remote wipe commands                             │  │
│  │ - Certificate provisioning                                       │  │
│  └──────────────────────────────────────────────────────────────────┘  │
│                                                                         │
│  Outbound from Device (Device → Server):                               │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │ - Device compliance status                                       │  │
│  │ - Installed application inventory                                │  │
│  │ - OS version and patch level                                     │  │
│  │ - Security posture (encryption, jailbreak status)                │  │
│  │ - Location (if authorized for device tracking)                   │  │
│  │ - Device health attestation                                      │  │
│  └──────────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. DATA SENSITIVITY MAPPING

| Flow | Data Classification | Confidentiality | Integrity | Encryption | Auth Required |
|------|-------------------|-----------------|-----------|------------|---------------|
| 1: Download | HIGH | HIGH | HIGH | TLS 1.3 + VPN + Storage | Mutual TLS + MFA |
| 2: Process | HIGH | HIGH | HIGH | In-memory (TEE-backed) | Biometric reauth |
| 3: Transfer | HIGH | HIGH | HIGH | BLE SC / USB AES / WPA3 | MFA + Device cert |
| 4: Audit | MODERATE-HIGH | MODERATE | HIGH | TLS 1.3 + Storage | Mutual cert |
| 5: Management | MODERATE-HIGH | MODERATE | HIGH | TLS 1.3 | Mutual cert |

---

## 9. APPROVALS

| Role | Name | Signature | Date |
|------|------|-----------|------|
| System Owner | | | |
| ISSO | | | |

---

*End of Document 7 — Data Flow Diagrams*
