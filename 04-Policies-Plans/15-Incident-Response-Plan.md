# INCIDENT RESPONSE PLAN (IRP)

## FedRAMP Authorization Package — Document 15 of 28

| Field | Value |
|-------|-------|
| **Document Title** | Incident Response Plan |
| **Information System Name** | Mobile Device Information System (MDIS) |
| **System Identifier** | MDIS-HIGH-2026-001 |
| **Date** | March 10, 2026 |
| **Version** | 1.1 |
| **Classification** | FOR OFFICIAL USE ONLY |

---

## 1. PURPOSE

This plan establishes incident response procedures for the MDIS, addressing mobile-specific security incidents including device loss/theft, malware infection, unauthorized access, data exfiltration, jailbreak/root detection, and unauthorized peripheral connections.

---

## 2. SCOPE

All security events and incidents affecting the MDIS, its Federal data, connected peripherals, and management infrastructure.

---

## 3. INCIDENT RESPONSE TEAM

| Role | Name | Contact | Responsibility |
|------|------|---------|---------------|
| IR Lead / ISSO | [Name] | [Phone/Email] | Overall IR coordination |
| Device Operator | [Name] | [Phone/Email] | Report incidents; physical device actions |
| MDM Administrator | [Name] | [Phone/Email] | Remote device management; evidence preservation |
| SOC Analyst | [Name/Team] | [Phone/Email] | SIEM monitoring; triage; forensic analysis |
| Authorizing Official | [Name] | [Phone/Email] | Risk decision authority |
| Legal Counsel | [Name] | [Phone/Email] | Legal guidance; breach notification |
| Privacy Officer | [Name] | [Phone/Email] | PII breach assessment |
| Communications Lead | [Name] | [Phone/Email] | External notifications (US-CERT, FedRAMP) |

---

## 4. INCIDENT CATEGORIES (MOBILE-SPECIFIC)

| Cat # | Category | Description | Severity | Initial Response Time |
|-------|----------|-------------|----------|---------------------|
| M-1 | **Device Loss/Theft** | Mobile phone is lost or stolen | CRITICAL | Immediate (< 15 min) |
| M-2 | **Malware Infection** | Malicious software detected on device | HIGH | < 1 hour |
| M-3 | **Unauthorized Access** | Unauthorized person accesses device or data | HIGH | < 1 hour |
| M-4 | **Data Exfiltration** | Federal data transferred to unauthorized destination | CRITICAL | Immediate (< 15 min) |
| M-5 | **Jailbreak/Root** | Device integrity compromised (jailbreak or root detected) | CRITICAL | Automatic (immediate wipe) |
| M-6 | **Unauthorized Peripheral** | Unapproved device connected to MDIS | HIGH | < 1 hour |
| M-7 | **Compromised Credential** | PIV/CAC or derived credential compromised | CRITICAL | Immediate (< 15 min) |
| M-8 | **Network Attack** | Man-in-the-middle, rogue AP, cellular interception | HIGH | < 1 hour |
| M-9 | **Application Vulnerability** | Exploited vulnerability in Federal app | HIGH | < 1 hour |
| M-10 | **Supply Chain Compromise** | Compromised component (hardware, firmware, or software) | CRITICAL | Immediate |

---

## 5. INCIDENT RESPONSE PROCEDURES

### 5.1 Category M-1: Device Loss/Theft

```
DETECTION
├── User reports device missing
├── MDM detects device offline unexpectedly
└── GPS shows device in unexpected location

IMMEDIATE ACTIONS (< 15 minutes)
├── 1. User calls IR Lead / ISSO hotline
├── 2. MDM Admin initiates REMOTE LOCK immediately
├── 3. MDM Admin initiates REMOTE WIPE (full cryptographic erase)
├── 4. Revoke all certificates (PIV-derived, device cert, app certs)
├── 5. Revoke VPN credentials
├── 6. Notify all connected Federal data sources to block device
└── 7. Log incident in tracking system

INVESTIGATION (< 4 hours)
├── 1. Determine last known location (GPS)
├── 2. Review last audit log entries before offline
├── 3. Determine what Federal data was on device
├── 4. Assess whether data was accessed post-loss (if device came online)
├── 5. Determine connected peripheral status (data already transferred?)
└── 6. Assess PII exposure (engage Privacy Officer if PII involved)

NOTIFICATIONS
├── Within 1 hour: ISSO, AO, SOC
├── Within 1 hour: US-CERT (if confirmed incident)
├── Within 24 hours: Sponsoring agency POC
├── Within 24 hours: FedRAMP PMO
└── Within 72 hours: Affected individuals (if PII breached)

RECOVERY
├── 1. Provision replacement device via MDM
├── 2. Restore configuration from MDM profile
├── 3. Restore data from encrypted backup
├── 4. Issue new certificates
└── 5. Resume operations (target: 4-hour RTO)

POST-INCIDENT
├── Post-incident review within 30 days
├── Update IRP if process gaps identified
└── Update POA&M with any findings
```

