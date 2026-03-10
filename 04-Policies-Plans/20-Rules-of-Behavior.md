# RULES OF BEHAVIOR (RoB)

## FedRAMP Authorization Package — Document 20 of 28

| Field | Value |
|-------|-------|
| **Document Title** | Rules of Behavior for Mobile Device Information System Users |
| **Information System Name** | Mobile Device Information System (MDIS) |
| **System Identifier** | MDIS-HIGH-2026-001 |
| **Date** | March 10, 2026 |
| **Version** | 1.0 |
| **Reference** | NIST SP 800-53 Rev 5 PL-4, OMB Circular A-130, FedRAMP Requirements |

---

## 1. PURPOSE

This document establishes the rules of behavior (acceptable use policy) for all individuals authorized to operate or interact with the Mobile Device Information System (MDIS). All users must read, understand, acknowledge, and sign these rules before being granted access to the system. Re-acknowledgment is required annually or when rules are updated.

---

## 2. APPLICABILITY

These rules apply to:
- Federal employees assigned an MDIS-enrolled mobile device
- Contractors authorized to use an MDIS-enrolled mobile device
- Any individual performing maintenance or administration on MDIS devices

---

## 3. SYSTEM DESCRIPTION

MDIS is a FedRAMP HIGH-authorized mobile phone system that downloads, processes, and transfers Federal data classified at the HIGH impact level. The system includes the mobile device, its operating system, installed applications within the secure work profile, connected peripherals, and all security agents (MDM, MTD, VPN, DLP).

---

## 4. GENERAL RULES OF BEHAVIOR

### 4.1 Authorized Use

| # | Rule |
|---|------|
| G-1 | The MDIS device is a Federal information system. All use is subject to monitoring, recording, and auditing. |
| G-2 | The device shall only be used for authorized Federal purposes and limited, incidental personal use as permitted by agency policy. |
| G-3 | Users must not have an expectation of privacy when using the MDIS device for any purpose. |
| G-4 | All Federal data processing must occur within the secure work profile / managed container. |
| G-5 | Users must not attempt to circumvent, disable, or modify any security controls on the device. |
| G-6 | Users must comply with all applicable Federal laws, regulations, and agency policies. |

### 4.2 Authentication and Access

| # | Rule |
|---|------|
| A-1 | Users must authenticate using their PIV/CAC credential plus biometric or PIN at every device unlock. |
| A-2 | Users must never share their device PIN, password, or authentication credentials with any other individual. |
| A-3 | Users must never allow another individual to use their enrolled MDIS device. |
| A-4 | Users must lock the device immediately when leaving it unattended, even momentarily. |
| A-5 | Users must not disable the automatic screen lock (configured at ≤ 5 minutes). |
| A-6 | Users must report suspected credential compromise immediately to the ISSO and agency SOC. |

### 4.3 Data Handling

| # | Rule |
|---|------|
| D-1 | Federal data must not be copied, moved, or shared from the work profile to the personal profile. |
| D-2 | Federal data must not be transferred to unauthorized devices, systems, accounts, or cloud services. |
| D-3 | Data transfers to connected peripherals are permitted ONLY to devices on the authorized peripheral list and ONLY via approved encrypted protocols. |
| D-4 | Users must not take screenshots or screen recordings of Federal data unless explicitly authorized for mission purposes. |
| D-5 | Users must not print Federal HIGH data from the mobile device unless approved by the data owner and using an authorized printer. |
| D-6 | Users must not use personal email, messaging apps, or social media to transmit Federal data. |
| D-7 | Users must verify the identity of the connected peripheral device before initiating any data transfer. |
| D-8 | Users must not store Federal data on removable media (e.g., SD cards) unless the media is FIPS 140-3 encrypted and agency-authorized. |

### 4.4 Physical Security

