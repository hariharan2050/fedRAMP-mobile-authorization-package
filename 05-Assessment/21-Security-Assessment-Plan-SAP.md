# SECURITY ASSESSMENT PLAN (SAP)

## FedRAMP Authorization Package — Document 21 of 28

| Field | Value |
|-------|-------|
| **Document Title** | Security Assessment Plan |
| **Information System Name** | Mobile Device Information System (MDIS) |
| **System Identifier** | MDIS-HIGH-2026-001 |
| **Date** | March 10, 2026 |
| **Version** | 1.0 |
| **3PAO** | [Accredited Third-Party Assessment Organization Name] |
| **3PAO POC** | [3PAO Lead Assessor Name, Email, Phone] |
| **Reference** | NIST SP 800-53A Rev 5, FedRAMP SAP Template, FedRAMP Assessment Guidance |

---

## 1. INTRODUCTION

### 1.1 Purpose

This Security Assessment Plan defines the scope, methodology, schedule, and procedures for the independent security assessment of the Mobile Device Information System (MDIS) by an accredited Third-Party Assessment Organization (3PAO). The assessment determines whether the security controls described in the System Security Plan (SSP) are implemented correctly, operating as intended, and producing the desired outcome for a FedRAMP HIGH baseline authorization.

### 1.2 Assessment Type

| Attribute | Value |
|-----------|-------|
| Assessment Type | Initial FedRAMP Authorization Assessment |
| Baseline | FedRAMP HIGH (NIST SP 800-53 Rev 5) |
| Total Controls in Scope | ~421 (all FedRAMP HIGH controls) |
| Assessment Timeframe | [Start Date] — [End Date] (estimated 8 weeks) |

---

## 2. SYSTEM OVERVIEW (ASSESSMENT CONTEXT)

### 2.1 System Description

MDIS is a vivo V2025 (2025T / PD2039F_EX) mobile phone running Android 13 (Funtouch OS 13 Global, vOS 4.0, Build TP1A.220624.014) designated as a Federal information system authorized at the FedRAMP HIGH baseline. It downloads, processes, and transfers Federal data to authorized connected peripherals. The device is owned and operated by Hariharan. The authorization boundary includes:

- Mobile device hardware: Qualcomm Snapdragon 720G (SM7125) SoC, QSEE TrustZone TEE (Keymaster v1), UICC-only SE (SIM-based; **no StrongBox**), radios (Wi-Fi 802.11ac, Bluetooth Classic + BLE, Dual SIM LTE), sensors, fingerprint and face biometrics
- Mobile OS: Android 13 with verified boot (green / locked bootloader), SELinux enforcing, FBE AES-256-CTS encryption (**NOT FIPS 140-3 validated**), Linux kernel 4.14.190-perf+, security patch level 2023-10-01 (**29 months behind — CRITICAL**)
- Security agents: **No MDM client enrolled**, **No MTD/AV installed**, **No VPN client**, **No DLP agent**, **No PKI middleware**
- Secure work profile / managed container: **NOT configured**
- Federal applications within the work profile: **None — no work profile exists**
- Connected peripherals (Bluetooth, USB Micro-USB 2.0) — **No NFC hardware present on this device**
- Data in transit, at rest, and in processing on the device
- Audit log pipeline: **No audit log forwarding configured** (no SIEM integration)

### 2.2 Authorization Boundary Diagram Reference

See Document 5 (Authorization Boundary Diagram) and Document 6 (Network Architecture Diagram).

---

## 3. SCOPE

### 3.1 Controls in Scope

All FedRAMP HIGH baseline controls across 20 control families:

| Family | ID | Control Count | Assessment Methods |
|--------|----|--------------|-------------------|
| Access Control | AC | 47 | Examine, Interview, Test |
| Awareness and Training | AT | 6 | Examine, Interview |
| Audit and Accountability | AU | 16 | Examine, Interview, Test |
| Assessment, Authorization, and Monitoring | CA | 11 | Examine, Interview, Test |
| Configuration Management | CM | 14 | Examine, Interview, Test |
| Contingency Planning | CP | 13 | Examine, Interview, Test |
| Identification and Authentication | IA | 13 | Examine, Interview, Test |
| Incident Response | IR | 10 | Examine, Interview, Test |
| Maintenance | MA | 7 | Examine, Interview, Test |
| Media Protection | MP | 8 | Examine, Interview, Test |
| Physical and Environmental Protection | PE | 23 | Examine, Interview, Test |
| Planning | PL | 8 | Examine, Interview |
| Personnel Security | PS | 9 | Examine, Interview |
| Program Management | PM | 16 | Examine, Interview |
| Risk Assessment | RA | 7 | Examine, Interview, Test |
| System and Services Acquisition | SA | 23 | Examine, Interview, Test |
| System and Communications Protection | SC | 39 | Examine, Interview, Test |
| System and Information Integrity | SI | 16 | Examine, Interview, Test |
| Supply Chain Risk Management | SR | 12 | Examine, Interview |
| Personally Identifiable Information Processing | PT | 8 | Examine, Interview |

**Total estimated controls: ~421** (including FedRAMP-specific parameters and additional requirements)

