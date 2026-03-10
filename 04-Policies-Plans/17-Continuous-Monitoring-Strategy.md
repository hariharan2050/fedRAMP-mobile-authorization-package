# CONTINUOUS MONITORING STRATEGY AND PLAN

## FedRAMP Authorization Package — Document 17 of 28

| Field | Value |
|-------|-------|
| **Document Title** | Continuous Monitoring Strategy and Plan |
| **Information System Name** | Mobile Device Information System (MDIS) |
| **System Identifier** | MDIS-HIGH-2026-001 |
| **Date** | March 10, 2026 |
| **Version** | 1.1 |
| **Reference** | NIST SP 800-137, FedRAMP ConMon Guide |

---

## 1. PURPOSE

This document defines the Continuous Monitoring (ConMon) strategy for the MDIS, ensuring ongoing awareness of the security posture, vulnerabilities, and threats affecting the mobile device information system at the FedRAMP HIGH baseline.

---

## 2. CONTINUOUS MONITORING OBJECTIVES

1. Maintain an up-to-date view of the MDIS security posture
2. Detect changes to the system, environment, and threat landscape
3. Ensure continued effectiveness of security controls
4. Monitor compliance with FedRAMP HIGH baseline requirements
5. Identify new vulnerabilities related to the mobile device, OS, apps, and peripherals
6. Provide actionable risk information to the Authorizing Official
7. Meet FedRAMP ConMon reporting requirements

---

## 3. MONITORING STRATEGY

### 3.1 Monitoring Layers

| Layer | What is Monitored | Tools | Frequency |
|-------|-------------------|-------|-----------|
| **Hardware** | Device integrity, tamper detection, secure boot status | MDM + MTD | Continuous |
| **Firmware** | Baseband (SS.AT.4.4.c5-00072-RENNELL_GEN_PACK-1.4768.34), UICC SE, boot firmware versions | MDM compliance check | Daily |
| **OS** | Android 13 (Funtouch OS 13 Global, Security Patch 2023-10-01), patch level, DISA STIG Android 13 compliance, root status | MDM + MTD | Continuous |
| **Applications** | App inventory, versions, permissions, behavior | MDM + MTD | Continuous |
| **Configuration** | Baseline compliance, policy drift | MDM compliance engine | Continuous |
| **Network** | VPN status, connections, DNS queries, traffic anomalies | VPN + MTD + SIEM | Continuous |
| **Data** | DLP events, classification compliance, transfer activity | DLP + SIEM | Continuous |
| **Peripherals** | Connected devices, transfer events, unauthorized connections | MDM + DLP + SIEM | Continuous |
| **Users** | Authentication events, access patterns, behavioral anomalies | SIEM correlation | Continuous |
| **Vulnerabilities** | CVEs, KEVs, mobile-specific threats | MTD + vuln scanner + threat intel | Daily |

### 3.2 Automated Monitoring

| Monitoring Type | Tool | Alerts To | Real-Time? |
|----------------|------|-----------|------------|
| MDM Compliance | MDM Platform | ISSO + SIEM | Yes |
| Malware/Threat Detection | MTD Agent | ISSO + SOC + SIEM | Yes |
| DLP Violations | DLP Agent | ISSO + SOC + SIEM | Yes |
| VPN Status | VPN Client | MDM + SIEM | Yes |
| Jailbreak/Root Detection | MDM + MTD | Auto-wipe + ISSO | Yes (automated response) |
| Unauthorized App | MDM | ISSO + auto-quarantine | Yes |
| Unauthorized Peripheral | MDM + DLP | ISSO + auto-block | Yes |
| Certificate Expiry | PKI monitoring | ISSO (30-day advance) | Daily check |

---

## 4. VULNERABILITY MANAGEMENT

### 4.1 Vulnerability Scanning Schedule

| Scan Type | Tool | Frequency | Scope | Standard |
|-----------|------|-----------|-------|----------|
| OS Vulnerability Assessment | MDM + MTD | Daily | Android 13 (Funtouch OS 13) on vivo V2025 and system components | DISA STIG for Android 13 |
| Application Security Scan | MTD + App Vetting Service | Before deployment + weekly | All installed Federal apps | OWASP MASVS |
| Configuration Compliance | MDM Compliance Engine | Continuous | All baseline settings | DISA STIG for Android 13 + CIS |
| Network Vulnerability Scan | VPN Endpoint Scanner | Monthly | Device network stack | NIST SP 800-115 |
| Authenticated Credential Scan | MDM API | Monthly | Device accounts and certificates | FedRAMP requirement |

### 4.2 Vulnerability Remediation Timelines

| Severity | CVSS Score | Remediation Timeline | Escalation |
|----------|-----------|---------------------|------------|
| Critical | 9.0-10.0 | Within 30 days (HIGH baseline) | Immediate ISSO notification; 48-hour POA&M entry |
| High | 7.0-8.9 | Within 30 days | POA&M entry within 7 days |
| Moderate | 4.0-6.9 | Within 90 days | POA&M entry within 14 days |
| Low | 0.1-3.9 | Within 180 days | POA&M entry within 30 days |

