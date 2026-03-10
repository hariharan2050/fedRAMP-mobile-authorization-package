# INTERCONNECTION SECURITY AGREEMENTS (ISA) / MEMORANDA OF UNDERSTANDING (MOU)

## FedRAMP Authorization Package — Document 27 of 28

| Field | Value |
|-------|-------|
| **Document Title** | Interconnection Security Agreements and Memoranda of Understanding |
| **Information System Name** | Mobile Device Information System (MDIS) |
| **System Identifier** | MDIS-HIGH-2026-001 |
| **Date** | March 10, 2026 |
| **Version** | 1.0 |
| **Reference** | NIST SP 800-47 Rev 1, NIST SP 800-53 Rev 5 CA-3, FedRAMP ISA Requirements |

---

## 1. PURPOSE

This document establishes the interconnection security agreements (ISAs) and memoranda of understanding (MOUs) between the MDIS and all external information systems with which it interconnects. Per CA-3 (Information Exchange), all system interconnections must be formally authorized, documented, and governed by ISAs or MOUs that define the security requirements for each interconnection.

---

## 2. INTERCONNECTION INVENTORY

| # | External System | Owner | Interconnection Type | Data Exchanged | Direction | Classification | ISA/MOU Status |
|---|----------------|-------|---------------------|---------------|-----------|---------------|---------------|
| 1 | Federal Data Source System(s) | [Agency Name] | **UNABLE** — No VPN client installed on vivo V2025 | Federal data (HIGH) | Bidirectional | **CRITICAL — No VPN** | ISA Cannot Be Established |
| 2 | MDM Cloud Management Plane | **NOT ENROLLED — No MDM** | N/A — No MDM agent installed | N/A — No management commands or policies | N/A | **CRITICAL — No MDM** | ISA Cannot Be Established |
| 3 | SIEM / Log Aggregation | **NOT CONFIGURED — No SIEM** | N/A — No log forwarding configured | N/A — No audit log export | N/A | **HIGH — No audit forwarding** | ISA Cannot Be Established |
| 4 | Federal PKI / Certificate Authority | [Federal PKI Provider] | Network (OCSP/CRL over TLS) — **No NFC hardware for PIV contactless** | Certificate validation requests | Bidirectional | **HIGH — No NFC/PIV reader** | MOU Required — PIV via USB reader only |
| 5 | Cloud Backup Service | [Backup Vendor] | Network (TLS 1.3) — **No VPN tunnel** | Device backup data (not enterprise-managed) | Outbound | HIGH | ISA Required — Currently unmanaged |
| 6 | Connected Peripherals (PAN) | Hariharan (Device Owner) | Bluetooth Classic / BLE / USB 2.0 Micro-USB (**No NFC, No Wi-Fi Direct**) | Data transfers — **unrestricted, no DLP** | Outbound | **HIGH — Unmanaged peripherals** | Not enforceable without MDM |
| 7 | Cellular Carrier Network | Airtel (SIM 1) / BSNL (SIM 2) — Dual SIM DSDS | Cellular (LTE only — no 5G) | **No VPN — traffic not tunnel-encrypted** | Bidirectional | **CRITICAL — No VPN overlay** | Service agreement only |
| 8 | OS Vendor Update Servers | Google / vivo (Android 13, Funtouch OS 13) | Network (TLS) — **No VPN, No MDM staging** | OS updates — **STALLED since Oct 2023 (29 months behind)** | Inbound | **CRITICAL — Patch gap** | Vendor terms only — No MDM controls |

---

## 3. ISA TEMPLATES

### ISA-001: Federal Data Source System

---

#### INTERCONNECTION SECURITY AGREEMENT

**Between:**
- **System A:** Mobile Device Information System (MDIS), MDIS-HIGH-2026-001
  - **Owner:** Hariharan, Device Owner — vivo V2025 (Serial: fc2014f4)
  - **AO:** [Authorizing Official — TBD]
  - **ISSO:** [ISSO — TBD]
  - **Authorization Level:** FedRAMP HIGH (DATO — Authorization Currently Denied)

- **System B:** [Federal Data Source System Name], [System ID]
  - **Owner:** [System B Owner Name, Organization]
  - **AO:** [System B Authorizing Official Name]
  - **ISSO:** [System B ISSO Name]
  - **Authorization Level:** [Authorization Level]

