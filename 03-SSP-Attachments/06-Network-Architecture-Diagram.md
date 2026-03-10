# SSP ATTACHMENT: NETWORK ARCHITECTURE DIAGRAM

## FedRAMP Authorization Package — Document 6 of 28

| Field | Value |
|-------|-------|
| **Document Title** | Network Architecture Diagram |
| **Information System Name** | Mobile Device Information System (MDIS) |
| **System Identifier** | MDIS-HIGH-2026-001 |
| **Date** | March 10, 2026 |
| **Version** | 1.0 |

---

## 1. PURPOSE

This document provides the Network Architecture Diagram for the MDIS, depicting all network connections, communication paths, security controls at network boundaries, and data flow paths between the mobile device, Federal data sources, management infrastructure, and connected peripherals.

---

## 2. NETWORK ARCHITECTURE DIAGRAM

```
                          ┌──────────────────────────────────────────┐
                          │        FEDERAL INFRASTRUCTURE             │
                          │                                          │
                          │  ┌─────────────┐  ┌──────────────────┐  │
                          │  │Federal Data  │  │ Federal PKI /    │  │
                          │  │Source Server │  │ OCSP Responder   │  │
                          │  │(ATO'd)      │  │                  │  │
                          │  └──────┬──────┘  └────────┬─────────┘  │
                          │         │                   │            │
                          │  ┌──────┴───────────────────┴─────────┐ │
                          │  │     Federal Network / TIC Gateway   │ │
                          │  │     (TLS 1.3 termination point)     │ │
                          │  └──────────────────┬──────────────────┘ │
                          └─────────────────────┼────────────────────┘
                                                │
                                   ┌────────────┴────────────┐
                                   │    INTERNET / WAN       │
                                   │  (Encrypted Transit)    │
                                   └────┬──────────────┬─────┘
                                        │              │
                          ┌─────────────┴──┐      ┌────┴──────────────┐
                          │ CELLULAR       │      │ WI-FI ACCESS      │
                          │ NETWORK (LTE / │      │ POINT             │
                          │ Dual DSDS)     │      │ (WPA2-PSK —       │
                          │ SIM1: Airtel   │      │  Airtel_hari_8080)│
                          │ SIM2: BSNL     │      │ 5GHz, 433Mbps    │
                          └───────┬────────┘      └────────┬──────────┘
                                  │                        │
                                  │  ┌─────────────────┐   │
                                  └──┤ VPN GATEWAY     ├───┘
                                     │ (IPsec/IKEv2    │
                                     │  or TLS 1.3)    │
                                     │ Always-On VPN   │
                                     │ No Split Tunnel │
                                     └────────┬────────┘
                                              │
╔═════════════════════════════════════════════╧════════════════════════════╗
║                  MDIS AUTHORIZATION BOUNDARY                             ║
║                                                                          ║
║  ┌───────────────────────────────────────────────────────────────────┐   ║
║  │                    MOBILE PHONE NETWORK STACK                     │   ║
║  │                                                                   │   ║
║  │  ┌─────────────────────────────────────────────────────────────┐ │   ║
║  │  │ NETWORK INTERFACES                                          │ │   ║
║  │  │                                                             │ │   ║
║  │  │ ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────┐ ┌──────┐ │ │   ║
║  │  │ │Cellular  │ │Wi-Fi     │ │Bluetooth │ │NO    │ │USB  │ │ │   ║
║  │  │ │Radio     │ │Radio     │ │Radio     │ │NFC   │ │ 2.0 │ │ │   ║
║  │  │ │LTE DSDS  │ │802.11ac  │ │Classic+  │ │      │ │MTP  │ │ │   ║
║  │  │ │          │ │WPA2     │ │BLE      │ │      │ │      │ │ │   ║
║  │  │ └────┬─────┘ └────┬─────┘ └────┬─────┘ └──┬───┘ └──┬───┘ │ │   ║
║  │  └──────┼────────────┼────────────┼──────────┼────────┼──────┘ │   ║
║  │         │            │            │          │        │         │   ║
║  │  ┌──────┴────────────┴────────────┴──────────┴────────┴──────┐ │   ║
║  │  │ ON-DEVICE FIREWALL / NETWORK SECURITY                     │ │   ║
║  │  │                                                           │ │   ║
║  │  │ ┌────────────────┐ ┌─────────────────┐ ┌──────────────┐ │ │   ║
║  │  │ │ IPtables /     │ │ DNS-over-HTTPS  │ │ Certificate  │ │ │   ║
║  │  │ │ Network        │ │ (DoH) /         │ │ Pinning      │ │ │   ║
║  │  │ │ Policy Engine  │ │ DNS-over-TLS    │ │ (All Federal │ │ │   ║
║  │  │ │                │ │ (DoT)           │ │  endpoints)  │ │ │   ║
║  │  │ └────────────────┘ └─────────────────┘ └──────────────┘ │ │   ║
║  │  │ ┌────────────────┐ ┌─────────────────┐ ┌──────────────┐ │ │   ║
║  │  │ │ VPN Client     │ │ MTD Network     │ │ DLP Network  │ │ │   ║
║  │  │ │ (Always-On     │ │ Monitor         │ │ Monitor      │ │ │   ║
║  │  │ │  IPsec/TLS)    │ │                 │ │              │ │ │   ║
║  │  │ └────────────────┘ └─────────────────┘ └──────────────┘ │ │   ║
║  │  └───────────────────────────────────────────────────────────┘ │   ║
║  │                                                                 │   ║
║  │  ┌─────────────────────────────────────────────────────────┐   │   ║
║  │  │ APPLICATION NETWORK ACCESS                               │   │   ║
║  │  │                                                         │   │   ║
║  │  │ ┌────────────┐ ┌────────────┐ ┌────────────────────┐  │   │   ║
║  │  │ │Federal     │ │Federal     │ │ Audit Log          │  │   │   ║
║  │  │ │App 1       │ │App 2       │ │ Forwarder          │  │   │   ║
║  │  │ │(HTTPS:443) │ │(HTTPS:8443)│ │ (Syslog/TLS:6514) │  │   │   ║
║  │  │ └──────┬─────┘ └──────┬─────┘ └─────────┬──────────┘  │   │   ║
║  │  │        │              │                  │              │   │   ║
║  │  │    ┌───┴──────────────┴──────────────────┴───┐         │   │   ║
║  │  │    │  ALL traffic → VPN tunnel (encrypted)   │         │   │   ║
║  │  │    └─────────────────────────────────────────┘         │   │   ║
║  │  └─────────────────────────────────────────────────────────┘   │   ║
║  └───────────────────────────────────────────────────────────────────┘   ║
║                                                                          ║
║  ┌──────── PERSONAL AREA NETWORK (PAN) — PERIPHERAL CONNECTIONS ──────┐ ║
║  │                                                                     │ ║
║  │  Connection 1: Bluetooth 5.x                                       │ ║
║  │  ┌──────────────┐    BLE Secure Connections    ┌──────────────┐   │ ║
║  │  │ Mobile Phone │◄══════════(AES-CCM)═════════►│ Peripheral   │   │ ║
║  │  │ BT Radio     │    Mutual Authentication     │ #1           │   │ ║
║  │  └──────────────┘    (Device Certificates)     │ [Bluetooth]  │   │ ║
║  │                                                 └──────────────┘   │ ║
║  │                                                                     │ ║
║  │  Connection 2: USB-C (Wired)                                       │ ║
║  │  ┌──────────────┐    App-Layer AES-256-GCM     ┌──────────────┐   │ ║
║  │  │ Mobile Phone │◄══════════════════════════════►│ Peripheral   │   │ ║
║  │  │ USB-C Port   │    Device Certificate Auth    │ #2           │   │ ║
║  │  └──────────────┘                               │ [USB]        │   │ ║
║  │                                                 └──────────────┘   │ ║
║  │                                                                     │ ║
║  │  Connection 3: Wi-Fi Direct                                        │ ║
║  │  ┌──────────────┐    WPA3 + App-Layer Encrypt   ┌──────────────┐  │ ║
║  │  │ Mobile Phone │◄══════════════════════════════►│ Peripheral   │  │ ║
║  │  │ Wi-Fi Radio  │    Group Owner Auth            │ #3           │  │ ║
║  │  └──────────────┘                                │ [Wi-Fi Dir.] │  │ ║
║  │                                                  └──────────────┘  │ ║
║  │                                                                     │ ║
║  │  **NFC NOT AVAILABLE on vivo V2025 — no Connection 4**             │ ║
║  │  PIV/CAC authentication requires USB reader or BLE alternative      │ ║
║  └─────────────────────────────────────────────────────────────────────┘ ║
╚══════════════════════════════════════════════════════════════════════════╝

External Management Connections (outside boundary, secured):

  ┌──────────────────┐            ┌──────────────────┐
  │ MDM Server       │◄══════════►│ SIEM / SOC       │
  │ (FedRAMP Auth'd) │  TLS 1.3   │ (FedRAMP Auth'd) │
  │                  │            │                  │
  │ Manages:         │            │ Receives:        │
  │ - Policies       │            │ - Audit Logs     │
  │ - Compliance     │            │ - Security Events│
  │ - Remote Wipe    │            │ - DLP Alerts     │
  │ - App Deployment │            │ - MTD Alerts     │
  └──────────────────┘            └──────────────────┘
```

