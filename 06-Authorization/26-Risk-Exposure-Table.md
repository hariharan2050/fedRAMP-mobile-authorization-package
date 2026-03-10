# RISK EXPOSURE TABLE

## FedRAMP Authorization Package — Document 26 of 28

| Field | Value |
|-------|-------|
| **Document Title** | Risk Exposure Table |
| **Information System Name** | Mobile Device Information System (MDIS) |
| **System Identifier** | MDIS-HIGH-2026-001 |
| **Date** | March 10, 2026 |
| **Version** | 1.0 |
| **Reference** | FedRAMP Risk Exposure Table Template, NIST SP 800-30 Rev 1, NIST SP 800-37 Rev 2 |

---

## 1. PURPOSE

This Risk Exposure Table aggregates all identified risks from the Security Assessment Report (SAR), vulnerability scans, penetration testing, and operational risk analysis to provide the Authorizing Official (AO) with a comprehensive view of the residual risk posture of the MDIS. This table supports the AO's risk-based authorization decision.

---

## 2. RISK SCORING METHODOLOGY

### 2.1 Likelihood Scale

| Level | Rating | Definition |
|-------|--------|-----------|
| 1 | Very Low | Threat is unlikely to exploit vulnerability; strong controls in place |
| 2 | Low | Threat could exploit vulnerability but probability is low |
| 3 | Moderate | Threat may exploit vulnerability; controls partially effective |
| 4 | High | Threat is likely to exploit vulnerability; controls insufficient |
| 5 | Very High | Threat exploitation is almost certain; no effective controls |

### 2.2 Impact Scale

| Level | Rating | Definition |
|-------|--------|-----------|
| 1 | Very Low | Negligible impact to operations, assets, or individuals |
| 2 | Low | Limited adverse effect; minor operational impact |
| 3 | Moderate | Serious adverse effect; significant operational impact |
| 4 | High | Severe adverse effect; major operational degradation |
| 5 | Very High | Catastrophic effect; inability to perform mission; grave harm to individuals |

### 2.3 Risk Level Matrix

| | Impact 1 | Impact 2 | Impact 3 | Impact 4 | Impact 5 |
|---|---------|---------|---------|---------|---------|
| **Likelihood 5** | Low | Moderate | High | Very High | Very High |
| **Likelihood 4** | Low | Moderate | High | High | Very High |
| **Likelihood 3** | Low | Low | Moderate | High | High |
| **Likelihood 2** | Very Low | Low | Low | Moderate | High |
| **Likelihood 1** | Very Low | Very Low | Low | Low | Moderate |

---

## 3. RISK EXPOSURE TABLE

### 3.1 Assessment-Derived Risks (SAR / Vulnerability Scan / Pen Test Findings)

> **Device:** vivo V2025 (2025T / PD2039F_EX), Serial: fc2014f4 | **Owner:** Hariharan | **Assessment Date:** March 10, 2026
> **Overall Risk Posture: CRITICAL / UNACCEPTABLE** — 6 Very High, 5 High, 7 Moderate risks. No enterprise security controls deployed.