### 3.2 Assessment Methods

Per NIST SP 800-53A Rev 5:

| Method | Description | Application |
|--------|-------------|-------------|
| **Examine** | Review, inspect, observe documentation, mechanisms, activities | All controls — SSP review, policy review, configuration review, log review |
| **Interview** | Discuss with responsible personnel | All controls — system admin, ISSO, users, developers, IR team |
| **Test** | Exercise mechanisms, processes under conditions | Technical controls — manually test access controls, crypto, audit, VPN, MDM enforcement, DLP, peripheral security |

### 3.3 Items Out of Scope

| Item | Reason |
|------|--------|
| Federal agency data center infrastructure | External system; covered by its own ATO |
| Carrier cellular network | Common carrier; not within authorization boundary |
| Cloud services used by MDIS (MDM SaaS, SIEM SaaS) | Separately FedRAMP-authorized; assessed via leveraged authorization review |
| Personal profile on device (if BYOD variant) | Outside work profile/container boundary |

---

## 4. ASSESSMENT METHODOLOGY

### 4.1 Phases

| Phase | Duration | Activities |
|-------|----------|------------|
| **Phase 1: Planning** | Week 1-2 | Document review; assessment logistics; test environment preparation |
| **Phase 2: Documentation Review** | Week 2-3 | SSP, policies, procedures, diagrams, inventory, CIS/CRM examination |
| **Phase 3: On-Site / Hands-On Assessment** | Week 3-6 | Technical testing on actual MDIS device; interviews; manual control verification |
| **Phase 4: Vulnerability Scanning** | Week 4-5 | Automated and manual vulnerability scans per FedRAMP scanning guidance |
| **Phase 5: Penetration Testing** | Week 5-6 | Per FedRAMP Penetration Test Guidance (see Document 24) |
| **Phase 6: Reporting** | Week 7-8 | SAR drafting, POA&M development, risk rating |

### 4.2 Document Review Checklist

| # | Document | Reference |
|---|----------|-----------|
| 1 | FIPS 199 Security Categorization | Document 1 |
| 2 | Readiness Assessment Report (RAR) | Document 2 |
| 3 | Digital Identity Worksheet | Document 3 |
| 4 | System Security Plan (SSP) | Document 4 |
| 5 | Authorization Boundary Diagram | Document 5 |
| 6 | Network Architecture Diagram | Document 6 |
| 7 | Data Flow Diagrams | Document 7 |
| 8 | Ports, Protocols, Services Workbook | Document 8 |
| 9 | Integrated Inventory Workbook | Document 9 |
| 10 | Separation of Duties Matrix | Document 10 |
| 11 | CIS / CRM | Document 11 |
| 12 | Laws and Regulations | Document 12 |
| 13 | Information Security Policies (20 families) | Document 13 |
| 14 | Configuration Management Plan | Document 14 |
| 15 | Incident Response Plan | Document 15 |
| 16 | Contingency Plan | Document 16 |
| 17 | Continuous Monitoring Strategy | Document 17 |
| 18 | Supply Chain Risk Management Plan | Document 18 |
| 19 | Privacy Impact Assessment | Document 19 |
| 20 | Rules of Behavior | Document 20 |
| 21 | This SAP | Document 21 |

### 4.3 Technical Testing Approach (Mobile-Specific)

| Test Area | Procedure | Tools |
|-----------|-----------|-------|
| **MDM enforcement** | Verify MDM enrollment status; attempt policy deployment — **NOTE: No MDM enrolled on vivo V2025; test will confirm absence** | MDM admin console; device settings inspection |
| **Encryption at rest** | Verify FBE (File-Based Encryption) status; check for FIPS 140-3 validation; attempt data recovery from locked device — **NOTE: FBE AES-256-CTS present but NOT FIPS 140-3 validated** | Device settings; FIPS validation list; forensic tools |
| **VPN enforcement** | Verify VPN client installation and always-on configuration — **NOTE: No VPN client installed on vivo V2025** | Network sniffer; device settings inspection |
| **Access control** | Test biometric (fingerprint + face) and PIN enforcement; test failed auth lockout — **NOTE: No PIV/CAC support (no NFC hardware)** | Biometric; brute-force attempt |
| **DLP enforcement** | Attempt data exfiltration — **NOTE: No DLP agent installed; no work profile configured** | Device testing; network monitoring |
| **Peripheral security** | Attempt unauthorized Bluetooth pairing; test USB MTP data access; test peripheral allow-list — **NOTE: No NFC hardware; NFC tests N/A** | Unauthorized BT device; USB device; sniffer |
| **App security** | Install unauthorized app; test work profile isolation; test app permissions | Sideloading attempt; app analysis |
| **Audit logging** | Verify log generation for security events; test log integrity; verify SIEM receipt | Device logs; SIEM console; log tampering attempt |
| **Remote wipe** | Verify remote wipe capability — **NOTE: No MDM enrolled; remote wipe not available via enterprise management** | Device settings (Find My Device); forensic recovery attempt |
| **Jailbreak/root detection** | Attempt root; check for MTD detection — **NOTE: No MTD/AV installed; verified boot is green (locked)** | Root tools; device attestation |
| **Patching** | Verify OS and app patch levels; test MDM-enforced update | Patch analysis; MDM update deployment |
| **Secure boot** | Verify secure boot chain; check firmware integrity | Device attestation; boot log analysis |

