# INFORMATION SECURITY POLICIES AND PROCEDURES
# (All 20 Control Families)

## FedRAMP Authorization Package — Document 13 of 28

| Field | Value |
|-------|-------|
| **Document Title** | Information Security Policies and Procedures |
| **Information System Name** | Mobile Device Information System (MDIS) |
| **System Identifier** | MDIS-HIGH-2026-001 |
| **Date** | March 10, 2026 |
| **Version** | 1.1 |
| **Review Frequency** | Annual (or upon significant change) |

---

## 1. PURPOSE

This document consolidates the security policies and procedures for all 20 NIST SP 800-53 Rev 5 control families applicable to the MDIS at the FedRAMP HIGH baseline. Each policy section addresses the "-1" control of that family.

---

## 2. SCOPE

These policies apply to:
- The Mobile Device Information System (MDIS) and all components within its authorization boundary
- All personnel who access, operate, manage, or maintain the MDIS
- All connected peripheral devices receiving Federal data transfers
- All external service providers supporting the MDIS

---

## 3. POLICY STRUCTURE

Each family policy follows a consistent structure:
1. **Policy Statement** — What the organization requires
2. **Purpose** — Why the policy exists
3. **Applicability** — Who it applies to
4. **Key Requirements** — Specific mandates
5. **Procedures Reference** — Where detailed procedures are found
6. **Review Cycle** — How often the policy is reviewed

---

## FAMILY 1: ACCESS CONTROL (AC)

### AC-1 Policy Statement
The organization establishes, implements, and maintains an Access Control policy for the MDIS that controls physical and logical access to the mobile device, installed applications, stored Federal data, and connected peripheral devices.

### Purpose
To ensure only authorized users, processes, and devices can access the MDIS and its data, consistent with the HIGH impact level.

### Key Requirements
1. All access to the MDIS requires multi-factor authentication (AAL3)
2. Role-based access controls are enforced (see Separation of Duties Matrix)
3. Least privilege is applied to all users and processes
4. Mobile device unlock requires biometric + PIN
5. Federal application access requires additional MFA
6. Peripheral device connections require prior authorization
7. Screen auto-lock after 15 minutes of inactivity
8. Account lockout after 3 consecutive failed login attempts
9. System use notification (warning banner) displayed before access
10. Remote access only via approved encrypted VPN
11. Information flow between work/personal profiles is blocked

### Procedures
- AC-P01: Device Access Control Procedure
- AC-P02: Application Access Authorization Procedure
- AC-P03: Peripheral Device Authorization Procedure
- AC-P04: Account Management Procedure
- AC-P05: Remote Access Procedure

### Review Cycle
Reviewed annually and upon significant system change.

---

## FAMILY 2: AWARENESS AND TRAINING (AT)

### AT-1 Policy Statement
The organization provides security awareness and role-based training to all personnel associated with the MDIS.

### Key Requirements
1. All users complete initial security awareness training before device access
2. Annual refresher training required
3. Role-based training for MDM administrators, incident responders, and device operators
4. Training covers mobile-specific threats: phishing, social engineering, physical security, unauthorized apps, juice jacking
5. Training on Federal data handling and transfer procedures
6. Training records maintained for minimum 5 years
7. Simulated phishing exercises conducted quarterly

### Review Cycle
Reviewed annually.

---

## FAMILY 3: AUDIT AND ACCOUNTABILITY (AU)

### AU-1 Policy Statement
The organization implements comprehensive audit and accountability mechanisms for all security-relevant events on the MDIS.

### Key Requirements
1. All security-relevant events are logged (see AU-2 event list in SSP)
2. Audit records include: what, when, where, source, outcome, who
3. Audit logs are protected from unauthorized modification or deletion
4. Audit logs forwarded to central SIEM in near-real-time
5. Audit logs retained for minimum 1 year online, 3 years total
6. Weekly audit review by ISSO; monthly report to AO
7. Automated alerting for critical events
8. System clocks synchronized to authenticated NTP source
9. Data transfers to peripherals generate detailed audit records

### Review Cycle
Reviewed annually.

---

