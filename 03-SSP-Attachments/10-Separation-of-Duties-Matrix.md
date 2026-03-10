# SSP ATTACHMENT: SEPARATION OF DUTIES MATRIX

## FedRAMP Authorization Package — Document 10 of 28

| Field | Value |
|-------|-------|
| **Document Title** | Separation of Duties Matrix |
| **Information System Name** | Mobile Device Information System (MDIS) |
| **System Identifier** | MDIS-HIGH-2026-001 |
| **Date** | March 10, 2026 |
| **Version** | 1.0 |

---

## 1. PURPOSE

This document defines the separation of duties for all roles within the MDIS, ensuring no single individual can perform all critical functions, thereby reducing the risk of error, fraud, or abuse.

---

## 2. ROLES DEFINED

| Role ID | Role | Description | Privilege Level |
|---------|------|-------------|----------------|
| R1 | System Owner | Owner of the mobile device and overall system | Administrative (device) |
| R2 | Information System Security Officer (ISSO) | Responsible for system security posture | Security oversight |
| R3 | MDM Administrator | Manages device via MDM platform | Administrative (remote) |
| R4 | Device Operator | Day-to-day user of the mobile device | User (standard) |
| R5 | Application Administrator | Manages Federal applications | Application admin |
| R6 | Incident Responder | Responds to security incidents | Emergency access |
| R7 | Auditor | Reviews audit logs and compliance | Read-only (logs) |
| R8 | Authorizing Official (AO) | Risk acceptance authority | Authorization |
| R9 | Peripheral Device Operator | Operates connected peripheral devices | User (receive-only) |
| R10 | Privacy Officer | Oversees PII handling | Privacy oversight |

---

## 3. SEPARATION OF DUTIES MATRIX

**Key:** ✅ = Authorized | ❌ = Not Authorized | 🔲 = Requires Dual Authorization

| Function | R1 Owner | R2 ISSO | R3 MDM Admin | R4 Operator | R5 App Admin | R6 IR | R7 Auditor | R8 AO | R9 Periph | R10 Privacy |
|----------|----------|---------|-------------|-------------|-------------|-------|-----------|-------|-----------|-------------|
| **Device Enrollment (MDM)** | 🔲 | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| **Device De-enrollment** | 🔲 | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| **Security Policy Configuration** | ❌ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| **Application Installation** | ❌ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| **Application Removal** | ❌ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| **Federal Data Download** | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| **Federal Data Processing** | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| **Data Transfer to Peripherals** | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| **Peripheral Authorization** | 🔲 | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| **User Account Creation** | ❌ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| **User Account Disable/Remove** | ❌ | ✅ | ✅ | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ |
| **Audit Log Review** | ❌ | ✅ | ❌ | ❌ | ❌ | ✅ | ✅ | ❌ | ❌ | ❌ |
| **Audit Log Deletion** | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| **Remote Wipe** | ❌ | ✅ | ✅ | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ |
| **Remote Lock** | ❌ | ✅ | ✅ | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ |
| **OS Update Approval** | ❌ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| **VPN Configuration** | ❌ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| **Certificate Provisioning** | ❌ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| **Certificate Revocation** | ❌ | ✅ | ✅ | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ |
| **Incident Declaration** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Incident Investigation** | ❌ | ✅ | ❌ | ❌ | ❌ | ✅ | ✅ | ❌ | ❌ | ❌ |
| **POA&M Management** | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| **Risk Acceptance** | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ |
| **ATO Issuance** | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ |
| **Privacy Impact Decision** | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ |
| **Data on Peripheral** | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ |
| **Security Assessment (3PAO)** | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |

> **Note:** Security Assessment is performed by external 3PAO, not an internal role. Audit Log Deletion is not authorized for ANY role — logs are immutable.

---

## 4. CRITICAL SEPARATION REQUIREMENTS

| Requirement | Constraint | Rationale |
|-------------|-----------|-----------|
| Device Operator ≠ MDM Administrator | Same person must NOT hold both roles | Prevents user from modifying their own security policies |
| MDM Administrator ≠ Auditor | Same person must NOT hold both roles | Prevents admin from hiding audit evidence of own actions |
| ISSO ≠ Device Operator | Same person must NOT hold both roles simultaneously | Ensures independent security oversight |
| Incident Responder ≠ Device Operator | Same person must NOT hold both roles | Preserves forensic integrity |
| Authorizing Official ≠ Any operational role | AO must be independent | Risk acceptance must be unbiased |

---

## 5. APPROVALS

| Role | Name | Signature | Date |
|------|------|-----------|------|
| System Owner | Hariharan | | |
| ISSO | | | |
| AO | | | |

---

*End of Document 10 — Separation of Duties Matrix*
