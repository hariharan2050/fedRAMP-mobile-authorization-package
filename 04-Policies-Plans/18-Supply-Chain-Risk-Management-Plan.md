# SUPPLY CHAIN RISK MANAGEMENT PLAN (SCRMP)

## FedRAMP Authorization Package — Document 18 of 28

| Field | Value |
|-------|-------|
| **Document Title** | Supply Chain Risk Management Plan |
| **Information System Name** | Mobile Device Information System (MDIS) |
| **System Identifier** | MDIS-HIGH-2026-001 |
| **Date** | March 10, 2026 |
| **Version** | 1.0 |
| **Reference** | NIST SP 800-161 Rev 1, EO 14028, NIST SP 800-53 Rev 5 (SR family) |

---

## 1. PURPOSE

This plan identifies, assesses, and mitigates supply chain risks across all components of the MDIS — including the mobile device hardware, operating system, installed applications, security agents, connected peripherals, and supporting services.

---

## 2. SUPPLY CHAIN SCOPE

### 2.1 Supply Chain Components

| Tier | Component | Supplier Type | Risk Category |
|------|-----------|---------------|---------------|
| Tier 1 | Mobile phone hardware (vivo V2025) | vivo (BBK Electronics, China) | Hardware integrity, counterfeit risk, FOCI — manufactured in China |
| Tier 1 | Operating system | Google (Android AOSP) + vivo (Funtouch OS 13 Global / vOS 4.0) | Software integrity, update timeliness, backdoor risk |
| Tier 1 | Secure Element / TEE | Qualcomm (ARM TrustZone on Snapdragon 720G) | Hardware root of trust integrity |
| Tier 2 | System-on-Chip (SoC) | Qualcomm (USA) — Snapdragon 720G (SM7125) | Hardware backdoor, supply chain insertion |
| Tier 2 | Baseband modem | Qualcomm (integrated in Snapdragon 720G) | Baseband vulnerability, interception risk |
| Tier 2 | Radio firmware (Wi-Fi, BT) | Qualcomm (USA) | Firmware integrity — NOTE: No NFC hardware present on this device |
| Tier 1 | MDM solution | MDM software vendor | Management plane compromise |
| Tier 1 | VPN client | VPN software vendor | Tunnel compromise |
| Tier 1 | MTD / AV solution | Security software vendor | Detection bypass, false trust |
| Tier 1 | Federal applications | App developers | App-level vulnerabilities, malicious code |
| Tier 1 | Connected peripherals | Peripheral manufacturers | Device compromise, data interception |
| Tier 2 | Peripheral firmware | Peripheral firmware vendors | Firmware-level attacks |
| Tier 3 | Manufacturing supply chain | Component suppliers to OEM | Counterfeit, tampered components |

### 2.2 Service Providers in Supply Chain

| Provider | Service | FedRAMP Status | SCRM Relevance |
|----------|---------|---------------|----------------|
| [MDM Vendor] | Mobile Device Management | FedRAMP Authorized | Management plane security |
| [SIEM Vendor] | Log aggregation/analysis | FedRAMP Authorized | Audit data protection |
| [Cloud Backup Provider] | Encrypted data backup | FedRAMP Authorized | Data recovery integrity |
| Google Play Store | App distribution | Managed distribution | App integrity verification |
| [Federal PKI / CA] | Certificate services | Federal infrastructure | Trust anchor integrity |
| Airtel / BSNL (Dual SIM) | Network connectivity (India) | Common carrier | Network-level interception |

---

## 3. RISK ASSESSMENT

### 3.1 Supply Chain Threat Sources

| # | Threat Source | Description | Likelihood | Impact |
|---|-------------|-------------|-----------|--------|
| 1 | Nation-state actors | Hardware/firmware implants during manufacturing | Low-Medium | Critical |
| 2 | Criminal organizations | Counterfeit components in supply chain | Medium | High |
| 3 | Insider threats (vendor) | Malicious code insertion by vendor employee | Low | Critical |
| 4 | Software supply chain compromise | Compromised development tools, libraries, or updates | Medium | Critical |
| 5 | Vendor discontinuation | Vendor ceases operation or product support | Low-Medium | High |
| 6 | Foreign ownership/influence | Vendor under foreign government influence | Varies | Critical |
| 7 | Logistics compromise | Tampering during shipping/delivery | Low | High |
| 8 | Update mechanism compromise | Malicious update pushed through legitimate channel | Low | Critical |

### 3.2 Component-Level Risk Assessment

| Component | Threat | Vulnerability | Risk Level | Current Mitigation |
|-----------|--------|--------------|------------|-------------------|
| Mobile phone hardware | Hardware implant | Physical supply chain | HIGH | Purchase from authorized reseller; verify seals; NIAP evaluation |
| SoC / baseband | Backdoor | Closed-source firmware | MODERATE | Vendor due diligence; baseband isolation; VPN overlay |
| Operating system | Malicious update | Auto-update mechanism | HIGH | MDM-controlled update staging; vendor trust; signature verification |
| Federal apps | Malicious code | Dev pipeline compromise | MODERATE | App vetting (OWASP MASVS); code signing; SBOM review |
| MDM solution | Mgmt plane compromise | Vendor infrastructure | HIGH | FedRAMP-authorized vendor; ISA; contractual security requirements |
| Peripherals | Firmware implant | Peripheral supply chain | MODERATE | Authorized vendor list; device verification; encrypted transfer |
| PKI certificates | CA compromise | PKI infrastructure | HIGH | Federal PKI; OCSP checking; certificate pinning |