| Risk ID | Source | Description | Threat Source | Vulnerability | Likelihood | Impact (C/I/A) | Risk Level | Mitigating Controls | Residual Risk | POA&M Ref | Status |
|---------|--------|-------------|--------------|--------------|-----------|----------------|-----------|--------------------|--------------|-----------|----|
| R-001 | SAR F-001 | **OS security patch 29 months old** — device vulnerable to all CVEs since Oct 2023 including critical RCE, privilege escalation, info disclosure | Remote attacker / malware / nation-state | Unpatched OS: Android 13 patch 2023-10-01, kernel 4.14.190 EOL, baseband unpatched | **5** | **5 (C/I/A)** | **Very High** | **NONE** — No MDM, no MTD, no VPN, no network segmentation | **Very High** | POA&M-0001 | Open |
| R-002 | SAR F-002 | **No MDM enrollment** — device completely unmanaged, no policy enforcement, no remote wipe, no compliance | Malware / insider / physical attacker | No device management — cannot enforce any security configuration | **5** | **5 (C/I/A)** | **Very High** | **NONE** — Device has no management agent of any kind | **Very High** | POA&M-0002 | Open |
| R-003 | SAR F-003 | **No VPN client** — all traffic traverses untrusted Airtel/BSNL LTE and WPA2-PSK Wi-Fi unencrypted | Network attacker / carrier / nation-state | No encrypted tunnel; all non-TLS traffic exposed to interception | **5** | **4 (C)** | **Very High** | **NONE** — No VPN installed; WPA2-PSK provides minimal protection | **Very High** | POA&M-0003 | Open |
| R-004 | SAR F-004 | **No FIPS 140-3 validated cryptography** — FBE AES-256-CTS and QSEE Keymaster v1 not FIPS certified | Sophisticated attacker | Non-validated crypto implementation may have exploitable weaknesses | **5** | **4 (C/I)** | **Very High** | FBE present but not FIPS-validated; QSEE TEE provides some protection | **High** | POA&M-0004 | Open |
| R-005 | SAR F-005 | **No NFC hardware** — PIV/CAC contactless authentication impossible; no phishing-resistant MFA | Phishing / credential theft | Cannot implement IA-2(12) contactless PIV; no hardware authenticator | **4** | **4 (C/I)** | **High** | Android biometrics available (fingerprint); software-based auth possible | **High** | POA&M-0005 | Open |
| R-006 | SAR F-006 | **No MTD/AV agent** — zero malware detection on device with 365 packages and flagged apps (Tor, free VPN) | Malware / social engineering / app-based attack | No scanning, no phishing protection, no network threat detection | **5** | **4 (C/I/A)** | **Very High** | **NONE** — Only Google Play Protect basic scanning (not enterprise-grade) | **Very High** | POA&M-0006 | Open |
| R-007 | SAR F-007 | **No DLP agent** — no data exfiltration controls via USB MTP, Bluetooth, email, cloud, or apps | Insider threat / malware | All data transfer channels unrestricted; no containerization | **4** | **4 (C)** | **High** | **NONE** — No work profile, no MDM restrictions, no DLP | **High** | POA&M-0007 | Open |
| R-008 | SAR F-008 | **No work profile** — Federal and personal data completely commingled; no boundary protection | Insider / malware / app-based | Zero data separation; any personal app can access all data | **5** | **4 (C/I)** | **Very High** | **NONE** — Android sandboxing provides minimal app-level isolation only | **Very High** | POA&M-0008 | Open |
| R-009 | SAR F-009 | **Unauthorized apps: Tor Browser, free VPN, DiskDigger** — high-risk apps enabling policy bypass and data recovery | App-based threat / insider | Tor enables unmonitorable browsing; free VPN may intercept traffic; DiskDigger recovers deleted data | **4** | **3 (C/I)** | **High** | **NONE** — No MDM app blocklist, no app vetting process | **High** | POA&M-0009 | Open |
| R-010 | SAR F-010 | **WPA2-PSK Wi-Fi** ("Airtel_hari_8080") — no enterprise authentication, susceptible to evil twin, KRACK | Network attacker / evil twin AP | PSK shared key, no 802.1X, no individual user authentication | **4** | **3 (C)** | **High** | **NONE** — No VPN to compensate; WPA2-PSK is only Wi-Fi option | **High** | POA&M-0010 | Open |
| R-011 | SAR F-011 | **No audit log forwarding to SIEM** — security events unmonitored, no alerting, no centralized retention | Attacker (any) | Cannot detect, investigate, or respond to security incidents on device | **4** | **4 (C/I/A)** | **High** | On-device logs exist but are not exported, monitored, or retained per policy | **High** | POA&M-0011 | Open |
| R-012 | SAR F-012 | **Storage 93% full** (128 GB) — may prevent patches, updates, log storage, and normal operation | Operational / attacker | Low storage may cause update failures, app crashes, log loss | **3** | **3 (A)** | **Moderate** | Device still operational; some free space remains (~9 GB) | **Moderate** | POA&M-0012 | Open |
| R-013 | SAR F-013 | **No StrongBox SE** — key material in QSEE TEE only, vulnerable to advanced physical/side-channel attacks | Sophisticated physical attacker | QSEE TEE provides protection but dedicated SE (StrongBox) absent | **2** | **4 (C)** | **Moderate** | QSEE TrustZone provides TEE protection; UICC SE for SIM-based keys | **Moderate** | POA&M-0013 | Open |
| R-014 | SAR F-014 | **Device not on NIAP PCL** — vivo V2025 has no Common Criteria evaluation against PP_MD | Compliance / certification gap | Cannot demonstrate CC-evaluated security posture | **3** | **3 (C/I)** | **Moderate** | Device has basic Android security features; vendor provides some hardening | **Moderate** | POA&M-0014 | Open |
| R-015 | SAR F-015 | **Unmanaged Bluetooth** (Classic + BLE) — no pairing restrictions, no peripheral whitelist, file transfer open | Proximity attacker / insider | Bluetooth discoverable, file transfer (OPP/FTP) unrestricted | **3** | **3 (C)** | **Moderate** | Proximity required for BT attacks; BLE has limited range | **Moderate** | POA&M-0015 | Open |
| R-016 | SAR F-016 | **USB MTP unrestricted** — any computer can browse/copy full device storage via Micro-USB | Physical attacker / insider | MTP mode exposes all files to connected computer | **3** | **3 (C)** | **Moderate** | Physical access required; device lock screen provides some protection | **Moderate** | POA&M-0016 | Open |
| R-017 | SAR F-017 | **Dual SIM DSDS uncontrolled** — Airtel + BSNL, no SIM management policy, no carrier restriction | Network attacker | Unmanaged SIM usage may bypass routing policies or monitoring | **3** | **3 (C)** | **Moderate** | Both carriers are legitimate Indian operators; VPN would cover (if installed) | **Moderate** | POA&M-0017 | Open |
| R-018 | SAR F-018 | **Legacy kernel 4.14** (EOL Jan 2024) — missing modern security hardening, no upstream patches | Remote / local attacker | Kernel-level CVEs unpatched; missing CFI, enhanced kASLR | **3** | **3 (C/I)** | **Moderate** | Android app sandboxing and SELinux provide some kernel exploit mitigation | **Moderate** | POA&M-0018 | Open |