| # | Rule |
|---|------|
| P-1 | The MDIS device must be kept in the user's physical possession or stored in a locked container or secure area at all times. |
| P-2 | The device must not be left unattended in public places, vehicles (visible), hotel rooms (unsecured), or other non-secure locations. |
| P-3 | Users traveling internationally must obtain prior written approval and follow agency international travel security procedures. |
| P-4 | Users must immediately report a lost or stolen device to the ISSO and agency SOC (see Section 7). |
| P-5 | Users must not allow unauthorized individuals to physically handle the device. |
| P-6 | Users must protect the device screen from visual observation (shoulder surfing) when handling Federal data in public or shared spaces. |

### 4.5 Software and Configuration

| # | Rule |
|---|------|
| S-1 | Users must not install unapproved applications on the device. Only applications approved by the Configuration Control Board (CCB) may be installed. |
| S-2 | Users must not jailbreak, root, or otherwise modify the device operating system. |
| S-3 | Users must not disable, uninstall, or interfere with the MDM agent, MTD agent, VPN client, or any security software. |
| S-4 | Users must accept and install security updates when prompted by the MDM system. Updates must not be deferred beyond the agency-defined window (24 hours for critical; 72 hours for routine). |
| S-5 | Users must not modify device security settings including VPN configuration, Wi-Fi security settings, Bluetooth security settings, or DLP policies. |
| S-6 | Users must not connect the device to unapproved USB 2.0 Micro-USB accessories, charging stations, or computers (no public USB charging). The vivo V2025 uses a **USB 2.0 Micro-USB** port — only authorized Micro-USB cables and accessories are permitted. |

### 4.6 Network and Connectivity

| # | Rule |
|---|------|
| N-1 | The VPN must be active at all times when accessing Federal data. Users must not disable the always-on VPN. |
| N-2 | Users must not connect to untrusted or open Wi-Fi networks. Only agency-approved Wi-Fi networks or cellular data (with VPN) are permitted. |
| N-3 | Users must not enable Wi-Fi hotspot / tethering unless explicitly authorized by the ISSO. |
| N-4 | Users must not pair the device with unauthorized Bluetooth devices. Only peripherals on the authorized list are permitted. |
| N-5 | ~~NFC~~ — **Not applicable.** The vivo V2025 does not have NFC hardware. No NFC-based data transfers are possible on this device. |

### 4.7 Connected Peripherals

| # | Rule |
|---|------|
| C-1 | Only peripherals listed on the MDIS Authorized Peripheral List may be connected to the device. |
| C-2 | Users must verify the peripheral identity (device name, pairing code) before accepting a connection. |
| C-3 | Users must disconnect peripherals when not actively in use. |
| C-4 | Users must report any unexpected peripheral behavior (unsolicited pairing requests, unusual data transfer, device malfunction) to the ISSO immediately. |
| C-5 | Users must ensure connected peripherals are physically secured to the same standard as the mobile device. |

---

## 5. PROHIBITED ACTIVITIES

The following activities are strictly prohibited:

| # | Prohibited Activity |
|---|-------------------|
| X-1 | Processing classified (SECRET/TOP SECRET) information on the MDIS device |
| X-2 | Storing or transmitting passwords, PINs, or cryptographic keys in plaintext |
| X-3 | Using the device for illegal activities, harassment, or viewing prohibited content |
| X-4 | Attempting to access systems or data beyond authorized privileges |
| X-5 | Sharing the device with unauthorized individuals |
| X-6 | Disabling or tampering with security controls, MDM agent, or audit logging |
| X-7 | Connecting to personal cloud storage (iCloud, Google Drive, Dropbox, etc.) from the work profile |
| X-8 | Using personal VPN services or proxy services |
| X-9 | Performing vulnerability scanning, penetration testing, or security testing against any system from the device (unless explicitly authorized in writing) |
| X-10 | Transmitting Federal data via SMS, MMS, or personal messaging applications |
| X-11 | Removing SIM card or eSIM profiles without ISSO authorization |
| X-12 | Attempting to recover deleted data from the device |

---

## 6. MONITORING AND PRIVACY NOTICE

### 6.1 Monitoring Statement

By using this device, you consent to the following:

- **All activity on this device is subject to monitoring, recording, and auditing** — including but not limited to: application usage, network connections, data access, data transfers, location (for security geofencing), authentication events, and configuration changes.
- The MDM system continuously monitors device compliance status including OS version, security patch level, installed applications, jailbreak/root detection, and security agent status.
- Audit logs are transmitted to the Federal SIEM system for analysis and retention.
- In the event of a security incident, the full contents of the device may be forensically examined.

### 6.2 Privacy Statement

- **Users have no expectation of privacy** when using this Federal information system.
- Personal activities conducted on the device (personal profile, if permitted by agency) may be incidentally captured by security monitoring.
- Biometric templates used for authentication are stored exclusively in the device's Trusted Execution Environment (TEE) or Secure Element (SE) and are never transmitted off-device.
- Location data is collected only for security geofencing purposes and is retained for 90 days.
- Refer to Document 19 (Privacy Impact Assessment) for full privacy details.

---

## 7. INCIDENT REPORTING REQUIREMENTS

Users must immediately report the following events:

| Event | Reporting Timeline | Report To |
|-------|-------------------|-----------|
| Lost or stolen device | Within 1 hour | ISSO + Agency SOC + Supervisor |
| Suspected compromise or malware | Within 1 hour | ISSO + Agency SOC |
| Unauthorized data disclosure | Within 1 hour | ISSO + Agency SOC + Data Owner |
| Suspicious peripheral behavior | Within 4 hours | ISSO |
| Failed authentication attempts (not self-caused) | Within 4 hours | ISSO |
| Physical damage to device | Within 24 hours | ISSO + Property Management |
| Observation of unusual device behavior | Within 4 hours | ISSO |
| Security update failure | Within 24 hours | ISSO / Help Desk |

### 7.1 Reporting Contact Information

| Contact | Method | Detail |
|---------|--------|--------|
| ISSO | Email / Phone | [ISSO contact information] |
| Agency SOC | Phone (24/7) | [SOC phone number] |
| Help Desk | Phone / Email | [Help desk contact information] |
| Supervisor | Per agency directory | [Supervisor contact information] |

---

## 8. CONSEQUENCES OF NON-COMPLIANCE

Violations of these Rules of Behavior may result in one or more of the following actions:

1. Verbal or written warning
2. Temporary suspension of MDIS access
3. Permanent revocation of MDIS access
4. Remote wipe of the device
5. Confiscation of the device for forensic investigation
6. Administrative disciplinary action (including termination)
7. Criminal prosecution under applicable Federal law (18 U.S.C. § 1030, Computer Fraud and Abuse Act; other applicable statutes)
8. Civil liability for damages resulting from policy violations

---

## 9. ACKNOWLEDGMENT AND SIGNATURE

### I have read, understand, and agree to comply with all Rules of Behavior stated in this document.

I understand that:
- The MDIS device is a Federal information system and all activity is monitored
- I have no expectation of privacy when using this device
- Violations may result in disciplinary action up to and including criminal prosecution
- I must report security incidents immediately per Section 7
- These rules will be reviewed and re-acknowledged annually

---

| Field | Detail |
|-------|--------|
| **User Name (Printed)** | Hariharan |
| **User Signature** | |
| **Date** | March 10, 2026 |
| **User Organization** | |
| **User Position / Title** | |
| **Employee ID / Badge Number** | |
| **Device IMEI / Serial Number** | |
| **ISSO Name (Printed)** | |
| **ISSO Signature** | |
| **Date** | |

---

## 10. ANNUAL RE-ACKNOWLEDGMENT LOG

| Date | User Signature | ISSO Signature | Version Acknowledged |
|------|---------------|----------------|---------------------|
| | | | 1.0 |
| | | | |
| | | | |

---

## 11. REVISION HISTORY

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2026-03-10 | ISSO | Initial version — updated for vivo V2025 (Hariharan); NFC N/A; USB 2.0 Micro-USB |

---

*End of Document 20 — Rules of Behavior*