---

## 5. VULNERABILITY SCANNING REQUIREMENTS

Per FedRAMP scanning guidance:

### 5.1 Scan Types

| Scan Type | Tool(s) | Frequency During Assessment | Target |
|-----------|---------|---------------------------|--------|
| Mobile OS vulnerability scan | [DISA STIG Viewer / MDM compliance] | At least 2 scans | Device OS configuration vs. applicable STIG |
| Application vulnerability scan | OWASP ZAP, MobSF, or equivalent | All Federal apps | Installed applications |
| Network vulnerability scan | Nessus / Qualys (from network perspective) | At least 2 scans, on different days | Device network interfaces |
| Web application scan | Burp Suite / OWASP ZAP | All web-based Federal apps | Web application endpoints |
| Container/profile isolation scan | Manual + automated | At least 1 scan | Work profile boundary |

### 5.2 Scan Requirements

- All scans must be authenticated where applicable
- Scans must be performed with current plugin/signature databases
- All findings rated Critical or High must be included in SAR / POA&M
- False positives must be documented with justification
- Scan results must be included as SAR appendix (Document 23)

---

## 6. PENETRATION TESTING REQUIREMENTS

See Document 24 (Penetration Test Plan & Report) for the detailed plan.

Summary:
- Performed per FedRAMP Penetration Test Guidance
- Includes mobile-specific attack vectors: baseband attacks, Bluetooth exploits, USB attacks, app-layer attacks, MDM bypass attempts (NFC testing N/A — no NFC hardware on vivo V2025)
- Rules of engagement defined
- Emergency contact and stop conditions established

---

## 7. ASSESSMENT TEAM

| Role | Name | Credentials | Responsibilities |
|------|------|-------------|-----------------|
| Lead Assessor | [Name] | CISSP, CISA, FedRAMP Assessor | Overall assessment leadership; SAR author |
| Mobile Security Specialist | [Name] | GIAC GMOB, OSCP | Mobile device testing; app analysis; peripheral testing |
| Penetration Tester | [Name] | OSCP, GPEN | Penetration testing (see Doc 24) |
| Vulnerability Analyst | [Name] | CEH, Qualys/Nessus certified | Vulnerability scanning and analysis |
| Documentation Reviewer | [Name] | CISSP, CISA | SSP review; policy review; compliance mapping |

---

## 8. ASSESSMENT LOGISTICS

### 8.1 Assessment Environment

| Item | Detail |
|------|--------|
| Test device | vivo V2025 (Serial: fc2014f4), Android 13, Funtouch OS 13 Global — Owner: Hariharan |
| Test peripherals | Bluetooth (Classic + BLE), USB Micro-USB 2.0 (MTP mode), Wi-Fi (802.11ac) — **NFC: N/A (no NFC hardware)** |
| Network access | Access to MDM admin console, SIEM, VPN management |
| Physical location | [Agency facility / 3PAO lab] with appropriate clearance |
| Coordination | ISSO and system admin available during hands-on testing |

### 8.2 Rules of Engagement

1. All testing performed on designated test device (production-equivalent configuration)
2. No testing that could cause denial of service to production Federal systems
3. No extraction or retention of actual Federal data by 3PAO
4. Emergency stop: testing halted immediately if unintended impact detected
5. All findings communicated to ISSO within 24 hours if critical
6. Test data and tools sanitized/destroyed after assessment

---

## 9. ASSESSMENT SCHEDULE

| Week | Activities | Deliverables |
|------|-----------|-------------|
| 1–2 | Kickoff; document collection; document review begins | Kickoff meeting minutes |
| 2–3 | SSP and policy deep review; interview scheduling | Document review findings |
| 3–4 | Hands-on technical testing begins; interviews | Test notes; preliminary findings |
| 4–5 | Vulnerability scanning; continued technical testing | Scan results (Doc 23) |
| 5–6 | Penetration testing | Pen test report (Doc 24) |
| 6–7 | Testing completion; finding consolidation; risk rating | Draft SAR |
| 7–8 | SAR finalization; POA&M coordination; out-brief | Final SAR (Doc 22); POA&M input |

---

## 10. DELIVERABLES

| # | Deliverable | Document |
|---|------------|----------|
| 1 | Security Assessment Plan (this document) | Document 21 |
| 2 | Security Assessment Report | Document 22 |
| 3 | Vulnerability Scan Results | Document 23 |
| 4 | Penetration Test Plan & Report | Document 24 |
| 5 | Risk Exposure Table (input) | Document 26 |
| 6 | POA&M (input for findings) | Document 25 |

---

## 11. APPROVALS

| Role | Name | Signature | Date |
|------|------|-----------|------|
| 3PAO Lead Assessor | | | |
| System Owner | Hariharan | | |
| ISSO | | | |
| AO (concurrence) | | | |

---

*End of Document 21 — Security Assessment Plan*
