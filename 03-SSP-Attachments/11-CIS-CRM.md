# SSP ATTACHMENT: CONTROL IMPLEMENTATION SUMMARY (CIS) & CUSTOMER RESPONSIBILITY MATRIX (CRM)

## FedRAMP Authorization Package — Document 11 of 28

| Field | Value |
|-------|-------|
| **Document Title** | Control Implementation Summary & Customer Responsibility Matrix |
| **Information System Name** | Mobile Device Information System (MDIS) |
| **System Identifier** | MDIS-HIGH-2026-001 |
| **Date** | March 10, 2026 |
| **Version** | 1.0 |

---

## 1. PURPOSE

This document summarizes the implementation status of all FedRAMP HIGH baseline security controls and identifies responsibilities shared between the MDIS operator, external service providers, and the sponsoring Federal agency.

---

## 2. CONTROL IMPLEMENTATION SUMMARY (CIS)

### Implementation Status Legend

| Code | Meaning |
|------|---------|
| FI | Fully Implemented |
| PI | Partially Implemented |
| PL | Planned |
| AL | Alternative Implementation |
| NA | Not Applicable |

### 2.1 Control Family Summary

| Family | ID | Total Controls (HIGH) | FI | PI | PL | AL | NA |
|--------|----|--------------------|----|----|----|----|-----|
| Access Control | AC | 25 | 22 | 2 | 1 | 0 | 0 |
| Awareness & Training | AT | 6 | 6 | 0 | 0 | 0 | 0 |
| Audit & Accountability | AU | 16 | 14 | 1 | 1 | 0 | 0 |
| Security Assessment | CA | 9 | 8 | 1 | 0 | 0 | 0 |
| Configuration Mgmt | CM | 14 | 12 | 1 | 1 | 0 | 0 |
| Contingency Planning | CP | 13 | 11 | 1 | 1 | 0 | 0 |
| Identification & Auth | IA | 12 | 11 | 1 | 0 | 0 | 0 |
| Incident Response | IR | 10 | 9 | 1 | 0 | 0 | 0 |
| Maintenance | MA | 7 | 6 | 0 | 0 | 1 | 0 |
| Media Protection | MP | 8 | 8 | 0 | 0 | 0 | 0 |
| Physical & Environ. | PE | 23 | 8 | 2 | 0 | 10 | 3 |
| Planning | PL | 8 | 8 | 0 | 0 | 0 | 0 |
| Program Management | PM | 32 | 28 | 3 | 1 | 0 | 0 |
| Personnel Security | PS | 9 | 9 | 0 | 0 | 0 | 0 |
| Risk Assessment | RA | 7 | 6 | 1 | 0 | 0 | 0 |
| System & Services Acq. | SA | 23 | 18 | 3 | 2 | 0 | 0 |
| System & Comm. Prot. | SC | 44 | 38 | 4 | 2 | 0 | 0 |
| System & Info Integrity | SI | 16 | 14 | 1 | 1 | 0 | 0 |
| Supply Chain Risk Mgmt | SR | 12 | 9 | 2 | 1 | 0 | 0 |
| PII Processing | PT | 8 | 6 | 1 | 1 | 0 | 0 |
| **TOTALS** | | **~322** | **~271** | **~26** | **~12** | **~11** | **~3** |

> **Note:** Exact control counts reflect FedRAMP HIGH baseline. Controls partially implemented or planned are tracked in the POA&M (Document 25).

### 2.2 Controls with Alternative Implementation

| Control | Standard Requirement | Alternative Implementation | Justification |
|---------|---------------------|---------------------------|---------------|
| MA-5 | Maintenance Personnel — escort and supervision | Remote maintenance via MDM only; no physical maintenance access by external parties without full device wipe | Mobile device has no data center; physical maintenance requires wipe-first protocol |
| PE-2 | Physical Access Authorizations | User biometric + PIN + device tracking + remote wipe | No facility access control applies; device security is user-based |
| PE-3 | Physical Access Control | Auto-lock + biometric + remote wipe as compensating controls | No facility-based access control for a mobile device |
| PE-6 | Monitoring Physical Access | GPS tracking + audit logging of unlock events | No CCTV or facility monitoring; device-level monitoring substituted |
| PE-8 | Visitor Access Records | N/A for mobile device; peripheral connection logs serve similar purpose | No facility = no visitors; peripheral logs track authorized connections |

### 2.3 Not Applicable Controls

