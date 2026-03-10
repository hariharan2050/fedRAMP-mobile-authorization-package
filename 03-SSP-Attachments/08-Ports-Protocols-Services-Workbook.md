# SSP ATTACHMENT: PORTS, PROTOCOLS & SERVICES (PPS) WORKBOOK

## FedRAMP Authorization Package — Document 8 of 28

| Field | Value |
|-------|-------|
| **Document Title** | Ports, Protocols & Services Workbook |
| **Information System Name** | Mobile Device Information System (MDIS) |
| **System Identifier** | MDIS-HIGH-2026-001 |
| **Date** | March 10, 2026 |
| **Version** | 1.0 |

---

## 1. PURPOSE

This workbook documents all ports, protocols, and services used by the MDIS, categorizing them by direction, encryption status, and business justification. This is required for FedRAMP authorization boundary documentation.

---

## 2. PORTS, PROTOCOLS & SERVICES INVENTORY

### 2.1 WAN/Internet Communications (via VPN)

| # | Port | Protocol | Transport | Service | Direction | Encryption | FIPS Validated | Used By | Justification | Status |
|---|------|----------|-----------|---------|-----------|-----------|---------------|---------|---------------|--------|
| 1 | 443 | HTTPS | TCP/TLS 1.3 | Federal Data API | Outbound | AES-256-GCM | Yes (FIPS 140-3) | Federal App 1 | Download HIGH Federal data from authorized source | Approved |
| 2 | 8443 | HTTPS | TCP/TLS 1.3 | Application API | Outbound | AES-256-GCM | Yes | Federal App 2, 3 | Application-specific data access | Approved |
| 3 | 443 | HTTPS | TCP/TLS 1.3 | MDM Communication | Bidirectional | AES-256-GCM | Yes | MDM Agent | Device management, policy enforcement | Approved |
| 4 | 500 | IKEv2 | UDP | VPN Key Exchange | Outbound | ECDHE-P384 | Yes | VPN Client | IPsec VPN tunnel establishment | Approved |
| 5 | 4500 | IPsec NAT-T | UDP | VPN Data | Bidirectional | AES-256-GCM | Yes | VPN Client | IPsec VPN encapsulated traffic (NAT traversal) | Approved |
| 6 | 6514 | Syslog/TLS | TCP/TLS 1.3 | Audit Log Forwarding | Outbound | AES-256-GCM | Yes | Audit Agent | Forward audit logs to central SIEM | Approved |
| 7 | 443 | DoH | TCP/TLS 1.3 | DNS Resolution | Outbound | AES-256-GCM | Yes | OS Resolver | Encrypted DNS name resolution | Approved |
| 8 | 853 | DoT | TCP/TLS 1.3 | DNS Resolution (alt) | Outbound | AES-256-GCM | Yes | OS Resolver | Encrypted DNS (alternative to DoH) | Approved |
| 9 | 123 | NTP/NTS | UDP | Time Sync | Outbound | NTS auth | Yes | OS Time Service | Authenticated time synchronization | Approved |
| 10 | 80/443 | HTTP/HTTPS | TCP | OCSP | Outbound | Signed responses | N/A (signed) | PKI Middleware | Certificate revocation checking | Approved |
| 11 | 443 | HTTPS | TCP/TLS 1.3 | App Store (Managed) | Outbound | AES-256-GCM | Yes | OS App Store | Managed app deployment | Approved |
| 12 | 5223 | HTTPS | TCP/TLS 1.3 | Push Notifications | Inbound | AES-256-GCM | Yes | OS Push Service | MDM push notifications | Approved |
| 13 | 443 | HTTPS | TCP/TLS 1.3 | MTD Cloud | Outbound | AES-256-GCM | Yes | MTD Agent | Threat intelligence updates | Approved |

### 2.2 Personal Area Network (PAN) — Peripheral Communications

