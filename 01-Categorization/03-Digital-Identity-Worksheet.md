# DIGITAL IDENTITY WORKSHEET

## FedRAMP Authorization Package — Document 3 of 28

| Field | Value |
|-------|-------|
| **Document Title** | Digital Identity Worksheet |
| **Information System Name** | Mobile Device Information System (MDIS) |
| **System Identifier** | MDIS-HIGH-2026-001 |
| **Applicable Standards** | NIST SP 800-63-3, NIST SP 800-63A, 800-63B, 800-63C |
| **Date** | March 10, 2026 |
| **Version** | 1.0 |

---

## 1. PURPOSE

This Digital Identity Worksheet determines the appropriate Identity Assurance Level (IAL), Authenticator Assurance Level (AAL), and Federation Assurance Level (FAL) for the Mobile Device Information System (MDIS) per NIST SP 800-63-3 Digital Identity Guidelines.

Given the MDIS operates at FedRAMP HIGH and handles sensitive Federal data, digital identity requirements must match the risk level.

---

## 2. SYSTEM IDENTITY CONTEXT

### 2.1 Users and Roles

| Role | Description | Access Level | Authentication Required |
|------|-------------|-------------|----------------------|
| **System Owner/Operator** | Primary user of the mobile device | Full administrative access to device and applications | MFA (biometric + PIN + certificate) |
| **Application User** | User accessing Federal data through mobile apps | Application-level access to Federal data | MFA (per application) |
| **Peripheral Device Operator** | Person operating connected devices receiving data | Receive-only access to transferred data | Device authentication + user PIN |
| **MDM Administrator** | Remote administrator managing device policy | Remote policy enforcement | PIV/CAC or equivalent |
| **Incident Responder** | Personnel responding to security events | Remote wipe / lock capability | MFA + role-based authorization |

### 2.2 Transactions Requiring Identity Verification

| # | Transaction | Description | Risk if Compromised |
|---|------------|-------------|-------------------|
| 1 | Device unlock | Unlocking the mobile phone for use | Full device access; exposure of all HIGH data |
| 2 | Federal data download | Authenticating to Federal data source | Unauthorized access to HIGH-sensitivity data |
| 3 | Application launch | Opening Federal data processing applications | Unauthorized data processing/modification |
| 4 | Data transfer initiation | Initiating transfer to connected peripherals | Unauthorized data exfiltration |
| 5 | MDM enrollment | Enrolling device into management platform | Rogue device on managed infrastructure |
| 6 | Remote wipe/lock | Emergency device sanitization | Availability impact or failed sanitization |

---

## 3. IDENTITY ASSURANCE LEVEL (IAL) DETERMINATION

### 3.1 IAL Decision Matrix

Per NIST SP 800-63-3 §5.3, IAL selection is based on the risk of identity proofing failures:

| Question | Answer | Rationale |
|----------|--------|-----------|
| Are there any personal data made accessible by this system? | **YES** | Federal HIGH data may include PII |
| Could a failure in identity proofing cause harm to a Federal agency or the public? | **YES** | Unauthorized access to HIGH data = severe/catastrophic impact |
| Is the system accessible to the general public? | **NO** | Restricted to authorized Federal personnel |
| Does the transaction require the individual to be uniquely identified? | **YES** | Each operator must be individually accountable |
| Is there a requirement to link the digital identity to a specific physical person? | **YES** | Audit trail and accountability requirements |
| What is the potential impact of an identity proofing failure? | **HIGH** | Catastrophic impact per FIPS 199 |

### 3.2 IAL Determination

| IAL Level | Description | Applicable? |
|-----------|-------------|------------|
| IAL1 | Self-asserted identity; no proofing required | ☐ No — Insufficient for HIGH |
| IAL2 | Remote or in-person proofing; evidence required | ☐ No — Insufficient for HIGH |
| **IAL3** | **In-person proofing required; verified against authoritative source** | **☒ Yes — Required for HIGH baseline** |