---

## 3. NETWORK ZONES

| Zone | Description | Security Controls |
|------|-------------|-------------------|
| **Zone A: Internet/WAN** | Untrusted network (cellular/Wi-Fi carrier) | VPN tunnel encrypts all traffic; no split tunneling |
| **Zone B: VPN Tunnel** | Encrypted overlay network | IPsec IKEv2 or TLS 1.3; AES-256-GCM; mutual certificate auth |
| **Zone C: On-Device Network Stack** | Device network processing | Firewall, DoH/DoT, certificate pinning, MTD monitoring |
| **Zone D: Application Layer** | App-specific network access | Per-app VPN profile; application-layer TLS; certificate pinning |
| **Zone E: PAN (Peripherals)** | Local peripheral connections | Per-protocol encryption; device authentication; DLP monitoring |
| **Zone F: Management** | MDM and SIEM communication | TLS 1.3 mutual auth; out-of-band management channel |

---

## 4. NETWORK SECURITY CONTROLS

| Control | Implementation | Protocol/Standard |
|---------|---------------|-------------------|
| Encryption in Transit (WAN) | Always-on VPN | IPsec IKEv2 / TLS 1.3 |
| Encryption in Transit (PAN) | Per-protocol encryption | BLE SC, WPA3, USB app-layer |
| Network Authentication | Mutual certificate authentication | x.509 / FIDO2 |
| DNS Security | Encrypted DNS | DNS-over-HTTPS (DoH) / DNS-over-TLS (DoT) |
| Network Monitoring | MTD network analysis | Real-time traffic inspection |
| Data Exfiltration Prevention | DLP network monitoring | Content inspection + policy enforcement |
| Certificate Validation | OCSP stapling + CRL checking | RFC 6960 / RFC 5280 |
| Time Synchronization | Authenticated NTP | NTS (Network Time Security) |

---

## 5. APPROVALS

| Role | Name | Signature | Date |
|------|------|-----------|------|
| System Owner | | | |
| ISSO | | | |
| Network Engineer | | | |

---

*End of Document 6 — Network Architecture Diagram*