| Control | Reason for N/A |
|---------|---------------|
| PE-9: Power Equipment and Cabling | Mobile device uses integrated battery; no external power infrastructure |
| PE-10: Emergency Shutoff | Not applicable to battery-powered mobile device |
| PE-14: Environmental Controls (Temperature/Humidity) | Mobile device designed for portable use; no environmental control system |

---

## 3. CUSTOMER RESPONSIBILITY MATRIX (CRM)

This matrix identifies security responsibilities shared between the MDIS operator and external entities.

### 3.1 Responsibility Legend

| Code | Meaning |
|------|---------|
| MDIS | MDIS operator (system owner/device operator) is responsible |
| EXT | External service provider is responsible |
| SHARED | Responsibility is shared |
| AGENCY | Sponsoring Federal agency is responsible |

### 3.2 Responsibility Matrix

| Control Area | MDIS Operator | MDM Provider | SIEM Provider | Federal Agency | 3PAO |
|-------------|:---:|:---:|:---:|:---:|:---:|
| **Device physical security** | MDIS | — | — | — | — |
| **MDM policy definition** | SHARED | SHARED | — | AGENCY | — |
| **MDM policy enforcement** | — | EXT | — | — | — |
| **MDM platform security** | — | EXT | — | — | — |
| **VPN tunnel operation** | MDIS (client) | — | — | AGENCY (gateway) | — |
| **Application vetting** | SHARED | — | — | AGENCY | — |
| **Application deployment** | — | EXT | — | AGENCY (approval) | — |
| **Federal data source security** | — | — | — | AGENCY | — |
| **Encryption at rest (device)** | MDIS | — | — | — | — |
| **Encryption in transit (VPN)** | SHARED | — | — | AGENCY | — |
| **Encryption in transit (PAN)** | MDIS | — | — | — | — |
| **Audit log generation** | MDIS | — | — | — | — |
| **Audit log collection/storage** | SHARED | — | EXT | — | — |
| **Audit log analysis** | — | — | EXT | AGENCY | — |
| **Vulnerability scanning** | SHARED | EXT | — | — | — |
| **Patch management (OS)** | SHARED | EXT | — | — | — |
| **Patch management (apps)** | SHARED | EXT | — | AGENCY | — |
| **Incident detection** | SHARED | — | EXT | — | — |
| **Incident response** | SHARED | — | — | AGENCY | — |
| **Incident reporting (US-CERT)** | — | — | — | AGENCY | — |
| **Personnel screening** | — | — | — | AGENCY | — |
| **Security awareness training** | SHARED | — | — | AGENCY | — |
| **Continuous monitoring** | SHARED | EXT | EXT | AGENCY | 3PAO (annual) |
| **POA&M management** | MDIS | — | — | AGENCY (oversight) | — |
| **Risk acceptance (ATO)** | — | — | — | AGENCY (AO) | — |
| **Independent assessment** | — | — | — | — | 3PAO |
| **Peripheral device authorization** | MDIS | SHARED | — | AGENCY (approval) | — |
| **Privacy compliance** | SHARED | — | — | AGENCY | — |
| **Supply chain assessment** | SHARED | EXT | EXT | AGENCY | — |
| **Contingency/backup** | MDIS | EXT (storage) | — | — | — |
| **Certificate management** | SHARED | EXT | — | AGENCY (PKI) | — |

---

## 4. KEY SHARED RESPONSIBILITY NOTES

### 4.1 MDM Provider Responsibilities
The MDM provider (must be FedRAMP authorized) is responsible for:
- Maintaining the MDM platform security at its own FedRAMP authorization level
- Enforcing security policies pushed by the ISSO/MDM Administrator
- Providing compliance reporting APIs
- Executing remote wipe/lock commands when issued
- Maintaining availability of the MDM service

### 4.2 SIEM Provider Responsibilities
The SIEM provider (must be FedRAMP authorized) is responsible for:
- Secure receipt and storage of audit logs
- Log retention per the defined retention period (minimum 1 year)
- Real-time correlation and alerting
- Providing log access for auditors and incident responders

### 4.3 Federal Agency Responsibilities
The sponsoring Federal agency is responsible for:
- Designating the Authorizing Official
- Conducting personnel screening for all MDIS users
- Providing the VPN gateway and Federal data source infrastructure
- Federal PKI certificate issuance
- Overseeing continuous monitoring and POA&M closure
- Incident reporting to US-CERT and FedRAMP PMO

---

## 5. APPROVALS

| Role | Name | Signature | Date |
|------|------|-----------|------|
| System Owner | | | |
| ISSO | | | |
| Sponsoring Agency POC | | | |

---

*End of Document 11 — Control Implementation Summary & Customer Responsibility Matrix*