## FAMILY 4: SECURITY ASSESSMENT AND AUTHORIZATION (CA)

### CA-1 Policy Statement
The organization conducts regular security assessments and maintains authorization for the MDIS per FedRAMP requirements.

### Key Requirements
1. Initial full assessment by accredited 3PAO before ATO
2. Annual assessment of one-third of controls (rotating)
3. All findings tracked in POA&M
4. Continuous monitoring per ConMon strategy
5. Significant changes require reassessment
6. Internal system connections (peripherals) documented and authorized
7. Penetration testing performed annually

### Review Cycle
Reviewed annually.

---

## FAMILY 5: CONFIGURATION MANAGEMENT (CM)

### CM-1 Policy Statement
The organization establishes and maintains baseline configurations for the MDIS and controls changes to the system.

### Key Requirements
1. Baseline configurations documented for device, OS, apps, and security agents
2. MDM enforces configuration baseline continuously
3. All changes go through change control process
4. Only whitelisted applications may be installed
5. Non-essential services and features disabled
6. Configuration deviations trigger automated alerts
7. Configuration audits conducted monthly
8. STIG/CIS benchmark compliance verified continuously

### Review Cycle
Reviewed annually.

---

## FAMILY 6: CONTINGENCY PLANNING (CP)

### CP-1 Policy Statement
The organization develops, maintains, and tests contingency plans for the MDIS to ensure continuity of operations.

### Key Requirements
1. Information System Contingency Plan (ISCP) maintained (Document 16)
2. Recovery Time Objective: 4 hours
3. Recovery Point Objective: 1 hour
4. Daily encrypted backups to FedRAMP-authorized cloud storage
5. Device replacement procedures documented
6. Lost/stolen device procedures: remote wipe within 1 hour
7. ISCP tested annually (tabletop exercise)
8. Backup restoration tested quarterly
9. Alternate processing capability identified

### Review Cycle
Reviewed annually; tested annually.

---

## FAMILY 7: IDENTIFICATION AND AUTHENTICATION (IA)

### IA-1 Policy Statement
The organization requires unique identification and multi-factor authentication for all users and devices accessing the MDIS.

### Key Requirements
1. All users uniquely identified (no shared accounts)
2. Multi-factor authentication required for all access (AAL3)
3. PIV/CAC or derived PIV credentials required for Federal system authentication
4. Biometric + PIN for device unlock
5. Re-authentication after 15 minutes of inactivity
6. Authenticators use FIPS 140-3 validated cryptographic modules (Note: vivo V2025 uses QSEE TrustZone with Keymaster v1 — NOT FIPS 140-3 validated; compensating controls documented in POA&M)
7. Password/PIN: minimum 8 characters, complexity enforced, 60-day rotation
8. Authenticator feedback obscured (no password display)
9. Certificate validity verified via OCSP at each authentication

### Review Cycle
Reviewed annually.

---

## FAMILY 8: INCIDENT RESPONSE (IR)

### IR-1 Policy Statement
The organization establishes incident response capabilities for the MDIS to detect, respond to, and recover from security incidents.

### Key Requirements
1. Incident Response Plan maintained (Document 15)
2. Incident response team designated with defined roles
3. Mobile-specific incidents categorized: device loss/theft, malware, unauthorized access, data breach, jailbreak
4. Incident reporting within 1 hour (US-CERT for confirmed incidents)
5. FedRAMP PMO notified per FedRAMP Incident Communications Procedures
6. Evidence preservation procedures for mobile forensics
7. Post-incident review within 30 days
8. IR testing conducted annually

### Review Cycle
Reviewed annually.

---

## FAMILY 9: MAINTENANCE (MA)

### MA-1 Policy Statement
The organization controls all maintenance activities on the MDIS.

### Key Requirements
1. All software/firmware maintenance performed via MDM (remote, authenticated)
2. Hardware maintenance only at authorized facilities (device wiped first)
3. No unauthorized physical access to device internals
4. All maintenance logged
5. Maintenance personnel screened per PS-3 requirements
6. Non-local maintenance via MDM with MFA authentication

