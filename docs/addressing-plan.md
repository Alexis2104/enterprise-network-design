# IP Addressing Plan — AGRICOBAN Corporate Network

## Overview

**Organization:** AGRICOBAN (Agricultural company)  
**Address Space:** 192.168.0.0/24  
**Subnetting Method:** Variable Length Subnet Masking (VLSM)

### VLSM Design Criterion

Subnets are allocated from largest to smallest host requirement, ensuring no address space is wasted. Starting from `192.168.0.0`, each subnet is sized to the next power of 2 that fits the required hosts, and subnets are stacked contiguously in descending order of size:

1. Contabilidad-Cobán — 60 hosts → /26 (62 usable)
2. Admin-Cobán — 30 hosts → /27 (30 usable)
3. VoIP-Cobán — 30 hosts → /27 (30 usable)
4. Admin-Rancho — 14 hosts → /28 (14 usable)
5. Chamelco — 14 hosts → /28 (14 usable)
6. Cont-Rancho — 6 hosts → /29 (6 usable)
7. SRV-Cobán — 6 hosts → /29 (6 usable)
8. SRV-DRP — 6 hosts → /29 (6 usable)
9. WAN links — 2 hosts each → /30 (2 usable)

---

## LAN Subnets

| Subnet Name      | Site          | Network Address    | Prefix | Subnet Mask       | Gateway    | Broadcast      | Usable Hosts |
|------------------|---------------|--------------------|--------|-------------------|------------|----------------|--------------|
| Contabilidad-Cobán | Cobán (HQ)  | 192.168.0.0        | /26    | 255.255.255.192   | 192.168.0.1 | 192.168.0.63  | 62           |
| Admin-Cobán      | Cobán (HQ)    | 192.168.0.64       | /27    | 255.255.255.224   | 192.168.0.65 | 192.168.0.95 | 30           |
| VoIP-Cobán       | Cobán (HQ)    | 192.168.0.96       | /27    | 255.255.255.224   | 192.168.0.97 | 192.168.0.127 | 30          |
| Admin-Rancho     | El Rancho     | 192.168.0.128      | /28    | 255.255.255.240   | 192.168.0.129 | 192.168.0.143 | 14         |
| Chamelco         | Chamelco      | 192.168.0.144      | /28    | 255.255.255.240   | 192.168.0.145 | 192.168.0.159 | 14         |
| Cont-Rancho      | El Rancho     | 192.168.0.160      | /29    | 255.255.255.248   | 192.168.0.161 | 192.168.0.167 | 6          |
| SRV-Cobán        | Cobán (HQ)    | 192.168.0.168      | /29    | 255.255.255.248   | 192.168.0.169 | 192.168.0.175 | 6          |
| SRV-DRP          | DRP Site      | 192.168.0.176      | /29    | 255.255.255.248   | 192.168.0.177 | 192.168.0.183 | 6          |

---

## WAN Point-to-Point Links

| Link Name     | Network Address  | Prefix | Subnet Mask     | Router A (RTR-COBAN-01) | Router B          | Broadcast       |
|---------------|------------------|--------|-----------------|--------------------------|-------------------|-----------------|
| WAN-DRP       | 192.168.0.184    | /30    | 255.255.255.252 | Se0/0/0 — 192.168.0.185  | RTR-DRP Se0/0/0 — 192.168.0.186 | 192.168.0.187 |
| WAN-Rancho    | 192.168.0.188    | /30    | 255.255.255.252 | Se0/0/1 — 192.168.0.189  | RTR-RANCHO Se0/0/0 — 192.168.0.190 | 192.168.0.191 |
| WAN-Chamelco  | 192.168.0.192    | /30    | 255.255.255.252 | Gi0/2 — 192.168.0.193    | RTR-CHAMELCO Se0/0/0 — 192.168.0.194 | 192.168.0.195 |

> **Note:** Chamelco connects via VPN over the WAN-Chamelco /30 link.

---

## Server Inventory

### Cobán HQ — SRV-Cobán (192.168.0.168/29)

| Hostname      | IP Address     | Role                                                   |
|---------------|----------------|--------------------------------------------------------|
| SERVER-WEB    | 192.168.0.170  | Web server (HTTP/HTTPS)                                |
| SERVER-BD     | 192.168.0.171  | Database server + Email (SMTP/POP3, domain: agricoban.com) |
| SERVER-DHCP   | 192.168.0.172  | DHCP server for all Cobán subnets                      |

### DRP Site — SRV-DRP (192.168.0.176/29)

| Hostname      | IP Address     | Role                                                   |
|---------------|----------------|--------------------------------------------------------|
| SRV-WEB-DRP   | 192.168.0.178  | Web server replica (disaster recovery)                 |
| SRV-BD-DRP    | 192.168.0.179  | Database server replica (disaster recovery)            |
| SRV-DHCP-DRP  | 192.168.0.180  | DHCP server replica (disaster recovery)                |

---

## Router Interface Summary

| Device           | Interface | IP Address      | Connected To        |
|------------------|-----------|-----------------|---------------------|
| RTR-COBAN-01     | Se0/0/0   | 192.168.0.185   | RTR-DRP (WAN-DRP)   |
| RTR-COBAN-01     | Se0/0/1   | 192.168.0.189   | RTR-RANCHO (WAN-Rancho) |
| RTR-COBAN-01     | Gi0/2     | 192.168.0.193   | RTR-CHAMELCO (WAN-Chamelco / VPN) |
| RTR-DRP          | Se0/0/0   | 192.168.0.186   | RTR-COBAN-01 (WAN-DRP) |
| RTR-RANCHO       | Se0/0/0   | 192.168.0.190   | RTR-COBAN-01 (WAN-Rancho) |
| RTR-CHAMELCO     | Se0/0/0   | 192.168.0.194   | RTR-COBAN-01 (WAN-Chamelco / VPN) |

---

## Device Naming Convention

| Site          | Routers                        | Switches                                    |
|---------------|--------------------------------|---------------------------------------------|
| Cobán (HQ)    | RTR-COBAN-01, RTR-COBAN-02     | SW-COBAN-N1, SW-COBAN-N2, SW-COBAN-N3, SW-COBAN-N3.1, SW-COBAN-N4 |
| DRP Site      | RTR-DRP-01                     | SW-DRP-01                                   |
| El Rancho     | RTR-RANCHO-01                  | SW-RANCHO-01                                |
| Chamelco      | RTR-CHAMELCO-01                | SW-CHAMELCO-01                              |
