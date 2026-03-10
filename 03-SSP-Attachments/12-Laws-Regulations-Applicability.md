# SSP ATTACHMENT: LAWS & REGULATIONS APPLICABILITY DOCUMENT

## FedRAMP Authorization Package — Document 12 of 28

| Field | Value |
|-------|-------|
| **Document Title** | Laws & Regulations Applicability |
| **Information System Name** | Mobile Device Information System (MDIS) |
| **System Identifier** | MDIS-HIGH-2026-001 |
| **Date** | March 10, 2026 |
| **Version** | 1.0 |

---

## 1. PURPOSE

This document identifies all Federal laws, regulations, executive orders, directives, policies, and standards applicable to the MDIS, and describes how the system addresses each requirement.

---

## 2. APPLICABLE LAWS AND REGULATIONS

### 2.1 Federal Laws

| # | Law | Citation | Applicability | MDIS Compliance |
|---|-----|----------|---------------|-----------------|
| 1 | **Federal Information Security Modernization Act (FISMA) 2014** | 44 U.S.C. §3551-3558 | Requires Federal agencies to implement information security programs | MDIS implements NIST SP 800-53 Rev 5 HIGH baseline controls |
| 2 | **FedRAMP Authorization Act** | P.L. 117-263 §5921-5935 (FY2023 NDAA) | Codifies FedRAMP program; requires authorization for cloud services | MDIS follows FedRAMP authorization process |
| 3 | **Privacy Act of 1974** | 5 U.S.C. §552a | Protects PII in Federal records | PII encrypted, access controlled, audit logged; PIA conducted |
| 4 | **E-Government Act of 2002** | P.L. 107-347 | Requires privacy impact assessments | PIA/PTA conducted (Document 19) |
| 5 | **Clinger-Cohen Act (ITMRA) 1996** | 40 U.S.C. §11101-11704 | IT management and capital planning | System included in agency IT portfolio |
| 6 | **Computer Fraud and Abuse Act** | 18 U.S.C. §1030 | Criminalizes unauthorized access | Access controls, MFA, audit logging; warning banner displayed |
| 7 | **Federal Records Act** | 44 U.S.C. Chapters 21, 29, 31, 33 | Requires proper records management | Federal data managed per records retention schedules |
| 8 | **Paperwork Reduction Act** | 44 U.S.C. Chapter 35 | Information collection requirements | Applicable if system collects public information |

### 2.2 Executive Orders

| # | Executive Order | Date | Applicability | MDIS Compliance |
|---|----------------|------|---------------|-----------------|
| 1 | **EO 14028 — Improving the Nation's Cybersecurity** | May 12, 2021 | Zero Trust architecture, supply chain security, MFA, encryption, endpoint detection | Zero trust principles applied; MFA enforced; FIPS 140-3 encryption; MTD deployed; SBOM requirements for software |
| 2 | **EO 13800 — Strengthening Cybersecurity of Federal Networks** | May 11, 2017 | Risk management, NIST CSF alignment | Annual risk assessments; NIST CSF alignment documented |
| 3 | **EO 14110 — Safe, Secure, and Trustworthy AI** | October 30, 2023 | AI safety (if AI used in applications) | Applicable if Federal apps use AI/ML; impact assessed |

### 2.3 OMB Memoranda and Circulars

| # | Directive | Applicability | MDIS Compliance |
|---|-----------|---------------|-----------------|
| 1 | **OMB Circular A-130** — Managing Information as a Strategic Resource | Overall IT security and privacy management framework | SSP, POA&M, Continuous Monitoring per A-130 |
| 2 | **OMB M-22-09** — Moving the U.S. Government Toward Zero Trust | Zero Trust Architecture requirements | Device verification, application-level authentication, encrypted communications, least privilege |
| 3 | **OMB M-21-31** — Improving Federal Government's Investigative and Remediation Capabilities | Event logging requirements (EL1/2/3) | Comprehensive audit logging at EL3 (highest tier) per maturity model |
| 4 | **OMB M-17-12** — Preparing for and Responding to a Breach of PII | Breach notification requirements | Incident response plan includes PII breach procedures; notification within 72 hours |
| 5 | **OMB M-19-17** — Enabling Mission Delivery through Improved Identity, Credential, and Access Management | Identity and access management | IAL3/AAL3/FAL3 per Digital Identity Worksheet |
| 6 | **OMB M-23-22** — Implementation Guidance for TIC 3.0 | Trusted Internet Connections | VPN through TIC 3.0 compliant gateway; mobile-specific TIC use case applied |

### 2.4 NIST Standards and Guidelines