### 5.2 Category M-2: Malware Infection

```
DETECTION
├── MTD agent detects malicious code
├── MDM detects behavioral anomaly
├── SIEM correlation identifies malware indicators
└── User reports suspicious behavior

CONTAINMENT (< 1 hour)
├── 1. Isolate device: disable all network interfaces (airplane mode via MDM)
├── 2. Block device from Federal data sources
├── 3. Preserve device state for forensics
├── 4. Do NOT power off (preserve volatile memory)
└── 5. Assess whether malware spread to connected peripherals

ERADICATION
├── 1. Mobile forensic analysis of malware
├── 2. Determine infection vector (app, link, attachment, network)
├── 3. Determine data exposure (what was accessible to malware)
├── 4. If contained: MDM-initiated factory reset + re-enrollment
├── 5. If not contained or hardware compromise suspected: physical destruction
└── 6. Revoke and re-issue all certificates

RECOVERY
├── Same as M-1 Recovery (new device provisioning if needed)

NOTIFICATIONS
├── Same timeline as M-1
└── Additional: Share malware indicators (IOCs) with CISA/US-CERT
```

### 5.3 Category M-4: Data Exfiltration

```
DETECTION
├── DLP alert: data sent to unauthorized destination
├── Audit log: unauthorized transfer to peripheral
├── SIEM: unusual data volume egress
└── Network monitor: connection to unapproved endpoint

IMMEDIATE ACTIONS
├── 1. Block all data transfer capabilities (MDM: disable BT, USB, Wi-Fi Direct) (Note: NFC not available on vivo V2025)
├── 2. Disconnect all peripherals
├── 3. Preserve audit logs and transfer records
├── 4. Identify all data transferred (from transfer audit records)
├── 5. Identify destination (device, IP, account)
├── 6. Attempt recovery of exfiltrated data (if destination is under organizational control)
└── 7. Assess impact: what classification of data was exfiltrated

INVESTIGATION
├── Full forensic analysis of device
├── Interview device operator
├── Analyze all transfer logs for 90 days
├── Determine if insider threat or external compromise
└── Engage law enforcement if criminal activity suspected

NOTIFICATIONS
├── Immediate: ISSO, AO, Legal
├── Within 1 hour: US-CERT, SOC
├── Within 24 hours: FedRAMP PMO, Sponsoring Agency
└── As required: Law enforcement, affected individuals
```

---

## 6. REPORTING REQUIREMENTS

| Recipient | Timeline | Method | Content |
|-----------|----------|--------|---------|
| ISSO | Immediately | Phone + email | Initial report |
| US-CERT/CISA | Within 1 hour (confirmed incidents) | US-CERT portal | CISA Incident Report Form |
| FedRAMP PMO | Within 24 hours | Email to info@fedramp.gov | FedRAMP Incident Report |
| Authorizing Official | Within 24 hours | Formal memo | Impact assessment, actions taken |
| Sponsoring Agency | Within 24 hours | Agency-specific channel | Coordinated with AO |
| Affected Individuals | Within 72 hours (PII breach) | Written notification | Per OMB M-17-12 |

---

## 7. EVIDENCE PRESERVATION

| Evidence Type | Collection Method | Storage | Retention |
|--------------|-------------------|---------|-----------|
| Device forensic image | MDM-initiated backup + forensic tool | Encrypted, air-gapped storage | Duration of investigation + 3 years |
| Audit logs | SIEM export | Encrypted archive | 3 years minimum |
| Transfer records | SIEM export + local extraction | Encrypted archive | 3 years minimum |
| Network captures | VPN endpoint / MTD | Encrypted archive | Duration of investigation + 1 year |
| Screenshots/photos | Secured by IR team | Encrypted storage | Duration of investigation + 3 years |
| Interview notes | IR Lead | Secured file | Duration of investigation + 3 years |

---

## 8. TESTING

| Test Type | Frequency | Participants | Method |
|-----------|-----------|-------------|--------|
| Tabletop Exercise | Annually | Full IR team | Walk-through of M-1, M-2, M-4 scenarios |
| Functional Test | Annually | MDM Admin + ISSO | Execute remote wipe on test device; verify audit trail |
| Communication Test | Semi-annually | Communications Lead | Verify notification procedures and contacts |
| Full Simulation | Every 2 years | All stakeholders | End-to-end incident simulation with actual tools |

---

## 9. APPROVALS

| Role | Name | Signature | Date |
|------|------|-----------|------|
| System Owner | | | |
| ISSO (IR Lead) | | | |
| AO | | | |

---

*End of Document 15 — Incident Response Plan*