---

## 4. SUPPLY CHAIN RISK MITIGATION CONTROLS

### 4.1 Acquisition Controls

| Control | Implementation |
|---------|---------------|
| **SR-3: Supply Chain Controls and Processes** | Security requirements included in all procurement contracts; right-to-audit clauses |
| **SR-5: Acquisition Strategies and Tools** | Only acquire devices from manufacturer-authorized distributors; verify chain of custody |
| **SR-6: Supplier Assessments** | Annual assessment of critical suppliers; review SOC 2 reports, FIPS certifications |
| **SR-9: Tamper Resistance and Detection** | Verify hardware seals; secure boot validates firmware chain; tamper detection via MTD |
| **SR-10: Inspection of Systems/Components** | Device inspected upon receipt; firmware version verified; secure boot status confirmed |
| **SR-11: Component Authenticity** | Anti-counterfeit procedures; only OEM-authorized components; cryptographic hardware attestation |

### 4.2 Software Supply Chain Controls

| Control | Implementation |
|---------|---------------|
| **SBOM Requirement** | Software Bill of Materials required for all Federal applications and security agents |
| **Code Signing Verification** | All applications must be signed by authorized developer certificates; verified at install and runtime |
| **App Vetting** | All apps assessed per OWASP MASVS Level 2 + MASVS-R (Resilience) before deployment |
| **Dependency Analysis** | Third-party libraries in Federal apps analyzed for known vulnerabilities |
| **Update Verification** | All updates cryptographically signed; MDM stages updates before deployment |
| **Development Security** | Vendors must demonstrate secure SDLC practices; require attestation per EO 14028 §4 |

### 4.3 Foreign Ownership, Control, or Influence (FOCI) Assessment

| Vendor | Country of Origin | FOCI Assessment | Risk | Mitigation |
|--------|------------------|-----------------|------|------------|
| vivo (BBK Electronics) — Device OEM | China | Chinese-headquartered; manufacturing in China; subject to Chinese national security/intelligence laws | HIGH | Firmware integrity verification; secure boot validation; purchase from authorized channels; ongoing monitoring for anomalous behavior; NDAA §889 review required |
| Google (Android AOSP) + vivo (Funtouch OS) — OS Vendor | USA / China | Google: US-based, publicly traded; vivo: Chinese-headquartered — Funtouch OS overlay adds China-origin code on top of AOSP | MODERATE | Android verified boot; AOSP source auditable; vivo overlay reviewed for data exfiltration; network monitoring for unauthorized telemetry |
| Qualcomm — Chipset Vendor (Snapdragon 720G) | USA | US-headquartered, publicly traded; fabrication at TSMC (Taiwan) and Samsung (South Korea) | LOW | Established US vendor; NIAP-evaluated chipsets in other product lines; baseband isolation enforced |
| [MDM Vendor — Not Currently Deployed] | N/A | No MDM solution currently deployed — CRITICAL GAP | CRITICAL | MDM deployment required before ATO; interim manual compliance checks |
| Peripheral Manufacturer(s) | [Varies] | To be assessed per authorized peripheral list | MODERATE | Only authorized peripherals permitted; assessment required before addition to approved list |

> Components from prohibited vendors (per NDAA §889, Executive Orders on ICT supply chain) are excluded.

---

## 5. VENDOR SECURITY REQUIREMENTS

### 5.1 Contractual Requirements (all critical suppliers)

1. Security incident notification within 72 hours
2. Right to audit security practices
3. Compliance with NIST Cybersecurity Framework
4. Annual SOC 2 Type II report (or equivalent)
5. Vulnerability disclosure program
6. Secure development lifecycle attestation (per EO 14028)
7. SBOM provided for software deliverables
8. Notification of ownership changes (FOCI relevance)
9. Notification of end-of-life/end-of-support decisions with 12-month advance notice
10. Data handling requirements for any vendor access to Federal data

---

## 6. SUPPLY CHAIN INCIDENT RESPONSE

| Scenario | Response |
|----------|----------|
| Compromised OS update | Halt auto-update via MDM; assess impact; roll back if possible; notify FedRAMP |
| Counterfeit hardware detected | Quarantine device; forensic analysis; replace; notify supply chain authorities |
| Vendor data breach | Assess exposure; rotate credentials; review audit logs; engage vendor IR |
| Malicious app discovered | Remove via MDM; assess data exposure; revoke app certificates; notify vendor |
| Peripheral firmware compromise | Disconnect peripheral; remote block; replace device; assess transferred data |
| Vendor bankruptcy/shutdown | Activate contingency: alternative vendor evaluation; extended support contract |

---

## 7. MONITORING AND REVIEW

| Activity | Frequency |
|----------|-----------|
| Critical supplier assessment review | Annually |
| FOCI assessment update | Annually |
| SBOM review (Federal apps) | At each app update |
| Threat intelligence (supply chain specific) | Continuous (via CISA feeds) |
| NDAA §889 prohibited component check | At each procurement |
| Vendor incident tracking | Continuous |
| Supply chain risk register update | Quarterly |

---

## 8. APPROVALS

| Role | Name | Signature | Date |
|------|------|-----------|------|
| System Owner | Hariharan | | March 10, 2026 |
| ISSO | | | |
| AO | | | |
| Procurement Officer | | | |

---

*End of Document 18 — Supply Chain Risk Management Plan*