| # | Port/Channel | Protocol | Transport | Service | Direction | Encryption | FIPS Validated | Used By | Justification | Status |
|---|-------------|----------|-----------|---------|-----------|-----------|---------------|---------|---------------|--------|
| 14 | N/A | L2CAP/RFCOMM | Bluetooth Classic + BLE | BT Data Transfer | Outbound | AES-CCM (BLE SC) | Pending (HW module) | Federal App 3 | Transfer Federal data to BT peripheral | Approved |
| 15 | N/A | GATT | Bluetooth LE | BT Device Mgmt | Bidirectional | AES-CCM | Yes | OS BT Stack | Peripheral discovery and management | Approved |
| 16 | N/A | MTP/Custom | USB 2.0 | USB Data Transfer | Outbound | App-layer AES-256-GCM | Pending | Federal App 3 | Transfer Federal data to USB peripheral (480 Mbps) | Approved |
| 17 | N/A | P2P | Wi-Fi Direct (WPA3) | Wi-Fi P2P Transfer | Outbound | AES-256-GCM (WPA3) + app-layer | Yes | Federal App 3 | Transfer Federal data to Wi-Fi Direct peripheral | Approved |
| 18 | ~~N/A~~ | ~~NDEF/APDU~~ | ~~NFC~~ | **NFC NOT AVAILABLE** | N/A | N/A | N/A | N/A | **vivo V2025 has no NFC hardware — PIV/CAC requires USB reader or BLE** | **N/A** |

### 2.3 Explicitly Denied / Blocked Ports & Services

| # | Port/Service | Protocol | Reason for Denial | Enforcement |
|---|-------------|----------|-------------------|-------------|
| D1 | All inbound (except VPN, push) | Any | No inbound services hosted on device | On-device firewall + VPN |
| D2 | 21 | FTP | Unencrypted file transfer prohibited | Firewall rule |
| D3 | 23 | Telnet | Unencrypted remote access prohibited | Firewall rule |
| D4 | 25 | SMTP | No email relay from device | Firewall rule (email via HTTPS only) |
| D5 | 53 (unencrypted) | DNS | Unencrypted DNS prohibited | DoH/DoT enforced |
| D6 | 80 | HTTP | Unencrypted HTTP prohibited (except OCSP) | HTTPS enforced |
| D7 | 137-139, 445 | SMB/NetBIOS | Windows file sharing prohibited | Firewall rule |
| D8 | 1433, 3306, 5432 | Database | Direct database connections prohibited | Firewall rule |
| D9 | 3389 | RDP | Remote desktop prohibited | Firewall rule |
| D10 | 22 | SSH | Not required; blocked | Firewall rule |
| D11 | USB Mass Storage | MSD | Unrestricted USB mass storage blocked | MDM policy |
| D12 | USB ADB/Debug | ADB | Developer mode and debugging blocked | MDM policy |
| D13 | Bluetooth (unapproved) | Any | BT connections to non-inventoried devices blocked | MDM + app policy |
| D14 | Wi-Fi (unapproved) | Any | Auto-connect to unknown networks disabled | MDM policy |
| D15 | Hotspot/Tethering | Any | Mobile hotspot disabled | MDM policy |

---

## 3. SERVICE DESCRIPTIONS

| Service | Description | Required for Mission | Risk if Disabled |
|---------|-------------|---------------------|-----------------|
| HTTPS (Federal API) | Primary data download channel | Yes — core mission function | Cannot download Federal data |
| VPN (IPsec) | Encrypted tunnel for all WAN traffic | Yes — required for all network access | No network connectivity permitted |
| MDM Communication | Device management and policy enforcement | Yes — maintains security posture | Device falls out of compliance |
| Syslog/TLS | Audit log forwarding | Yes — continuous monitoring requirement | Loss of audit trail (buffered locally) |
| Bluetooth Transfer | Peripheral data transfer (BT) | Yes — core mission function | Cannot transfer to BT peripherals |
| USB Transfer | Peripheral data transfer (USB) | Yes — core mission function | Cannot transfer to USB peripherals |
| Wi-Fi Direct Transfer | Peripheral data transfer (Wi-Fi) | Yes — core mission function | Cannot transfer to Wi-Fi peripherals |
| ~~NFC (Auth)~~ | ~~PIV/CAC authentication~~ | ~~Yes~~ | **NFC NOT PRESENT — requires alternative (USB reader / BLE)** |
| DoH/DoT | Encrypted DNS | Yes — name resolution | Cannot resolve hostnames |
| NTP/NTS | Time synchronization | Yes — audit log accuracy | Time drift affects audit integrity |

---

## 4. APPROVALS

| Role | Name | Signature | Date |
|------|------|-----------|------|
| System Owner | | | |
| ISSO | | | |
| Network Engineer | | | |

---

*End of Document 8 — Ports, Protocols & Services Workbook*