> **Selected: IAL3** — In-person identity proofing with physical verification of identity evidence against issuing sources. Required because the system processes HIGH-impact Federal data and individual accountability is mandated.

### 3.3 IAL3 Requirements for MDIS

| Requirement | Implementation |
|-------------|---------------|
| In-person identity proofing | Government-issued PIV/CAC credential issuance process |
| Two or more forms of SUPERIOR or STRONG evidence | Government photo ID + fingerprint + authoritative database verification |
| Address confirmation | Not applicable (mobile system); organizational affiliation verified instead |
| Biometric capture | Fingerprint and/or facial image captured during proofing, stored on PIV/CAC |
| Proofing conducted by trained operator | Identity proofing performed by authorized Federal registrar |

---

## 4. AUTHENTICATOR ASSURANCE LEVEL (AAL) DETERMINATION

### 4.1 AAL Decision Matrix

Per NIST SP 800-63-3 §5.4, AAL selection is based on the risk of authentication failures:

| Question | Answer | Rationale |
|----------|--------|-----------|
| What is the potential impact of an authentication error? | **HIGH** | Unauthorized access to HIGH-baseline Federal data |
| Could a compromised session cause serious damage? | **YES** | Data exfiltration, modification, or unauthorized transfer |
| Is phishing resistance required? | **YES** | HIGH baseline requires phishing-resistant authenticators |
| Are hardware-based authenticators required? | **YES** | Required for FedRAMP HIGH |
| Is verifier impersonation resistance required? | **YES** | Prevents man-in-the-middle attacks on authentication |

### 4.2 AAL Determination

| AAL Level | Description | Applicable? |
|-----------|-------------|------------|
| AAL1 | Single-factor authentication | ☐ No — Insufficient for HIGH |
| AAL2 | Multi-factor authentication | ☐ No — Insufficient for HIGH |
| **AAL3** | **Multi-factor with hardware-based verifier impersonation resistant authenticator** | **☒ Yes — Required for HIGH baseline** |

> **Selected: AAL3** — Hardware-backed multi-factor authentication with verifier impersonation resistance.

### 4.3 AAL3 Requirements for MDIS

| Requirement | Implementation on Mobile Device |
|-------------|-------------------------------|
| Multi-factor authentication | Something you have (device/PIV) + Something you are (biometric) + Something you know (PIN) |
| Hardware-based authenticator | Device QSEE TEE (Qualcomm TrustZone, Keymaster v1) + UICC SE; or external PIV/CAC via **USB reader** (NO NFC on vivo V2025) |
| Verifier impersonation resistance | Certificate-based mutual TLS authentication; FIDO2/WebAuthn |
| Phishing resistance | Hardware-bound credentials that cannot be replayed |
| Reauthentication | Maximum 15-minute inactivity timeout for HIGH |
| Session binding | Cryptographic session tokens bound to authenticator |

### 4.4 Mobile-Specific Authentication Architecture

```
+----------------------------------+
|  MOBILE DEVICE AUTHENTICATION    |
|                                  |
|  Factor 1: Device Possession     |
|  (Hardware TEE / Secure Element) |
|                                  |
|  Factor 2: Biometric             |
|  (Fingerprint / Face ID)         |
|                                  |
|  Factor 3: Knowledge             |
|  (PIN / Passphrase)              |
|                                  |
|  + External PIV/CAC via USB   |
|  (NFC NOT available on device) |
+----------------------------------+
          |
          v
+----------------------------------+
|  AUTHENTICATION VERIFICATION     |
|  - Mutual TLS with Federal       |
|    data source                   |
|  - Certificate chain validation  |
|  - OCSP/CRL checking             |
+----------------------------------+
```

---

## 5. FEDERATION ASSURANCE LEVEL (FAL) DETERMINATION

### 5.1 FAL Decision Matrix

Per NIST SP 800-63-3 §5.5, FAL selection depends on whether federated identity is used:

| Question | Answer | Rationale |
|----------|--------|-----------|
| Does the system use federated identity assertions? | **YES** | Mobile device authenticates to external Federal data sources |
| What is the sensitivity of the data accessed via federation? | **HIGH** | HIGH-baseline Federal information |
| Is there a requirement for holder-of-key assertions? | **YES** | Prevent assertion replay and misuse |
| Could a compromised assertion grant access to HIGH data? | **YES** | Direct access to mission-critical data |

### 5.2 FAL Determination

| FAL Level | Description | Applicable? |
|-----------|-------------|------------|
| FAL1 | Bearer assertions; signed | ☐ No — Insufficient for HIGH |
| FAL2 | Holder-of-key assertions; signed and encrypted | ☐ No — Insufficient for HIGH |
| **FAL3** | **Holder-of-key assertions with cryptographic authentication of the subscriber** | **☒ Yes — Required for HIGH baseline** |

> **Selected: FAL3** — Assertions must be holder-of-key, signed, encrypted, and the subscriber must demonstrate possession of the referenced key.

### 5.3 FAL3 Requirements for MDIS

| Requirement | Implementation |
|-------------|---------------|
| Assertion signing | SAML assertions signed with IdP private key; OIDC tokens signed (JWS) |
| Assertion encryption | Assertions encrypted to the RP (mobile device); JWE for OIDC |
| Holder-of-key | Assertion references a key held by the subscriber (in device TEE/SE) |
| Key proof of possession | Mobile device proves possession of bound key during assertion presentation |
| Assertion lifetime | Maximum 5-minute assertion validity |
| Audience restriction | Assertions scoped to specific relying party |

---

## 6. DIGITAL IDENTITY SUMMARY

### 6.1 Final Determination

| Assurance Level | Selected Level | Justification |
|----------------|---------------|---------------|
| **Identity Assurance Level (IAL)** | **IAL3** | HIGH-impact data requires in-person proofing with authoritative verification |
| **Authenticator Assurance Level (AAL)** | **AAL3** | HIGH-impact data requires hardware-backed MFA with phishing resistance |
| **Federation Assurance Level (FAL)** | **FAL3** | HIGH-impact federated access requires holder-of-key encrypted assertions |

### 6.2 Combined Requirement on Mobile Device

```
+---------+-----+-----+-----+
|         | IAL | AAL | FAL |
+---------+-----+-----+-----+
| Level   |  3  |  3  |  3  |
+---------+-----+-----+-----+
| FedRAMP HIGH requires maximum assurance across all three dimensions |
+-----------------------------------------------------------------+
```

### 6.3 Mobile Implementation Summary

| Component | Technology |
|-----------|-----------|
| Identity Proofing | In-person PIV/CAC issuance through Federal registrar |
| Primary Authenticator | PIV/CAC smart card via NFC + device biometric + PIN |
| Backup Authenticator | FIDO2 hardware security key (USB-C) |
| Federation Protocol | SAML 2.0 or OIDC with holder-of-key extension |
| Cryptographic Module | Device TEE/SE (FIPS 140-3 validated) |
| Session Management | 15-minute inactivity timeout; 12-hour maximum session |

---

## 7. APPROVALS

| Role | Name | Signature | Date |
|------|------|-----------|------|
| **System Owner** | | | |
| **ISSO** | | | |
| **Authorizing Official** | | | |

---

## 8. REFERENCES

1. NIST SP 800-63-3 — *Digital Identity Guidelines* (June 2017, updated March 2020)
2. NIST SP 800-63A — *Enrollment and Identity Proofing* (June 2017)
3. NIST SP 800-63B — *Authentication and Lifecycle Management* (June 2017)
4. NIST SP 800-63C — *Federation and Assertions* (June 2017)
5. FIPS 201-3 — *Personal Identity Verification (PIV) of Federal Employees and Contractors*
6. FedRAMP Digital Identity Requirements
7. NIST SP 800-157 — *Guidelines for Derived PIV Credentials*
8. CISA Trusted Internet Connections (TIC) 3.0

---

*End of Document 3 — Digital Identity Worksheet*