| # | Publication | Applicability | MDIS Implementation |
|---|-----------|---------------|---------------------|
| 1 | **FIPS 199** | Security categorization | Categorized at HIGH (Document 1) |
| 2 | **FIPS 200** | Minimum security requirements | HIGH baseline controls implemented |
| 3 | **FIPS 140-3** | Cryptographic module validation | All crypto modules FIPS 140-3 validated |
| 4 | **FIPS 201-3** | Personal Identity Verification | PIV/derived PIV credentials used for authentication |
| 5 | **NIST SP 800-37 Rev 2** | Risk Management Framework | RMF steps followed for authorization |
| 6 | **NIST SP 800-53 Rev 5** | Security and privacy controls | HIGH baseline control set implemented |
| 7 | **NIST SP 800-53A Rev 5** | Assessing security controls | 3PAO assessment methodology |
| 8 | **NIST SP 800-60 Vol I/II** | Information type categorization | Information types mapped per SP 800-60 |
| 9 | **NIST SP 800-63-3 (A/B/C)** | Digital identity guidelines | IAL3, AAL3, FAL3 (Document 3) |
| 10 | **NIST SP 800-88 Rev 1** | Media sanitization | Purge/Clear procedures for mobile device |
| 11 | **NIST SP 800-124 Rev 2** | Mobile device security | Primary mobile security guidance applied |
| 12 | **NIST SP 800-30 Rev 1** | Risk assessment methodology | Annual risk assessments conducted |
| 13 | **NIST SP 800-34 Rev 1** | Contingency planning | ISCP developed (Document 16) |
| 14 | **NIST SP 800-61 Rev 2** | Incident handling | IRP developed (Document 15) |
| 15 | **NIST SP 800-128** | Configuration management | CM Plan developed (Document 14) |
| 16 | **NIST SP 800-137** | Continuous monitoring | ConMon strategy (Document 17) |
| 17 | **NIST SP 800-157** | Derived PIV credentials | Derived PIV on mobile device per SP 800-157 |
| 18 | **NIST SP 800-161 Rev 1** | Supply chain risk management | SCRM Plan developed (Document 18) |
| 19 | **NIST SP 800-171 Rev 3** | CUI protection | CUI handling controls applied to Federal data |
| 20 | **NIST Cybersecurity Framework (CSF) 2.0** | Overall cybersecurity framework | System mapped to CSF functions |

### 2.5 CISA and Federal Directives

| # | Directive | Applicability | MDIS Compliance |
|---|-----------|---------------|-----------------|
| 1 | **BOD 22-01** — Reducing Significant Risk of Known Exploited Vulnerabilities | Patch known exploited vulnerabilities | KEV catalog monitored; patches deployed within required timelines |
| 2 | **BOD 23-01** — Improving Asset Visibility and Vulnerability Detection | Asset discovery and vulnerability scanning | Device inventoried; continuous vulnerability scanning via MDM/MTD |
| 3 | **BOD 18-01** — Enhance Email and Web Security | HTTPS, DMARC, STARTTLS | HTTPS enforced; email via approved client with DMARC |
| 4 | **ED 24-01** — Mitigate Ivanti Vulnerabilities | Specific product vulnerabilities | Applicable if Ivanti MDM used; otherwise N/A |

### 2.6 DISA STIGs and CIS Benchmarks

| # | Standard | Applicability |
|---|----------|---------------|
| 1 | **DISA STIG — Apple iOS/iPadOS** | If iOS device — mandatory configuration baseline |
| 2 | **DISA STIG — Samsung Android with Knox** | If Samsung device — mandatory configuration baseline |
| 3 | **DISA STIG — Google Android** | If Google Pixel device — mandatory configuration baseline |
| 4 | **CIS Benchmark — Apple iOS** | Supplemental hardening guidance |
| 5 | **CIS Benchmark — Google Android** | Supplemental hardening guidance |
| 6 | **DISA STIG — Mobile Device Management** | MDM configuration requirements |

### 2.7 FedRAMP-Specific Requirements

| # | Document | Applicability |
|---|----------|---------------|
| 1 | FedRAMP Security Assessment Framework (SAF) | Overall FedRAMP process |
| 2 | FedRAMP HIGH Baseline (Rev 5) | Control selection |
| 3 | FedRAMP Continuous Monitoring Strategy Guide | Ongoing monitoring requirements |
| 4 | FedRAMP Incident Communications Procedures | Incident reporting |
| 5 | FedRAMP POA&M Management Guide | Vulnerability tracking |
| 6 | FedRAMP Authorization Boundary Guidance | Boundary definition |
| 7 | FedRAMP Significant Change Request Process | Change management |

---

## 3. COMPLIANCE MAPPING SUMMARY

| Category | Total Applicable | Fully Addressed | Partially Addressed | Planned |
|----------|-----------------|----------------|-------------------|---------|
| Federal Laws | 8 | 8 | 0 | 0 |
| Executive Orders | 3 | 3 | 0 | 0 |
| OMB Memoranda | 6 | 5 | 1 | 0 |
| NIST Standards | 20 | 18 | 2 | 0 |
| CISA Directives | 4 | 3 | 1 | 0 |
| DISA STIGs | 6 | 5 | 1 | 0 |
| FedRAMP Documents | 7 | 7 | 0 | 0 |
| **TOTAL** | **54** | **49** | **5** | **0** |

---

## 4. APPROVALS

| Role | Name | Signature | Date |
|------|------|-----------|------|
| System Owner | | | |
| ISSO | | | |
| Legal Counsel | | | |

---

*End of Document 12 — Laws & Regulations Applicability*