### 4.3 Known Exploited Vulnerability (KEV) Response

Per CISA BOD 22-01:
- KEV catalog checked daily (automated feed)
- KEV affecting MDIS components: remediation within CISA-specified timeline (typically 14-21 days)
- If patch unavailable: compensating controls implemented and documented in POA&M

---

## 5. CONTROL ASSESSMENT SCHEDULE

### 5.1 Annual Assessment (3PAO)

Per FedRAMP ConMon requirements, one-third of all HIGH baseline controls are assessed annually by an accredited 3PAO on a rotating basis:

| Year | Controls Assessed | Control Families |
|------|-------------------|-----------------|
| Year 1 (Initial) | ALL (~421 controls) | All 20 families |
| Year 2 | ~140 controls (1/3) | AC, AT, AU, CA, CM, IA, IR |
| Year 3 | ~140 controls (1/3) | CP, MA, MP, PE, PL, PM, PS |
| Year 4 | ~141 controls (1/3) | RA, SA, SC, SI, SR, PT |
| Year 5 | Repeat Year 2 cycle | AC, AT, AU, CA, CM, IA, IR |

### 5.2 Ongoing Authorization Deliverables

| Deliverable | Frequency | Recipient |
|-------------|-----------|-----------|
| Monthly ConMon Report | Monthly | AO + FedRAMP PMO |
| Vulnerability Scan Results | Monthly | AO + FedRAMP PMO |
| POA&M (updated) | Monthly | AO + FedRAMP PMO |
| Inventory Update | Monthly | AO + FedRAMP PMO |
| Significant Change Request | As needed | FedRAMP PMO |
| Annual Assessment Report | Annually | AO + FedRAMP PMO |
| Incident Reports | As needed | US-CERT + FedRAMP PMO |

---

## 6. MONTHLY CONMON REPORT CONTENT

Each monthly report includes:

1. **Executive Summary** — Overall security posture status
2. **Vulnerability Summary** — New, open, closed vulnerabilities; aging analysis
3. **POA&M Status** — New items, closed items, overdue items, risk adjustments
4. **Scan Results Summary** — Latest scan results and trends
5. **Configuration Compliance** — STIG/CIS compliance percentage and drift incidents
6. **Incident Summary** — Incidents occurred, status, lessons learned
7. **Inventory Changes** — Hardware, software, peripheral additions/removals
8. **Patch Status** — OS patch currency, app update status
9. **Threat Intelligence** — Mobile-relevant threats and advisories
10. **Upcoming Activities** — Planned changes, assessments, tests

---

## 7. SIGNIFICANT CHANGE TRIGGERS

The following changes require FedRAMP Significant Change Request:

| Change | Trigger | Process |
|--------|---------|---------|
| Change of mobile device hardware platform | New manufacturer or model (current: vivo V2025 / Snapdragon 720G) | SCR → FedRAMP PMO → possible reassessment |
| OS change (e.g., Android 13 major version upgrade) | Different operating system version | SCR → reassessment required |
| New Federal data processing application | Adding new app to boundary | SCR → security vetting + possible assessment |
| New connection type to peripherals | Adding new protocol (e.g., satellite) | SCR → boundary update |
| Change in encryption methods | Algorithm or module change | SCR → FIPS validation verification |
| MDM provider change | New MDM vendor | SCR → ISA update + assessment |
| Authorization boundary change | Any expansion or contraction | SCR → boundary review |

---

## 8. METRICS AND KEY PERFORMANCE INDICATORS

| KPI | Target | Measurement | Frequency |
|-----|--------|-------------|-----------|
| STIG compliance rate | ≥ 95% | MDM compliance report | Weekly |
| Patch currency (OS) | Within 30 days of release | MDM patch report | Weekly |
| Patch currency (Apps) | Within 30 days of release | MDM app report | Weekly |
| Open Critical/High POA&M items | 0 overdue | POA&M status report | Monthly |
| Mean time to remediate (Critical) | < 15 days | POA&M analysis | Monthly |
| Audit log forwarding success | ≥ 99.9% | SIEM ingestion report | Daily |
| VPN uptime | ≥ 99.5% | VPN monitoring | Daily |
| MDM compliance check pass rate | 100% | MDM dashboard | Continuous |
| Malware incidents | 0 | MTD report | Monthly |
| Unauthorized peripheral connections | 0 | DLP report | Monthly |

---

## 9. ROLES AND RESPONSIBILITIES

| Role | ConMon Responsibilities |
|------|----------------------|
| ISSO | Overall ConMon execution; monthly reporting; POA&M management; vulnerability triage |
| MDM Administrator | Configuration monitoring; patch deployment; compliance enforcement |
| SOC Analyst | SIEM monitoring; alert triage; threat intelligence |
| 3PAO | Annual assessment; independent verification |
| System Owner | Mission-impact assessment; resource allocation |
| AO | Risk acceptance; authorization decision; POA&M oversight |

---

## 10. APPROVALS

| Role | Name | Signature | Date |
|------|------|-----------|------|
| System Owner | | | |
| ISSO | | | |
| AO | | | |

---

*End of Document 17 — Continuous Monitoring Strategy and Plan*
