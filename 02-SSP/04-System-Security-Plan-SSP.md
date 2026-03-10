# SYSTEM SECURITY PLAN (SSP)
# FedRAMP HIGH BASELINE

## FedRAMP Authorization Package — Document 4 of 28

| Field | Value |
|-------|-------|
| **Document Title** | System Security Plan — FedRAMP High Baseline |
| **Information System Name** | Mobile Device Information System (MDIS) |
| **System Identifier** | MDIS-HIGH-2026-001 |
| **System Owner Organization** | Hariharan |
| **System Owner** | Hariharan |
| **ISSO** | [Information System Security Officer Name] |
| **Authorizing Official** | [AO Name and Agency] |
| **FedRAMP Baseline** | HIGH |
| **Date** | March 10, 2026 |
| **Version** | 1.0 |
| **NIST Framework** | NIST SP 800-53 Rev 5 |

---

## TABLE OF CONTENTS

1. [System Identification](#1-system-identification)
2. [System Overview](#2-system-overview)
3. [System Environment](#3-system-environment)
4. [Authorization Boundary](#4-authorization-boundary)
5. [System Architecture](#5-system-architecture)
6. [Data Flow](#6-data-flow)
7. [Ports, Protocols, and Services](#7-ports-protocols-and-services)
8. [System Interconnections](#8-system-interconnections)
9. [Applicable Laws and Regulations](#9-applicable-laws-and-regulations)
10. [Security Control Implementation](#10-security-control-implementation)
    - AC – Access Control
    - AT – Awareness and Training
    - AU – Audit and Accountability
    - CA – Security Assessment and Authorization
    - CM – Configuration Management
    - CP – Contingency Planning
    - IA – Identification and Authentication
    - IR – Incident Response
    - MA – Maintenance
    - MP – Media Protection
    - PE – Physical and Environmental Protection
    - PL – Planning
    - PM – Program Management
    - PS – Personnel Security
    - RA – Risk Assessment
    - SA – System and Services Acquisition
    - SC – System and Communications Protection
    - SI – System and Information Integrity
    - SR – Supply Chain Risk Management
    - PT – PII Processing and Transparency

---

## 1. SYSTEM IDENTIFICATION

### 1.1 System Name and Identifier

| Field | Value |
|-------|-------|
| System Name | Mobile Device Information System (MDIS) |
| Unique Identifier | MDIS-HIGH-2026-001 |
| FedRAMP Package ID | [Assigned by FedRAMP PMO] |
| System Version | 1.0 |
| Service Model | N/A (Standalone mobile information system) |
| Deployment Model | Private (single-tenant mobile device) |

### 1.2 System Categorization

| Security Objective | Impact Level |
|-------------------|-------------|
| Confidentiality | HIGH |
| Integrity | HIGH |
| Availability | HIGH |
| **Overall** | **HIGH** |

*Reference: FIPS 199 Security Categorization (Document 1)*

### 1.3 Digital Identity Levels

| Level | Value |
|-------|-------|
| Identity Assurance Level (IAL) | IAL3 |
| Authenticator Assurance Level (AAL) | AAL3 |
| Federation Assurance Level (FAL) | FAL3 |

*Reference: Digital Identity Worksheet (Document 3)*

### 1.4 Authorization Type

| Field | Value |
|-------|-------|
| Authorization Path | ☐ JAB / ☐ Agency |
| Sponsoring Agency | [Agency Name] |
| Authorizing Official | [AO Name, Title] |
| AO Contact | [Email, Phone] |

### 1.5 Key Personnel

| Role | Name | Organization | Contact |
|------|------|-------------|---------|
| System Owner | [Name] | [Org] | [Email] |
| ISSO | [Name] | [Org] | [Email] |
| ISSM | [Name] | [Org] | [Email] |
| Authorizing Official | [Name] | [Agency] | [Email] |
| 3PAO Lead Assessor | [Name] | [3PAO] | [Email] |
| Privacy Officer | [Name] | [Org] | [Email] |
| Incident Response POC | [Name] | [Org] | [Email] |

---

## 2. SYSTEM OVERVIEW

### 2.1 General System Description

The Mobile Device Information System (MDIS) is a mobile phone-based computing platform authorized to download, process, store, and transfer Federal information classified at the HIGH impact level under FIPS 199.

**Mission:** To provide secure mobile access to HIGH-baseline Federal information, enabling authorized users to process that information using vetted mobile applications and securely transfer outputs to authorized peripheral devices.

### 2.2 System Function

| Function | Description |
|----------|-------------|
| **Download** | Securely retrieve HIGH-baseline Federal data from authorized Federal data sources over encrypted channels (TLS 1.3 over cellular or Wi-Fi) |
| **Process/Execute** | Execute and manipulate Federal data using approved, vetted applications installed on the mobile device |
| **Store** | Securely store Federal data in FIPS 140-3 encrypted storage on the device |
| **Transfer** | Transfer processed data to authorized, inventoried peripheral devices connected via Bluetooth Classic/BLE, USB 2.0, or Wi-Fi Direct |
| **Audit** | Log all operations on Federal data for accountability and forensic purposes |
| **Protect** | Enforce security controls to protect the confidentiality, integrity, and availability of Federal data |

### 2.3 System Users

| User Type | Total Users | Privileged? | Access Method | Authentication |
|-----------|-------------|-------------|---------------|---------------|
| Device Owner/Operator | 1 | Yes | Physical device access | Biometric + PIN + PIV |
| Application Users | 1-3 | No | Application-level access | MFA per application |
| MDM Administrator | 1-2 | Yes (remote) | MDM console | PIV/CAC + MFA |
| Incident Response Team | 2-4 | Yes (remote) | Remote wipe/lock interface | MFA + role auth |

### 2.4 System Components

| Component | Description | Manufacturer | Version |
|-----------|-------------|-------------|---------|
| Mobile Device | vivo V2025 smartphone (Qualcomm Snapdragon 720G / SM7125) | vivo | Model V2025 (2025T), Serial: fc2014f4 |
| Operating System | Android 13 with Funtouch OS 13 Global (vOS 4.0) | vivo / Google | Build TP1A.220624.014, API 33, Patch 2023-10-01 |
| MDM Agent | Mobile Device Management client (to be enrolled) | [e.g., VMware Workspace ONE / Microsoft Intune / Ivanti] | [Version] |
| VPN Client | Encrypted tunnel for Federal data download (to be deployed) | [e.g., Cisco AnyConnect / Palo Alto GlobalProtect] | [Version] |
| Federal App 1 | [Application Name — data processing] | [Publisher] | [Version] |
| Federal App 2 | [Application Name — data viewer] | [Publisher] | [Version] |
| Federal App 3 | [Application Name — data transfer] | [Publisher] | [Version] |
| Antimalware | Mobile threat defense (to be deployed) | [e.g., Lookout / Zimperium / CrowdStrike Falcon Mobile] | [Version] |
| Secure Container | Android Enterprise Work Profile | Google / vivo (Funtouch OS) | Android 13 managed_users |
| Certificate Store | PIV-derived credentials | [OS native + middleware] | [Version] |

---

## 3. SYSTEM ENVIRONMENT

### 3.1 Physical Environment

| Characteristic | Description |
|---------------|-------------|
| **Primary Location** | Mobile (no fixed data center) — device travels with user |
| **Operating Environments** | Office, field, transit, home office, secure facilities |
| **Physical Controls** | User possession, device lock screen, device tracking/GPS, remote wipe |
| **Environment Classification** | Uncontrolled physical environment (significant risk factor) |

### 3.2 Logical Environment

| Layer | Components |
|-------|-----------|
| **Hardware** | Qualcomm SM7125 SoC (Kryo 465 CPU, Adreno 618 GPU), Qualcomm QSEE TrustZone TEE, UICC SE (SIM-based), Bluetooth Classic/BLE radio, Wi-Fi 802.11ac radio (5 GHz), Qualcomm cellular modem (LTE, Dual SIM DSDS), USB 2.0 controller, fingerprint sensor, face recognition camera |
| **Firmware** | Device firmware (vivo), Qualcomm baseband SS.AT.4.4.c5-00072-RENNELL_GEN_PACK-1.4768.34, UICC SE firmware (all signed by manufacturer) |
| **OS** | Android 13 (Funtouch OS 13 Global, vOS 4.0), Kernel 4.14.190-perf+, SELinux Enforcing — to be hardened per Android STIG |
| **Middleware** | MDM agent (to be deployed), VPN client (to be deployed), PKI middleware (to be deployed), Android Enterprise Work Profile |
| **Applications** | 365 total packages (68 user-installed); Federal apps to be deployed in Work Profile; currently includes Claude, ChatGPT, Zoho Suite, Google Workspace, Brave, Signal, educational apps |
| **Data** | Federal HIGH-baseline data (to be encrypted at rest via FBE AES-256-CTS and in transit via VPN + TLS 1.3) |

### 3.3 Network Environment

| Network | Type | Use | Encryption |
|---------|------|-----|------------|
| Cellular (LTE / Dual SIM DSDS) | WAN | Primary data download path — SIM 1: Airtel, SIM 2: BSNL | Carrier encryption + VPN (TLS 1.3/IPsec) |
| Wi-Fi (802.11ac / Wi-Fi 5) | LAN/WAN | Secondary data download path — currently: Airtel_hari_8080 (5 GHz, WPA2-PSK, 433 Mbps) | WPA2-PSK (upgrade to WPA3-Enterprise REQUIRED) + VPN |
| Bluetooth Classic + BLE | PAN | Peripheral device connectivity — BT MAC: 30:AF:CE:D4:FC:D6 | BLE Secure Connections (AES-CCM) |
| USB 2.0 (Micro-USB) | DAS | Wired peripheral connectivity — 480 Mbps, MTP mode | Application-layer encryption |
| ~~NFC~~ | ~~PAN~~ | **NOT AVAILABLE — vivo V2025 has NO NFC hardware** | N/A — PIV/CAC must use alternative (USB reader or BLE) |
| Wi-Fi Direct | PAN | Peripheral device connectivity | WPA2/WPA3 |

---

## 4. AUTHORIZATION BOUNDARY

### 4.1 Boundary Description

The MDIS authorization boundary encompasses:

1. **The mobile phone** — all hardware, firmware, operating system, and installed software
2. **Installed applications** — all applications that process, store, or transmit Federal data
3. **On-device data** — all Federal data stored on the device (internal storage)
4. **Communication channels** — all network interfaces from the device to Federal data sources and to connected peripherals
5. **Connected peripherals** — all devices authorized to receive transferred Federal data, including their connection interfaces
6. **MDM management channel** — the management path between the device and MDM infrastructure
7. **Credentials and certificates** — all cryptographic material on the device

### 4.2 Boundary Diagram

*See SSP Attachment: Authorization Boundary Diagram (Document 5)*

```
+================================================================+
|                    AUTHORIZATION BOUNDARY                        |
|                                                                  |
|  +----------------------------------------------------------+   |
|  |                   MOBILE PHONE (MDIS)                     |   |
|  |  +----------+ +--------+ +-------+ +------------------+  |   |
|  |  | Hardware | |Firmware| |  OS   | | Security Agent   |  |   |
|  |  | (SoC,SE, | |(signed)| |(hard- | | (MDM,AV,VPN,    |  |   |
|  |  |  TEE,    | |        | | ened) | |  DLP)            |  |   |
|  |  |  sensors)| |        | |       | |                  |  |   |
|  |  +----------+ +--------+ +-------+ +------------------+  |   |
|  |  +--------------------------------------------------+    |   |
|  |  | FEDERAL DATA APPLICATIONS (vetted & whitelisted) |    |   |
|  |  | [App 1] [App 2] [App 3]                          |    |   |
|  |  +--------------------------------------------------+    |   |
|  |  +--------------------------------------------------+    |   |
|  |  | ENCRYPTED STORAGE (FIPS 140-3, AES-256)          |    |   |
|  |  | [Federal Data] [Audit Logs] [Credentials]        |    |   |
|  |  +--------------------------------------------------+    |   |
|  +----------------------------------------------------------+   |
|                                                                  |
|  +-------------------+  +-----------+  +-------------------+     |
|  | CONNECTED DEVICE 1|  | CONNECTED |  | CONNECTED DEVICE 3|    |
|  | (Bluetooth)       |  | DEVICE 2  |  | (Wi-Fi Direct)    |    |
|  +-------------------+  | (USB)     |  +-------------------+     |
|                         +-----------+                            |
+================================================================+
          |                     |
          | (Outside Boundary)  |
          v                     v
+------------------+   +------------------+
| Federal Data     |   | MDM              |
| Source (Cloud/   |   | Infrastructure   |
| On-Prem)         |   | (FedRAMP Auth'd) |
+------------------+   +------------------+
```

### 4.3 Components Inside Boundary

| Component | Inside Boundary | Justification |
|-----------|:-:|--------------|
| Mobile phone hardware | ✅ | Primary processing platform |
| Mobile OS | ✅ | Execution environment for all operations |
| Federal data apps | ✅ | Process HIGH data |
| On-device storage | ✅ | Stores HIGH data |
| Security agents (MDM, AV, VPN) | ✅ | Enforce security controls |
| Communication radios | ✅ | Data transmission paths |
| Connected peripherals | ✅ | Receive transferred Federal data |
| Cellular carrier network | ❌ | Common carrier; outside organizational control |
| Wi-Fi access points (public) | ❌ | Outside organizational control; VPN mitigates |
| Federal data source servers | ❌ | Separate system with own ATO |
| MDM server infrastructure | ❌ | Separate FedRAMP-authorized system |

---

## 5. SYSTEM ARCHITECTURE

### 5.1 Architecture Description

The MDIS employs a layered security architecture:

**Layer 1 — Hardware Security Foundation**
- UICC Secure Element (SIM-based OMAPI) for limited cryptographic operations — **no embedded SE / no StrongBox**
- Qualcomm QSEE TrustZone TEE (SM7125) for secure processing + Keymaster v1
- Hardware-backed biometric sensors (fingerprint + face recognition)
- Verified boot chain (state: green / locked bootloader)
- **GAP: No NFC hardware — PIV/CAC contactless auth not possible**

**Layer 2 — Operating System Security**
- Android 13 (Funtouch OS 13 Global, vOS 4.0) — **CRITICAL: Security patch 2023-10-01 (29 months behind)**
- SELinux Enforcing mode
- File-Based Encryption (FBE) with AES-256-CTS — **NOT FIPS 140-3 validated for this build**
- Application sandboxing via Android sandbox
- Kernel: Linux 4.14.190-perf+

**Layer 3 — Management and Enforcement**
- **MDM agent: NOT INSTALLED (CRITICAL GAP)**
- **VPN client: NOT INSTALLED (CRITICAL GAP)**
- **Mobile Threat Defense (MTD): NOT INSTALLED (CRITICAL GAP)**
- **Data Loss Prevention (DLP): NOT INSTALLED (CRITICAL GAP)**
- Android Enterprise Work Profile: Supported but NOT configured

**Layer 4 — Application Security**
- 365 total packages / 68 user-installed — **NOT vetted/whitelisted**
- Contains flagged apps: Tor Browser, free consumer VPN, DiskDigger
- No managed open-in policy configured
- No certificate-based app authentication

**Layer 5 — Data Security**
- FBE encryption (AES-256-CTS) — **not FIPS 140-3 validated**
- No Federal VPN for transit encryption — **CRITICAL GAP**
- No data classification or labeling system deployed
- Storage 93% utilized (8.5 GB free of 128 GB)

### 5.2 Architecture Diagram

*See SSP Attachment: Network Architecture Diagram (Document 6)*

---

## 6. DATA FLOW

### 6.1 Data Flow Description

#### Flow 1: Federal Data Download
```
Federal Data Source → [TLS 1.3 over VPN] → Cellular/Wi-Fi → Mobile Device → Encrypted Storage
```

#### Flow 2: Data Processing
```
Encrypted Storage → [Decrypted in TEE] → Federal Application → [Processed Output] → Encrypted Storage
```

#### Flow 3: Data Transfer to Connected Devices
```
Encrypted Storage → Federal App → [Encrypted Channel] → Bluetooth/USB/Wi-Fi Direct → Connected Peripheral
```
> **NOTE:** NFC transfer is NOT available on vivo V2025 (no NFC hardware). All transfers use BT, USB, or Wi-Fi Direct.

#### Flow 4: Audit Log Flow
```
All Operations → Audit Agent → Local Encrypted Log → [TLS 1.3] → Central SIEM
```

#### Flow 5: MDM Management Flow
```
MDM Server → [TLS 1.3] → MDM Agent on Device → Policy Enforcement
```

*See SSP Attachment: Data Flow Diagrams (Document 7)*

---

## 7. PORTS, PROTOCOLS, AND SERVICES

*Detailed in SSP Attachment: Ports, Protocols & Services Workbook (Document 8)*

Summary:

| Port/Range | Protocol | Service | Direction | Encrypted | Justification |
|------------|----------|---------|-----------|-----------|---------------|
| 443 | TCP/TLS 1.3 | HTTPS (Federal data download) | Outbound | Yes | Primary data retrieval |
| 443 | TCP/TLS 1.3 | HTTPS (MDM communication) | Bidirectional | Yes | Device management |
| 500, 4500 | UDP | IKEv2/IPsec VPN | Outbound | Yes | VPN tunnel establishment |
| 8443 | TCP/TLS 1.3 | HTTPS (Application API) | Outbound | Yes | App-specific data access |
| 514/6514 | TCP/TLS | Syslog (Audit log forwarding) | Outbound | Yes | SIEM integration |
| N/A | Bluetooth L2CAP/RFCOMM | Bluetooth data transfer | Bidirectional | Yes (AES-CCM) | Peripheral connectivity |
| N/A | USB MTP/PTP | USB data transfer | Bidirectional | Yes (app-layer) | Peripheral connectivity |
| N/A | Wi-Fi Direct | P2P data transfer | Bidirectional | Yes (WPA3) | Peripheral connectivity |
| ~~N/A~~ | ~~NFC NDEF/APDU~~ | **NFC NOT AVAILABLE on vivo V2025** | N/A | N/A | PIV/CAC auth requires USB reader or BLE alternative |
| 53 | UDP/TCP | DNS (encrypted: DoH/DoT) | Outbound | Yes | Name resolution |
| 123 | UDP | NTP (authenticated) | Outbound | N/A (integrity) | Time synchronization |

---

## 8. SYSTEM INTERCONNECTIONS

| # | External System | Organization | ISA/MOU | Connection Type | Direction | Data Transferred | Security |
|---|----------------|-------------|---------|----------------|-----------|-----------------|----------|
| 1 | Federal Data Source | [Agency] | ISA-001 | HTTPS/TLS 1.3 over VPN | Inbound to MDIS | HIGH Federal data | Mutual TLS, x.509 certs |
| 2 | MDM Infrastructure | [MDM Provider] | ISA-002 | HTTPS/TLS 1.3 | Bidirectional | Policy, config, status | Certificate auth |
| 3 | SIEM/Log Aggregator | [SOC Provider] | ISA-003 | Syslog/TLS | Outbound from MDIS | Audit logs | TLS 1.3, mutual auth |
| 4 | OCSP/CRL Responder | [CA Provider] | ISA-004 | HTTP/HTTPS | Outbound from MDIS | Certificate status | Signed responses |
| 5 | Connected Peripheral 1 | [Internal] | MOU-001 | Bluetooth Classic/BLE | Outbound from MDIS | Processed Federal data | BLE Secure Connections |
| 6 | Connected Peripheral 2 | [Internal] | MOU-002 | USB-C | Outbound from MDIS | Processed Federal data | App-layer encryption |
| 7 | Connected Peripheral 3 | [Internal] | MOU-003 | Wi-Fi Direct | Outbound from MDIS | Processed Federal data | WPA3 + app encryption |

---

## 9. APPLICABLE LAWS AND REGULATIONS

*Detailed in SSP Attachment: Laws & Regulations Applicability (Document 12)*

Key applicable laws, regulations, and standards:

| # | Law/Regulation/Standard | Applicability |
|---|------------------------|---------------|
| 1 | FISMA 2014 | Federal information security requirements |
| 2 | FIPS 199 | Security categorization |
| 3 | FIPS 200 | Minimum security requirements |
| 4 | FIPS 140-3 | Cryptographic module validation |
| 5 | NIST SP 800-53 Rev 5 | Security and privacy controls |
| 6 | NIST SP 800-124 Rev 2 | Mobile device security |
| 7 | NIST SP 800-63-3 | Digital identity guidelines |
| 8 | FedRAMP Authorization Act (P.L. 117-263 §5921) | FedRAMP program requirements |
| 9 | OMB Circular A-130 | Managing information as a strategic resource |
| 10 | Executive Order 14028 | Improving the Nation's Cybersecurity |
| 11 | Privacy Act of 1974 | Privacy protection (if PII processed) |
| 12 | E-Government Act of 2002 | Electronic government requirements |

---

## 10. SECURITY CONTROL IMPLEMENTATION

### Implementation Legend

| Status | Code | Description |
|--------|------|-------------|
| Fully Implemented | FI | Control is completely in place and effective |
| Partially Implemented | PI | Control is in place but not fully effective |
| Planned | PL | Control is planned but not yet implemented |
| Alternative | AL | Alternative implementation provides equivalent protection |
| Not Applicable | NA | Control is not applicable to this system |

---

### AC — ACCESS CONTROL

#### AC-1: Access Control Policy and Procedures

| Field | Value |
|-------|-------|
| **Status** | Fully Implemented (FI) |
| **Origination** | System Owner |
| **Responsible Role** | ISSO |

**Implementation:**

The MDIS maintains a comprehensive Access Control Policy that defines:

- Access control requirements specific to the mobile device and connected peripherals
- Role-based access for device operator, MDM administrator, and incident responders
- Requirements for multi-factor authentication at all access points
- Access restrictions for connected peripheral devices
- Policy review frequency: at least annually or upon significant change

The Access Control Procedures document provides step-by-step guidance for:
- Device enrollment and user provisioning
- Application access authorization
- Peripheral device pairing authorization
- Access revocation and device de-provisioning
- Emergency access procedures

#### AC-2: Account Management

| Field | Value |
|-------|-------|
| **Status** | Fully Implemented (FI) |
| **Origination** | System Owner / MDM |
| **Responsible Role** | ISSO / MDM Administrator |

**Implementation:**

a. The MDIS identifies and defines the following account types:
- **Device Owner Account**: Primary user account with full device access (limited to 1)
- **Work Profile Account**: Containerized Federal data access account
- **MDM Service Account**: Automated management account
- **Application Accounts**: Per-application identities for Federal data access

b. Account managers: System Owner (device-level), MDM Administrator (policy-level)

c. Conditions for group/role membership: Personnel must have valid Federal authorization, completed security training, and signed Rules of Behavior

d. Authorized users with access and privileges are documented in the Integrated Inventory Workbook

e. Account establishment requires:
- Approval from Authorizing Official or designee
- Completed IAL3 identity proofing
- Signed Rules of Behavior
- Completed security awareness training
- Valid PIV/CAC credential

f. Accounts are created, enabled, modified, disabled, and removed in accordance with the Access Control Policy

g. Accounts are monitored via MDM telemetry and audit logging

h. Account managers are notified when:
- Accounts are no longer needed
- Users are terminated or transferred
- System usage or access changes

i. Authorization for access requires valid need-to-know and mission justification

j. Account reviews conducted every 30 days (HIGH baseline requirement)

k. The MDM enforces shared/group account prohibition — no shared device accounts are permitted

#### AC-3: Access Enforcement

| Field | Value |
|-------|-------|
| **Status** | Fully Implemented (FI) |
| **Origination** | OS / MDM / Applications |
| **Responsible Role** | Automatic (system-enforced) |

**Implementation:**

The MDIS enforces approved authorizations through multiple layers:

1. **Device Level**: OS-enforced user authentication (biometric + PIN) before any access
2. **Container Level**: Work profile requires separate authentication to access Federal data
3. **Application Level**: Each Federal application requires individual authentication with Federal credentials
4. **Data Level**: File-level encryption ensures data is inaccessible without proper credentials
5. **Transfer Level**: Peripheral data transfers require explicit authorization and authenticated channel

Access enforcement is mandatory and non-bypassable through:
- SELinux / iOS Sandbox mandatory access control
- MDM-enforced restrictions (no jailbreak/root, enforced encryption)
- Application-level RBAC within Federal apps

#### AC-4: Information Flow Enforcement

| Field | Value |
|-------|-------|
| **Status** | Fully Implemented (FI) |
| **Origination** | OS / MDM / DLP |
| **Responsible Role** | ISSO / System-enforced |

**Implementation:**

The MDIS enforces information flow control policies:

1. **Ingress Control**: Federal data can only be downloaded from authorized Federal sources via authenticated, encrypted channels (mutual TLS over VPN)

2. **Internal Flow Control**:
   - Federal data is confined to the work profile/container
   - Copy/paste between work and personal profiles is blocked
   - Screen capture is disabled for Federal applications
   - Managed open-in restricts which applications can access Federal data

3. **Egress Control**:
   - Data can only be transferred to inventoried, authorized peripheral devices
   - DLP agent monitors and blocks unauthorized data transfers
   - Bluetooth, USB, and Wi-Fi Direct transfers require approval
   - No transfer to unapproved cloud storage or personal applications

4. **Peripheral Transfer Flow**:
   - Connected device must be on the authorized device inventory
   - Transfer channel must be encrypted
   - Transfer is logged with source, destination, data classification, and timestamp

#### AC-6: Least Privilege

| Field | Value |
|-------|-------|
| **Status** | Fully Implemented (FI) |

**Implementation:**

The MDIS enforces least privilege at all levels:
- Device operator has user-level privileges; administrative functions are restricted
- Applications only have permissions necessary for their Federal data processing function
- MDM agent operates with minimum necessary system permissions
- Connected peripherals are granted receive-only access to specific data sets
- No application can access another application's sandbox without explicit managed authorization
- Developer mode / USB debugging is disabled and enforced by MDM

#### AC-7: Unsuccessful Logon Attempts

| Field | Value |
|-------|-------|
| **Status** | Fully Implemented (FI) |

**Implementation:**

- Maximum consecutive invalid device unlock attempts: **3** (HIGH baseline)
- After 3 failed attempts: device locks for 30 minutes
- After 10 cumulative failed attempts: device is automatically wiped (remote wipe triggered)
- Failed application authentication attempts: locked after 3 attempts; requires MDM administrator reset
- All failed authentication attempts are logged and forwarded to SIEM

#### AC-8: System Use Notification

**Implementation:**

Upon device unlock and prior to application access, the following banner is displayed:

> **WARNING**: This is a U.S. Government information system. This system is provided for authorized Federal use only. By accessing and using this system, you agree that your use may be monitored, recorded, and audited. Unauthorized use of this system is prohibited and subject to criminal and civil penalties. Use of this system indicates consent to monitoring and recording.

The banner requires explicit acknowledgment (tap "I Agree") before proceeding.

#### AC-11: Device Lock

**Implementation:**

- Automatic device lock after **15 minutes** of inactivity (enforced by MDM)
- User can manually lock at any time (power button)
- Re-authentication requires full MFA (biometric + PIN)
- Lock screen displays no Federal data or sensitive notifications
- Emergency call function remains available per regulatory requirements

#### AC-17: Remote Access

**Implementation:**

- All remote access to Federal data is through approved VPN (IPsec/IKEv2 or TLS 1.3)
- VPN is always-on when the device has network connectivity
- Split tunneling is disabled — all traffic routes through VPN
- Remote access requires MFA (PIV-derived credential + biometric)
- MDM administrator remote access is through FedRAMP-authorized MDM console
- Remote wipe/lock is available to authorized personnel via MDM

#### AC-19: Access Control for Mobile Devices

| Field | Value |
|-------|-------|
| **Status** | Fully Implemented (FI) |
| **FedRAMP Criticality** | Key mobile control |

**Implementation:**

a. The organization establishes configuration requirements, connection requirements, and implementation guidance for the MDIS:

- **Configuration Requirements**:
  - Device must be enrolled in approved MDM
  - OS must be current (within 30 days of latest security patch)
  - Full-disk encryption enabled (FIPS 140-3)
  - Biometric + PIN authentication required
  - Remote wipe enabled
  - Camera/microphone can be remotely disabled
  - Developer mode disabled
  - Jailbreak/root detection active

- **Connection Requirements**:
  - VPN required for all network access
  - Only authorized peripherals may be connected
  - Bluetooth pairing restricted to approved devices
  - USB restricted to approved peripherals (no USB mass storage to unapproved devices)
  - Wi-Fi auto-connect disabled; only approved networks

- **Implementation Guidance**:
  - Device must be within 10 feet of authorized user at all times
  - Device must be stored securely when not in use
  - Loss or theft must be reported within 1 hour
  - Device must be surrendered for inspection upon request

b. The organization authorizes connection of the mobile device to organizational systems with documented approval.

#### AC-20: Use of External Systems

**Implementation:**

The MDIS restricts connections to external systems:
- Only Federal data sources with valid ATO may be connected
- Connected peripherals must be on the approved inventory
- No connection to personal cloud services, social media, or unapproved external systems
- USB connections to unapproved computers are blocked by MDM policy

---

### AT — AWARENESS AND TRAINING

#### AT-1: Awareness and Training Policy and Procedures

**Implementation:**

Security awareness and training policy requires:
- All users complete initial security awareness training before device provisioning
- Annual refresher training on mobile device security
- Role-based training for MDM administrators and incident responders
- Training records maintained for a minimum of 5 years
- Training covers: secure device handling, threat recognition, incident reporting, social engineering, physical security of mobile devices

#### AT-2: Literacy Training and Awareness

**Implementation:**

Security literacy training addresses:
- Recognizing and reporting phishing on mobile devices
- Physical security of the mobile device
- Social engineering attacks targeting mobile users
- Reporting procedures for lost/stolen devices
- Approved vs. unapproved data handling practices
- Risks of public Wi-Fi and charging stations (juice jacking)
- Proper data transfer procedures for connected peripherals

#### AT-3: Role-Based Training

**Implementation:**

| Role | Training Content | Frequency |
|------|-----------------|-----------|
| Device Operator | Mobile security, Federal data handling, incident reporting | Before access + annually |
| MDM Administrator | MDM configuration, policy enforcement, incident response | Before access + annually |
| Incident Responder | Remote wipe procedures, forensics, evidence preservation | Before access + semi-annually |
| Connected Device Operator | Secure receipt/handling of transferred Federal data | Before access + annually |

---

### AU — AUDIT AND ACCOUNTABILITY

#### AU-1: Audit and Accountability Policy and Procedures

**Implementation:**

Audit policy requires comprehensive logging of all security-relevant events on the MDIS, including:
- Authentication events (success/failure)
- Data access, modification, and deletion events
- Data transfer events to connected peripherals
- System configuration changes
- Security agent events (MDM, AV, VPN, DLP)
- Application installation/removal events
- Peripheral connection/disconnection events

#### AU-2: Event Logging

**Implementation:**

The following events are logged:

| Event Category | Events Logged |
|---------------|--------------|
| Authentication | Successful/failed login, MFA events, biometric events, lockout events |
| Authorization | Access granted/denied, privilege escalation attempts |
| Data Operations | File create, read, modify, delete, copy, move of Federal data |
| Data Transfer | All transfers to connected peripherals (timestamp, source, destination, classification, size) |
| System Events | Boot, shutdown, OS updates, configuration changes |
| Network | VPN connect/disconnect, Wi-Fi association, Bluetooth pairing |
| Security | Malware detection, DLP alerts, jailbreak detection, policy violations |
| MDM | Policy push, compliance check, remote commands |
| Application | App install, uninstall, update, crash, permissions changes |

#### AU-3: Content of Audit Records

**Implementation:**

Each audit record contains:
- **What**: Type of event
- **When**: Date and time (UTC, from authenticated NTP source)
- **Where**: System component (device, application, peripheral)
- **Source**: Which process/application generated the event
- **Outcome**: Success or failure
- **Who**: User identity associated with the event
- **Additional**: Addresses (IP/MAC/Bluetooth), data classification, file identifiers

#### AU-6: Audit Record Review, Analysis, and Reporting

**Implementation:**

- Automated real-time analysis via SIEM correlation rules
- Automated alerts for critical events (failed auth, malware, data exfiltration attempts)
- Weekly manual review of audit summaries by ISSO
- Monthly comprehensive audit report to Authorizing Official
- Quarterly audit analysis as part of Continuous Monitoring

#### AU-9: Protection of Audit Information

**Implementation:**

- Audit logs are encrypted on device (AES-256)
- Audit logs are write-protected (append-only on device)
- Logs are forwarded to central SIEM in near-real-time via TLS
- Device operator cannot modify or delete audit logs
- Backup copies maintained on SIEM for minimum 1 year (HIGH requirement)

---

### CA — SECURITY ASSESSMENT AND AUTHORIZATION

#### CA-1: Security Assessment and Authorization Policy

**Implementation:**

The organization maintains a Security Assessment and Authorization Policy that:
- Defines the FedRAMP authorization process for the MDIS
- Establishes requirements for independent 3PAO assessment
- Requires annual reassessment of at least one-third of controls
- Mandates continuous monitoring per the Continuous Monitoring Strategy

#### CA-2: Control Assessments

**Implementation:**

- Initial full assessment of all HIGH baseline controls by accredited 3PAO
- Annual assessment of subset (rotating one-third of controls annually)
- Assessment results documented in Security Assessment Report (SAR)
- All findings tracked in POA&M

#### CA-5: Plan of Action and Milestones

**Implementation:**

- POA&M is maintained as a living document
- Updated monthly at minimum
- All assessment findings, vulnerability scan results, and incidents tracked
- HIGH findings must be remediated within 30 days
- MODERATE findings within 90 days
- LOW findings within 180 days
- POA&M reviewed by AO quarterly

#### CA-9: Internal System Connections

**Implementation:**

All connections between the mobile device and connected peripherals are documented, authorized, and monitored:
- Each peripheral requires written authorization before first connection
- Connection parameters (type, encryption, data sensitivity) documented
- Connections reviewed quarterly for continued authorization
- Unauthorized connections are automatically blocked by MDM/DLP

---

### CM — CONFIGURATION MANAGEMENT

#### CM-1: Configuration Management Policy and Procedures

**Implementation:**

Configuration Management Policy establishes:
- Baseline configurations for the mobile device, OS, and applications
- Change control process for any configuration modification
- Configuration monitoring and enforcement via MDM
- Configuration audit requirements

#### CM-2: Baseline Configuration

**Implementation:**

Baseline configurations are maintained for:

| Component | Baseline Source | Review Frequency |
|-----------|----------------|-----------------|
| Mobile OS | DISA STIG for Android 13 | Monthly |
| Device Settings | MDM Configuration Profile (TO BE DEPLOYED) | Continuous enforcement |
| Applications | Application whitelist + version registry (TO BE ESTABLISHED) | Weekly |
| Network Settings | VPN profile (TO BE DEPLOYED), Wi-Fi known list | Monthly |
| Security Settings | CIS Benchmark Level 2 for Android 13 | Monthly |

The MDM continuously monitors and enforces baseline compliance. Deviations trigger automated alerts and remediation actions.

#### CM-6: Configuration Settings

**Implementation:**

Configuration settings enforced by MDM:
- Encryption: Enabled (AES-256, FIPS 140-3)
- Screen lock: 15-minute maximum inactivity
- Password: Complex (minimum 8 characters, alphanumeric + special)
- Biometric: Required as primary authentication factor
- Camera: Controlled (disabled in restricted areas via geofencing)
- Bluetooth: Restricted to approved devices only
- USB: Restricted (no mass storage with unapproved devices)
- Developer Mode: Disabled
- Location Services: Enabled (for device tracking by authorized personnel)
- Auto-Update: Enabled with MDM-controlled deployment

#### CM-7: Least Functionality

**Implementation:**

- Only whitelisted applications may be installed
- Non-essential system services are disabled
- Unused communication interfaces are disabled (e.g., IR blaster)
- Application permissions restricted to minimum necessary
- No sideloading of applications permitted
- Browser access restricted to approved Federal sites via proxy

#### CM-8: System Component Inventory

*See SSP Attachment: Integrated Inventory Workbook (Document 9)*

---

### CP — CONTINGENCY PLANNING

#### CP-1: Contingency Planning Policy and Procedures

**Implementation:**

Contingency Planning Policy addresses:
- Backup and recovery of Federal data on the mobile device
- Device replacement procedures
- Procedures for lost/stolen device scenarios
- Communication during contingency situations
- Recovery Time Objective (RTO): 4 hours
- Recovery Point Objective (RPO): 1 hour

#### CP-2: Contingency Plan

*See Information System Contingency Plan (Document 16)*

#### CP-9: System Backup

**Implementation:**

- Federal data is backed up to FedRAMP-authorized cloud storage via encrypted channel
- Backup frequency: Daily (minimum) or upon significant data change
- Backups are encrypted with FIPS 140-3 validated algorithms
- Backup integrity verified weekly
- Backup restoration tested quarterly
- Connected peripheral data is not backed up on the mobile device (peripherals maintain own backups)

#### CP-10: System Recovery and Reconstitution

**Implementation:**

Recovery procedures:
1. **Device Loss/Theft**: Remote wipe initiated immediately; replacement device provisioned via MDM within 4 hours
2. **Device Failure**: Replace device; restore configuration from MDM + data from encrypted backup
3. **OS Corruption**: MDM-initiated factory reset + reconfiguration
4. **Application Failure**: Uninstall/reinstall from managed app store; restore app data from backup

---

### IA — IDENTIFICATION AND AUTHENTICATION

#### IA-1: Identification and Authentication Policy and Procedures

**Implementation:**

IA Policy requires:
- All users must be uniquely identified before access
- Multi-factor authentication required for all access
- PIV/CAC-based authentication for Federal system access
- Re-authentication after 15-minute inactivity
- Authentication events logged and monitored

#### IA-2: Identification and Authentication (Organizational Users)

**Implementation:**

All organizational users are uniquely identified and authenticated:
- **Device Unlock**: Biometric (fingerprint/face) + PIN/passphrase
- **Federal App Access**: PIV-derived credential (from device SE) + biometric
- **Federal Data Source Access**: Mutual TLS with x.509 certificate + MFA
- **MDM Authentication**: PIV/CAC + PIN (for administrators)

#### IA-2(1): Multi-Factor Authentication to Privileged Accounts

**Implementation:**

Privileged access (MDM administrator, device owner performing admin functions) requires:
- Hardware-based authenticator (PIV/CAC via **USB reader or BLE** — NFC NOT available on vivo V2025; derived credential in UICC SE)
- Biometric factor (fingerprint or face)
- Knowledge factor (PIN/passphrase)
- All three factors required; no single-factor fallback

#### IA-2(2): Multi-Factor Authentication to Non-Privileged Accounts

**Implementation:**

Non-privileged access (application user accessing Federal data) requires:
- At minimum two factors: biometric + PIN, or PIV-derived credential + biometric
- Reauthentication every 15 minutes of inactivity

#### IA-5: Authenticator Management

**Implementation:**

| Authenticator Type | Management |
|-------------------|-----------|
| PIN/Passphrase | Minimum 8 characters; complexity enforced; changed every 60 days; no reuse of last 24 |
| Biometric | Enrolled during device provisioning by authorized personnel; re-enrollment requires in-person verification |
| PIV/CAC Certificate | Issued by Federal PKI; managed per FIPS 201-3; validity checked via OCSP at each use |
| Derived PIV Credential | Provisioned per NIST SP 800-157; stored in device SE; bound to physical PIV |
| Device Credential | Machine certificate issued by organizational CA; rotated annually |

---

### IR — INCIDENT RESPONSE

#### IR-1: Incident Response Policy and Procedures

**Implementation:**

IR Policy defines:
- Incident categories relevant to mobile device (loss, theft, malware, data breach, unauthorized access)
- Reporting timelines (1 hour for HIGH-impact incidents per US-CERT)
- Response procedures for each incident type
- Coordination with Federal SOC and FedRAMP

*See Incident Response Plan (Document 15)*

#### IR-4: Incident Handling

**Implementation:**

Mobile-specific incident handling procedures:

| Incident Type | Immediate Action | Timeline |
|--------------|-----------------|----------|
| Device Lost/Stolen | Remote wipe + lock; report to ISSO + SOC | Within 1 hour |
| Malware Detected | Quarantine device; disconnect from network; forensic analysis | Within 1 hour |
| Unauthorized Access | Lock account; review audit logs; assess data exposure | Within 1 hour |
| Data Exfiltration | Disconnect all peripherals; preserve evidence; notify AO | Within 1 hour |
| Jailbreak/Root Detected | Immediate remote wipe; revoke all certificates | Immediate (automated) |
| Unauthorized Peripheral | Block connection; alert ISSO; investigate | Automated blocking + 1-hour reporting |

#### IR-6: Incident Reporting

**Implementation:**

- All incidents reported to ISSO within 1 hour
- US-CERT notification within 1 hour for confirmed incidents
- FedRAMP PMO notification per FedRAMP Incident Communications Procedures
- Sponsoring agency notification within 24 hours
- Incident report completed within 72 hours

---

### MA — MAINTENANCE

#### MA-1: Maintenance Policy and Procedures

**Implementation:**

- All maintenance (OS updates, app updates, configuration changes) performed through MDM
- No physical maintenance by unauthorized personnel
- Hardware maintenance only at authorized repair facilities (data must be wiped before any hardware service)
- Maintenance windows scheduled and pre-approved

#### MA-4: Nonlocal Maintenance

**Implementation:**

All remote maintenance via MDM:
- MDM administrators authenticate with MFA
- All remote maintenance sessions logged
- Remote maintenance limited to approved actions
- No remote root/administrative shell access to the device

---

### MP — MEDIA PROTECTION

#### MP-1: Media Protection Policy and Procedures

**Implementation:**

Media protection covers:
- Internal device storage (Federal data)
- Any removable media (prohibited unless explicitly authorized)
- Data transferred to connected peripherals (treated as media transport)
- Device disposal/sanitization requirements

#### MP-2: Media Access

**Implementation:**

- Access to Federal data on device requires MFA
- Physical access to device requires user presence (biometric)
- No removable media (SD cards, USB drives) unless specifically authorized and encrypted
- Connected peripherals only receive data through approved encrypted channels

#### MP-4: Media Storage

**Implementation:**

- All Federal data stored on device is encrypted (AES-256, FIPS 140-3)
- Data is stored within the secure work profile/container
- No Federal data stored on removable media without explicit authorization and FIPS 140-3 encryption
- Data classification labels maintained in metadata

#### MP-5: Media Transport

**Implementation:**

This is a critical control for the MDIS due to data transfer to connected peripherals:

- **Physical Transport**: Device must be in user's physical possession or in a locked, secure container
- **Digital Transfer to Peripherals**: All transfers encrypted; authenticated channel required; transfer logged
- **Bluetooth Transfer**: Encrypted using BLE Secure Connections (AES-CCM); mutual device authentication
- **USB Transfer**: Encrypted at application layer; device authentication required
- **Wi-Fi Direct Transfer**: WPA2/WPA3 encryption + application-layer encryption
- **~~NFC Transfer~~**: **NOT AVAILABLE — vivo V2025 has no NFC hardware**
- **Tracking**: All transfers include: timestamp, source device, destination device, data classification, hash of data, transfer protocol, operator identity

#### MP-6: Media Sanitization

**Implementation:**

| Scenario | Sanitization Method | Standard |
|----------|-------------------|----------|
| Device decommission | Cryptographic erase + factory reset + physical destruction (for HIGH) | NIST SP 800-88 Rev 1 — Purge |
| Device reassignment | Cryptographic erase + factory reset + MDM re-enrollment | NIST SP 800-88 Rev 1 — Purge |
| Remote wipe (loss/theft) | Remote cryptographic erase via MDM | Full device wipe |
| Application removal | Application data wipe + certificate revocation | App-specific sanitization |
| Before maintenance | Cryptographic erase of Federal data + factory reset | NIST SP 800-88 Rev 1 — Purge |

---

### PE — PHYSICAL AND ENVIRONMENTAL PROTECTION

#### PE-1: Physical and Environmental Protection Policy

**Implementation:**

Given the mobile nature of the MDIS, physical protection relies on:
- User responsibility for device physical security
- Device must be on user's person or in locked secure storage
- Device tracking enabled (GPS + find-my-device)
- Remote wipe capability as compensating control for inadequate physical security
- Users trained on physical security of mobile devices
- Geofencing alerts if device leaves authorized areas

#### PE-3: Physical Access Control (Mobile Adaptation)

**Implementation:**

- Biometric + PIN required for device unlock (physical possession alone is insufficient)
- Auto-lock after 15 minutes of inactivity
- Tamper detection and response (monitored by MTD agent)
- Secure boot chain prevents physical tampering with firmware
- USB port locked to authorized connections only via MDM

---

### PL — PLANNING

#### PL-1: Planning Policy and Procedures

**Implementation:**

Security planning policy ensures:
- This SSP is the primary planning document
- SSP reviewed and updated at least annually or upon significant change
- All changes to the system go through change control
- Planning incorporates risk assessment findings

#### PL-2: System Security and Privacy Plans

**Implementation:**

This document (SSP) serves as the comprehensive security plan for the MDIS, addressing all FedRAMP HIGH baseline controls and their implementation on the mobile device platform.

---

### PS — PERSONNEL SECURITY

#### PS-1: Personnel Security Policy and Procedures

**Implementation:**

- All personnel with access to the MDIS undergo background investigation commensurate with HIGH system (Tier 4 / Top Secret equivalent for HIGH systems)
- Personnel screening completed before granting device/system access
- Access terminated immediately upon personnel separation

#### PS-3: Personnel Screening

**Implementation:**

| Role | Screening Level | Rescreening Frequency |
|------|----------------|---------------------|
| Device Operator | Tier 4 (BI/SBI) | Every 5 years |
| MDM Administrator | Tier 4 (BI/SBI) | Every 5 years |
| Incident Responder | Tier 4 (BI/SBI) | Every 5 years |
| Connected Device Operator | Tier 4 (BI/SBI) | Every 5 years |

#### PS-4: Personnel Termination

**Implementation:**

Upon personnel separation:
1. Immediately disable all accounts (within 4 hours)
2. Remote wipe device
3. Revoke all certificates and credentials
4. Revoke PIV/CAC
5. Collect any physical tokens/smart cards
6. Review audit logs for 90 days prior to termination
7. Update access control records

---

### RA — RISK ASSESSMENT

#### RA-1: Risk Assessment Policy and Procedures

**Implementation:**

- Risk assessments conducted annually and upon significant system changes
- Mobile-specific threats assessed per NIST SP 800-124 Rev 2
- Supply chain risks assessed per NIST SP 800-161 Rev 1
- Risk assessment results inform POA&M and control implementation priorities

#### RA-3: Risk Assessment

**Implementation:**

- Methodology: NIST SP 800-30 Rev 1 (Guide for Conducting Risk Assessments)
- Threat sources: Nation-state actors, cybercriminals, insider threats, physical threats, environmental threats
- Mobile-specific threats: malware, app vulnerabilities, network interception, physical theft, baseband attacks, side-channel attacks, peripheral compromise
- Risk register maintained and updated quarterly
- Risk assessment results shared with AO for authorization decision

#### RA-5: Vulnerability Monitoring and Scanning

**Implementation:**

| Scan Type | Tool | Frequency | Standard |
|-----------|------|-----------|----------|
| OS Vulnerability Scan | MTD agent + MDM compliance | Daily | DISA STIG |
| Application Vulnerability Scan | App vetting service + MTD | Before deployment + weekly | OWASP MASVS |
| Network Vulnerability Scan | VPN endpoint scanner | Monthly | NIST SP 800-115 |
| Configuration Compliance | MDM compliance engine | Continuous | CIS Benchmark |
| Malware Scan | MTD agent | Continuous (real-time) | Vendor signatures + ML |

All HIGH vulnerabilities remediated within 30 days; MODERATE within 90 days; LOW within 180 days.

---

### SA — SYSTEM AND SERVICES ACQUISITION

#### SA-1: System and Services Acquisition Policy

**Implementation:**

SA Policy ensures:
- All system components (hardware, software) acquired in accordance with organizational procurement policies
- Security requirements specified in all acquisitions
- Vendor security assessed before procurement
- Supply chain risk assessment conducted for all components

#### SA-4: Acquisition Process

**Implementation:**

Security requirements in acquisitions:
- Mobile device must support FIPS 140-3 validated encryption
- OS must be vendor-supported with regular security updates
- MDM solution must be FedRAMP authorized
- All applications must undergo security vetting (OWASP MASVS)
- Connected peripherals must support encrypted communications

#### SA-9: External System Services

**Implementation:**

External services used by MDIS:
| Service | Provider | FedRAMP Status | Security Requirements |
|---------|----------|---------------|---------------------|
| MDM | [Provider] | FedRAMP Authorized | Documented in ISA |
| SIEM | [Provider] | FedRAMP Authorized | Documented in ISA |
| Certificate Authority | Federal PKI | Federal PKI certified | FIPS 201-3 compliant |
| App Store | Google Play (vivo managed) | Managed app distribution | Apps vetted before deployment |

---

### SC — SYSTEM AND COMMUNICATIONS PROTECTION

#### SC-1: System and Communications Protection Policy

**Implementation:**

SC Policy covers:
- Encryption requirements for data at rest and in transit
- Network protection requirements (VPN, firewall)
- Communication channel security for all device interfaces
- Peripheral transfer encryption requirements

#### SC-7: Boundary Protection

**Implementation:**

The MDIS implements boundary protection through:

1. **Network Boundary**: 
   - Always-on VPN provides encrypted tunnel to Federal infrastructure
   - On-device firewall blocks unauthorized inbound connections
   - DNS filtering (DoH/DoT) blocks known malicious domains

2. **Application Boundary**:
   - Work profile container isolates Federal data from personal data
   - Application sandboxing prevents unauthorized inter-app communication
   - Managed open-in restricts Federal data to approved applications

3. **Peripheral Boundary**:
   - Only authorized devices may connect (MAC/device certificate whitelist)
   - All peripheral connections monitored and logged
   - DLP prevents unauthorized data transfer

#### SC-8: Transmission Confidentiality and Integrity

**Implementation:**

| Channel | Confidentiality Mechanism | Integrity Mechanism |
|---------|--------------------------|-------------------|
| Cellular/Wi-Fi (to Federal source) | TLS 1.3 / IPsec (AES-256-GCM) | TLS 1.3 / IPsec (SHA-384) |
| Bluetooth (to peripherals) | AES-CCM (BLE Secure Connections) | AES-CCM integrity |
| USB (to peripherals) | Application-layer AES-256-GCM | HMAC-SHA-256 |
| Wi-Fi Direct (to peripherals) | WPA3 (AES-256-GCM) | WPA3 integrity |
| ~~NFC (authentication/transfer)~~ | **N/A — NO NFC on vivo V2025** | N/A | N/A |
| Syslog (to SIEM) | TLS 1.3 | TLS 1.3 integrity |

All cryptographic mechanisms use FIPS 140-3 validated modules.

#### SC-12: Cryptographic Key Establishment and Management

**Implementation:**

| Key Type | Generation | Storage | Rotation | Destruction |
|----------|-----------|---------|----------|-------------|
| Device encryption key | Hardware RNG in SE | Secure Element | Annual | Cryptographic erase |
| PIV/derived credential keys | PIV issuance process | Secure Element | Per PIV lifecycle | Certificate revocation + secure delete |
| TLS session keys | ECDHE key exchange | Memory (ephemeral) | Per session | Automatic (session end) |
| Bluetooth pairing keys | BLE Secure Connections | OS keystore (TEE-backed) | Per pairing cycle | On device wipe or unpair |
| App-level encryption keys | PBKDF2 + hardware RNG | TEE | Annual | On app removal or device wipe |

#### SC-13: Cryptographic Protection

**Implementation:**

- All cryptographic operations use FIPS 140-3 validated modules
- FIPS mode enabled on the device
- Approved algorithms only: AES-256, SHA-384/512, ECDSA P-384, ECDHE, RSA-4096
- No deprecated algorithms permitted (no SHA-1, DES, 3DES, RC4, MD5)

#### SC-28: Protection of Information at Rest

**Implementation:**

- Full-disk encryption using AES-256 (FIPS 140-3 validated)
- Hardware-backed encryption keys (Secure Element)
- File-based encryption provides per-file key management
- Encryption is always on and cannot be disabled by user
- Federal data in work profile has additional container-level encryption

---

### SI — SYSTEM AND INFORMATION INTEGRITY

#### SI-1: System and Information Integrity Policy

**Implementation:**

SI Policy covers:
- Flaw remediation (patching) requirements
- Malware protection requirements
- System monitoring requirements
- Alerting and notification requirements
- Software and data integrity verification

#### SI-2: Flaw Remediation

**Implementation:**

| Patch Type | Timeline | Mechanism |
|-----------|----------|-----------|
| Critical OS security patch | Within 72 hours | MDM-managed OTA update |
| High OS security patch | Within 30 days | MDM-managed OTA update |
| Application security patch | Within 30 days | Managed app store update |
| Firmware update | Within 30 days | Manufacturer OTA (verified) |
| MDM agent update | Within 72 hours | MDM self-update |

#### SI-3: Malicious Code Protection

**Implementation:**

- Mobile Threat Defense (MTD) agent provides real-time malware protection
- Scanning includes: on-install, on-access, scheduled daily full scan
- MTD monitors: app behavior, network connections, OS integrity, configuration compliance
- Detection methods: signature-based, behavioral analysis, machine learning
- Malware response: quarantine, alert ISSO, assess exposure, remediate

#### SI-4: System Monitoring

**Implementation:**

Continuous monitoring targets:
- Network traffic analysis (via VPN endpoint and MTD)
- Application behavior monitoring (via MTD)
- Configuration compliance monitoring (via MDM)
- Jailbreak/root detection (via MDM + MTD)
- Unauthorized peripheral detection (via MDM)
- Data exfiltration attempts (via DLP)
- Anomalous authentication patterns (via SIEM correlation)

#### SI-7: Software, Firmware, and Information Integrity

**Implementation:**

- Secure boot chain verifies firmware and OS integrity at every boot
- Application signatures verified before installation and at runtime
- MDM verifies configuration integrity continuously
- Federal data integrity verified using cryptographic hashes
- Hash verification on data transferred to connected peripherals (source hash compared at destination)
- Any integrity failure results in device quarantine and ISSO notification

---

### SR — SUPPLY CHAIN RISK MANAGEMENT

#### SR-1: Supply Chain Risk Management Policy

**Implementation:**

SCRM Policy addresses:
- Mobile device manufacturer supply chain
- OS vendor security practices
- Application developer vetting
- Peripheral device manufacturer assessment
- MDM vendor supply chain

*See Supply Chain Risk Management Plan (Document 18)*

---

### PT — PII PROCESSING AND TRANSPARENCY

#### PT-1: Policy and Procedures

**Implementation:**

If the MDIS processes PII as part of Federal data:
- Privacy Impact Assessment conducted (Document 19)
- Data minimization principles applied
- PII encrypted at rest and in transit
- Access to PII logged and monitored
- PII retention limited to operational need
- Breach notification procedures in place per OMB M-17-12

---

## 11. SSP APPENDICES

The following documents are attached as SSP appendices:

| Appendix | Document | Reference |
|----------|----------|-----------|
| A | Authorization Boundary Diagram | Document 5 |
| B | Network Architecture Diagram | Document 6 |
| C | Data Flow Diagrams | Document 7 |
| D | Ports, Protocols & Services Workbook | Document 8 |
| E | Integrated Inventory Workbook | Document 9 |
| F | Separation of Duties Matrix | Document 10 |
| G | Control Implementation Summary (CIS) & CRM | Document 11 |
| H | Laws & Regulations Applicability | Document 12 |

---

## 12. SSP APPROVAL

| Role | Name | Signature | Date |
|------|------|-----------|------|
| **System Owner** | | | |
| **ISSO** | | | |
| **ISSM** | | | |
| **Authorizing Official** | | | |
| **CISO** | | | |

---

*End of Document 4 — System Security Plan (FedRAMP High Baseline)*