---

## 4. RISK SUMMARY

### 4.1 Risk Distribution

| Risk Level | Count | Open | Mitigated/Accepted |
|-----------|-------|------|-------------------|
| Very High | **6** | **6** | 0 |
| High | **5** | **5** | 0 |
| Moderate | **7** | **7** | 0 |
| Low | 0 | 0 | 0 |
| Very Low | 0 | 0 | 0 |
| **Total** | **18** | **18** | **0** |

### 4.2 Residual Risk Distribution (after mitigations)

| Residual Risk Level | Count |
|--------------------|-------|
| Very High | **5** |
| High | **6** |
| Moderate | **7** |
| Low | 0 |
| Very Low | 0 |
| **Total** | **18** |

> **WARNING:** Zero risks have been mitigated or accepted. All 18 risks remain open with no compensating enterprise controls deployed.

### 4.3 Risk Trend

| Period | Total Risks | Very High | High | Moderate | Low/VLow |
|--------|------------|-----------|------|----------|----------|
| Initial Assessment (March 10, 2026) | 18 | 6 | 5 | 7 | 0 |
| Post-Remediation (projected — requires full POAM execution) | 18 | 0 | 0 | 3 | 15 |

---

## 5. OVERALL RISK STATEMENT

### 5.1 Aggregate Residual Risk: **CRITICAL / UNACCEPTABLE**

The MDIS deployed on vivo V2025 (Serial: fc2014f4, Owner: Hariharan) demonstrates a **critically deficient security posture** with **no enterprise security controls deployed**. The device lacks all fundamental FedRAMP HIGH requirements:

1. **No MDM enrollment** (R-002) — Device is completely unmanaged. Cannot enforce any security configuration, cannot remotely wipe, cannot monitor compliance. This is a prerequisite for nearly all other controls.
2. **Security patches 29 months old** (R-001) — Android 13 patch level 2023-10-01 with kernel 4.14.190 (EOL). Hundreds of known CVEs remain unpatched. vivo has likely discontinued support for V2025.
3. **No VPN** (R-003) — All network traffic traverses untrusted Airtel/BSNL LTE and WPA2-PSK Wi-Fi without encrypted tunnel overlay.
4. **No FIPS 140-3 cryptography** (R-004) — FBE AES-256-CTS and QSEE Keymaster v1 are not FIPS-validated.
5. **No MTD/AV** (R-006) — Zero malware detection on a device with 365 packages including flagged high-risk apps.
6. **No work profile** (R-008) — Federal and personal data are completely commingled with no boundary protection.

**Six (6) Very High risks and five (5) High risks remain completely unmitigated.** No compensating enterprise controls exist. The device presents an immediate and unacceptable risk to Federal HIGH baseline data.

### 5.2 Risk Acceptance Recommendation

The residual risk level is **UNACCEPTABLE** for any Federal authorization. **The Authorizing Official should DENY authorization (DATO)** until:

1. All 6 Critical POA&M items (0001-0004, 0006, 0008) are fully remediated and verified — **30-day deadline: April 9, 2026**
2. All 5 High POA&M items (0005, 0007, 0009-0011) are remediated — **60-day deadline: May 9, 2026**
3. All 7 Moderate POA&M items (0012-0018) are remediated or have approved deviation requests — **90-day deadline: June 8, 2026**
4. A complete 3PAO re-assessment is conducted after all Critical and High items are remediated
5. **Device replacement should be strongly considered** given: no NFC, no StrongBox, no NIAP certification, end-of-life kernel, and likely discontinued OEM support

**No residual risks are formally accepted at this time.**

---

## 6. APPROVALS

| Role | Name | Signature | Date |
|------|------|-----------|------|
| System Owner | | | |
| ISSO | | | |
| 3PAO Lead Assessor (concurrence) | | | |
| AO | | | |

---

*End of Document 26 — Risk Exposure Table*