### Review Cycle
Reviewed annually.

---

## FAMILY 10: MEDIA PROTECTION (MP)

### MP-1 Policy Statement
The organization protects digital media associated with the MDIS, including data at rest, data transferred to peripherals, and any removable media.

### Key Requirements
1. All on-device storage encrypted (vivo V2025: AES-256-CTS FBE — NOT FIPS 140-3 validated; see POA&M)
2. Data transfers to peripherals encrypted and logged
3. Removable media prohibited unless explicitly authorized and FIPS-encrypted
4. Media transport (device in transit) requires user physical possession
5. Device sanitization per NIST SP 800-88 Rev 1 (Purge level for HIGH)
6. Data classification labels maintained
7. DLP prevents unauthorized data movement

### Review Cycle
Reviewed annually.

---

## FAMILY 11: PHYSICAL AND ENVIRONMENTAL PROTECTION (PE)

### PE-1 Policy Statement
The organization implements physical protection measures adapted for the mobile form factor of the MDIS.

### Key Requirements
1. Device must be in user's physical possession or locked secure storage at all times
2. Device lock screen prevents unauthorized physical access
3. Device tracking (GPS) enabled for authorized personnel
4. Remote wipe capability as compensating control
5. Loss/theft reported within 1 hour
6. Users trained on physical security of mobile devices
7. Geofencing alerts for unauthorized locations (if applicable)
8. Tamper detection via secure boot and MTD

### Review Cycle
Reviewed annually.

---

## FAMILY 12: PLANNING (PL)

### PL-1 Policy Statement
The organization develops and maintains security plans for the MDIS.

### Key Requirements
1. System Security Plan (SSP) is the primary planning document (Document 4)
2. SSP reviewed and updated at least annually or upon significant change
3. Rules of Behavior established and signed by all users (Document 20)
4. Security architecture documented
5. System designed with privacy and security as core principles

### Review Cycle
Reviewed annually.

---

## FAMILY 13: PROGRAM MANAGEMENT (PM)

### PM-1 Policy Statement
The organization establishes a program management structure for the MDIS security program.

### Key Requirements
1. Information security program plan maintained
2. Senior information security officer designated
3. Security resources allocated and budgeted
4. Risk management strategy documented
5. Enterprise architecture with security integration
6. Critical infrastructure plan (for HIGH systems)
7. Insider threat program participation
8. Security workforce development

### Review Cycle
Reviewed annually.

---

## FAMILY 14: PERSONNEL SECURITY (PS)

### PS-1 Policy Statement
The organization screens, manages, and monitors personnel with access to the MDIS.

### Key Requirements
1. Background investigations (Tier 4 for HIGH) before granting access
2. Access agreements (NDA, Rules of Behavior) signed before access
3. Personnel termination: disable access within 4 hours, remote wipe device
4. Personnel transfer: review and adjust access
5. Sanctions for non-compliance with security policies
6. Third-party personnel (if any) screened equivalently

### Review Cycle
Reviewed annually.

---

## FAMILY 15: RISK ASSESSMENT (RA)

### RA-1 Policy Statement
The organization conducts regular risk assessments for the MDIS.

### Key Requirements
1. Annual comprehensive risk assessment per NIST SP 800-30 Rev 1
2. Mobile-specific threats assessed per NIST SP 800-124 Rev 2
3. Vulnerability scanning: continuous (MDM/MTD) + monthly (formal scan)
4. Penetration testing annually by 3PAO
5. Risk register maintained and reviewed quarterly
6. Threat intelligence feeds monitored for mobile-relevant threats

### Review Cycle
Reviewed annually.

---

## FAMILY 16: SYSTEM AND SERVICES ACQUISITION (SA)

### SA-1 Policy Statement
The organization incorporates security requirements into the acquisition process for all MDIS components.

### Key Requirements
1. Security requirements specified in all procurement documents
2. Applications undergo security vetting (OWASP MASVS) before deployment
3. All external services must be FedRAMP authorized (MDM, SIEM, cloud backup)
4. Vendor security practices assessed before acquisition
5. Software development practices require secure coding standards
6. System development lifecycle includes security activities
7. Acquired components include documented security capabilities