**Effective Date:** [Date]
**Expiration Date:** [Date + 3 years] (subject to annual review)
**Agreement Number:** ISA-MDIS-[###]-[YYYY]

---

##### 1. Purpose of Interconnection

Enable the MDIS mobile device to download Federal data from [Federal Data Source System] for processing on the mobile device's authorized applications, and to upload processed results back to the source system.

##### 2. System Descriptions

| Attribute | MDIS (System A) | Federal Source (System B) |
|-----------|----------------|--------------------------|
| System type | Mobile phone information system | [Server / cloud / mainframe] |
| FIPS 199 category | HIGH / HIGH / HIGH | [C / I / A levels] |
| ATO status | FedRAMP HIGH (pending/active) | [ATO status] |
| Location | Mobile (U.S. territory) | [Location] |

##### 3. Interconnection Details

| Attribute | Value |
|-----------|-------|
| **Connection type** | VPN tunnel over cellular/Wi-Fi to Agency network gateway |
| **Protocols** | IPsec VPN (IKEv2, AES-256-GCM) → HTTPS/TLS 1.3 to application layer |
| **Ports** | UDP 500, 4500 (IKEv2); TCP 443 (HTTPS) |
| **Encryption** | FIPS 140-3 validated: AES-256-GCM (VPN), TLS 1.3 (app layer) |
| **Authentication** | Mutual: MDIS authenticates via PIV certificate; System B authenticates via server certificate (Federal PKI) |
| **Data types** | [Describe data types exchanged — e.g., mission documents, reports, records] |
| **Data classification** | HIGH (Confidentiality), HIGH (Integrity), HIGH (Availability) |
| **Data volume** | [Estimated — e.g., up to 500 MB per session] |
| **Frequency** | [e.g., On-demand during business hours] |
| **Direction** | Bidirectional (download and upload) |

##### 4. Security Controls for Interconnection

| Control Area | Requirement |
|-------------|-------------|
| **Access control** | Only PIV-authenticated MDIS users with valid authorization may access System B data |
| **Encryption in transit** | Dual-layer: VPN (AES-256) + TLS 1.3; FIPS 140-3 validated |
| **Data integrity** | TLS 1.3 AEAD provides integrity; application-layer checksums for file transfers |
| **Boundary protection** | MDIS VPN terminates at Agency VPN gateway; traffic inspected at gateway |
| **Audit logging** | Both systems log all data access events; logs available for cross-system incident investigation |
| **Incident notification** | Each party notifies the other within 1 hour of discovering a security incident affecting the interconnection |
| **Vulnerability management** | Both systems maintain patching per their respective authorization baselines |

##### 5. Responsibilities

| Responsibility | MDIS Owner | System B Owner |
|---------------|-----------|----------------|
| Maintain ATO | ✓ | ✓ |
| Protect data in own system | ✓ | ✓ |
| Report incidents | ✓ | ✓ |
| Provide audit logs upon request | ✓ | ✓ |
| Disable interconnection if compromise detected | ✓ | ✓ |
| Annual ISA review | ✓ | ✓ |

##### 6. Termination

Either party may terminate this ISA with 30 days written notice. Immediate termination permitted if security threat is identified. Upon termination, all data belonging to the other system must be purged per the data handling agreement.

##### 7. Signatures

| Role | Name | Signature | Date |
|------|------|-----------|------|
| MDIS System Owner | | | |
| MDIS AO | | | |
| MDIS ISSO | | | |
| System B Owner | | | |
| System B AO | | | |
| System B ISSO | | | |

---

### ISA-002: MDM Cloud Management Plane

---

#### INTERCONNECTION SECURITY AGREEMENT

**Between:** MDIS (System A) and [MDM Vendor System Name] (System B)

| Attribute | Value |
|-----------|-------|
| **Purpose** | Enable MDM vendor cloud system to manage MDIS device: deploy policies, push updates, monitor compliance, execute remote commands (lock, wipe) |
| **Connection Type** | TLS 1.3 from MDM agent on device to MDM cloud API endpoints |
| **Data Exchanged** | Outbound: device compliance status, inventory, audit events. Inbound: policies, app configurations, commands |
| **Data Classification** | HIGH (contains device identifiers, user IDs, compliance data; commands can wipe device) |
| **MDM FedRAMP Status** | FedRAMP HIGH Authorized, Package ID: [FR-ID] |
| **Authentication** | Mutual TLS: device certificate + MDM server certificate |
| **Encryption** | TLS 1.3 (FIPS 140-3); MDM data encrypted at rest in vendor cloud |
| **Incident Notification** | MDM vendor notifies MDIS ISSO within 1 hour of any incident affecting MDIS management data |
| **Audit** | MDM vendor provides audit logs for MDIS tenant upon request within 24 hours |
| **Annual Review** | Required |
| **Data Handling** | MDM vendor processes MDIS management data per DPA; data not shared with third parties; data deleted upon ISA termination |

*(Full signature block as in ISA-001)*

---

### ISA-003: SIEM / Log Aggregation Service

---

#### INTERCONNECTION SECURITY AGREEMENT

**Between:** MDIS (System A) and [SIEM Vendor System Name] (System B)

| Attribute | Value |
|-----------|-------|
| **Purpose** | Transmit MDIS audit logs and security events to SIEM for analysis, correlation, alerting, and retention |
| **Connection Type** | TLS 1.3 syslog (RFC 5424 over TLS) via VPN tunnel |
| **Data Exchanged** | Outbound only: audit logs, security events, alert data |
| **Data Classification** | HIGH (logs contain user IDs, device identifiers, security events; aggregate provides significant intelligence value) |
| **SIEM FedRAMP Status** | FedRAMP HIGH Authorized, Package ID: [FR-ID] |
| **Authentication** | Mutual TLS with client certificate |
| **Encryption** | TLS 1.3 in transit; AES-256 at rest in SIEM |
| **Log Integrity** | HMAC-SHA-256 log signing at source; verified at SIEM ingest |
| **Retention** | SIEM retains MDIS logs for 6 years per NARA GRS 3.2 |
| **Incident Notification** | SIEM vendor notifies MDIS ISSO within 1 hour if log data integrity or confidentiality compromised |
| **Annual Review** | Required |

*(Full signature block as in ISA-001)*

---

### ISA-004: Cloud Backup Service

---

#### INTERCONNECTION SECURITY AGREEMENT

**Between:** MDIS (System A) and [Backup Vendor System Name] (System B)

| Attribute | Value |
|-----------|-------|
| **Purpose** | Store encrypted backups of MDIS work profile data for contingency/recovery |
| **Connection Type** | TLS 1.3 via VPN tunnel |
| **Data Exchanged** | Outbound: AES-256 encrypted backup blobs. Inbound: encrypted backup for restore |
| **Data Classification** | HIGH (encrypted; plaintext classification is HIGH) |
| **Backup FedRAMP Status** | FedRAMP HIGH Authorized, Package ID: [FR-ID] |
| **Encryption** | Client-side AES-256-GCM encryption before transmission; TLS 1.3 in transit; encrypted at rest |
| **Key Management** | Backup encryption keys managed by MDIS (not vendor); vendor cannot decrypt |
| **Retention** | Per MDIS contingency plan: 30 days of daily backups |
| **Annual Review** | Required |

*(Full signature block as in ISA-001)*

---

### MOU-001: Federal PKI / Certificate Authority

---

#### MEMORANDUM OF UNDERSTANDING

**Between:** MDIS (System A) and [Federal PKI Bridge / Issuing CA] (System B)

| Attribute | Value |
|-----------|-------|
| **Purpose** | MDIS validates PIV certificates and checks revocation status via OCSP/CRL |
| **Connection Type** | OCSP over HTTPS (TLS 1.3) via VPN; CRL download over HTTPS |
| **Data Exchanged** | Outbound: OCSP requests (certificate serial numbers). Inbound: OCSP responses, CRLs |
| **Data Classification** | Moderate (certificate status information) |
| **Authentication** | Server certificate validation (Federal PKI trust chain) |
| **Availability** | OCSP responder availability critical for MDIS authentication; cached CRL provides fallback |
| **Annual Review** | Required |

*(Signature block)*

---

## 4. SERVICE AGREEMENTS (NON-ISA)

### 4.1 Cellular Carrier

| Attribute | Value |
|-----------|-------|
| **Provider** | Airtel (SIM 1) / BSNL (SIM 2) — Dual SIM DSDS LTE |
| **Service** | Cellular data connectivity (LTE only — vivo V2025 has no 5G support) |
| **Agreement Type** | Consumer service agreement (**not** Government contract vehicle) |
| **Security Relevance** | **CRITICAL: No VPN installed — carrier can observe all non-TLS traffic. Dual SIM is unmanaged — no MDM policy restricts SIM usage or data routing.** |
| **ISA Required?** | No — carrier is a transport provider; however, VPN overlay is REQUIRED and currently absent |
| **Mitigations** | **NONE — No VPN, no MDM SIM management, no split-tunnel policy. WPA2-PSK Wi-Fi also unmanaged.** |

### 4.2 OS Vendor Update Services

| Attribute | Value |
|-----------|-------|
| **Provider** | Google (Android) / vivo (Funtouch OS 13 Global) |
| **Service** | OS and security patch distribution — **STALLED: Last security patch 2023-10-01 (29 months behind)** |
| **Agreement Type** | Consumer vendor terms only — **No MDM enrollment for staging controls** |
| **Security Relevance** | Updates are signed by vendor; however **vivo has ceased security updates** for this model (V2025). No MDM to stage/approve patches. Device is running Android 13 with kernel 4.14.190 (legacy). |
| **ISA Required?** | No — standard vendor update channel; however, **patch pipeline is non-functional for this device** |

---

## 5. ISA/MOU REVIEW AND MAINTENANCE

| Activity | Frequency | Responsible |
|----------|-----------|-------------|
| Annual ISA/MOU review and re-signing | Annually | ISSO + counterpart ISSOs |
| ISA update upon significant system change | As needed | ISSO |
| New interconnection assessment | Before connection established | ISSO + AO |
| Interconnection decommission documentation | Upon termination | ISSO |
| ISA inventory reconciliation with CA-3 | Annually | ISSO |

---

## 6. APPROVALS

| Role | Name | Signature | Date |
|------|------|-----------|------|
| MDIS System Owner | | | |
| MDIS ISSO | | | |
| MDIS AO | | | |

---

*End of Document 27 — Interconnection Security Agreements / MOUs*