### Review Cycle
Reviewed annually.

---

## FAMILY 17: SYSTEM AND COMMUNICATIONS PROTECTION (SC)

### SC-1 Policy Statement
The organization protects the MDIS system and communications channels using approved cryptographic mechanisms and boundary protection.

### Key Requirements
1. FIPS 140-3 validated encryption for all data at rest (AES-256) (Note: vivo V2025 uses AES-256-CTS FBE — NOT FIPS 140-3 validated; see POA&M)
2. FIPS 140-3 validated encryption for all data in transit (Note: vivo V2025 cryptographic modules are NOT FIPS 140-3 validated; see POA&M)
3. Always-on VPN (no split tunneling)
4. Work profile container isolates Federal data
5. Application sandboxing prevents unauthorized access
6. DNS encrypted (DoH/DoT)
7. Certificate pinning for Federal endpoints
8. Session authenticity enforced
9. Peripheral data transfers encrypted per protocol
10. Deny-by-default for network communications; only approved ports/protocols

### Review Cycle
Reviewed annually.

---

## FAMILY 18: SYSTEM AND INFORMATION INTEGRITY (SI)

### SI-1 Policy Statement
The organization maintains the integrity of the MDIS through flaw remediation, malware protection, and continuous monitoring.

### Key Requirements
1. OS patches deployed within 72 hours (critical) to 30 days (other)
2. Application patches within 30 days
3. Mobile Threat Defense (MTD) deployed with real-time scanning
4. Jailbreak/root detection active (auto-wipe on detection)
5. Software integrity verified at boot and runtime (secure boot)
6. Data integrity verified via cryptographic hashes
7. Hash verification for data transfers to peripherals
8. System monitoring: continuous via MDM, MTD, DLP, SIEM
9. Error handling: no sensitive data exposed in error messages
10. Memory protection: data cleared from RAM after processing

### Review Cycle
Reviewed annually.

---

## FAMILY 19: SUPPLY CHAIN RISK MANAGEMENT (SR)

### SR-1 Policy Statement
The organization manages supply chain risks for all MDIS components.

### Key Requirements
1. Supply Chain Risk Management Plan maintained (Document 18)
2. Device manufacturer supply chain assessed
3. OS vendor security practices evaluated
4. Application developers vetted
5. Peripheral device manufacturers assessed
6. Component authenticity verification (no counterfeit hardware)
7. SBOM (Software Bill of Materials) obtained for critical software
8. Vendor incident notification requirements established
9. Foreign ownership, control, or influence (FOCI) assessed

### Review Cycle
Reviewed annually.

---

## FAMILY 20: PII PROCESSING AND TRANSPARENCY (PT)

### PT-1 Policy Statement
The organization implements privacy controls for any PII processed by the MDIS.

### Key Requirements
1. Privacy Impact Assessment (PIA) conducted (Document 19)
2. Data minimization: only PII necessary for mission is processed
3. PII encrypted at rest and in transit
4. Access to PII restricted and audited
5. PII retention limited to operational necessity
6. Consent and transparency requirements met
7. Privacy notice provided to individuals (if applicable)
8. Breach notification procedures per OMB M-17-12

### Review Cycle
Reviewed annually.

---

## 4. POLICY MANAGEMENT

| Aspect | Requirement |
|--------|-------------|
| **Policy Owner** | Hariharan (System Owner) |
| **Policy Reviewer** | ISSO |
| **Approval Authority** | Authorizing Official |
| **Review Frequency** | Annual (minimum) or upon significant change |
| **Distribution** | All personnel with MDIS access |
| **Version Control** | Maintained in document control system |
| **Exception Process** | Written exception request → ISSO review → AO approval → documented in POA&M |

---

## 5. APPROVALS

| Role | Name | Signature | Date |
|------|------|-----------|------|
| System Owner | | | |
| ISSO | | | |
| CISO | | | |
| Authorizing Official | | | |

---

*End of Document 13 — Information Security Policies and Procedures (All 20 Control Families)*
