# VLAN Design — AGRICOBAN Corporate Network

## Overview

VLANs are deployed across all AGRICOBAN sites to segment traffic by function, improving security, broadcast containment, and QoS policy application. Each VLAN maps directly to a subnet defined in the VLSM addressing plan.

---

## VLAN Definitions

| VLAN ID | Name         | Purpose                                                        |
|---------|--------------|----------------------------------------------------------------|
| 10      | Admin        | Administrative workstations and management terminals           |
| 20      | Contabilidad | Accounting department workstations                             |
| 30      | VoIP         | IP phones and voice traffic (QoS priority)                     |
| 40      | Servidores   | Server infrastructure (web, database, DHCP, email)             |
| 99      | Management   | Out-of-band switch/router management (switch SVIs, OOB access) |

---

## VLAN-to-Subnet Mapping

| VLAN ID | Name         | Site          | Subnet             | Gateway         |
|---------|--------------|---------------|--------------------|-----------------|
| 20      | Contabilidad | Cobán (HQ)    | 192.168.0.0/26     | 192.168.0.1     |
| 10      | Admin        | Cobán (HQ)    | 192.168.0.64/27    | 192.168.0.65    |
| 30      | VoIP         | Cobán (HQ)    | 192.168.0.96/27    | 192.168.0.97    |
| 10      | Admin        | El Rancho     | 192.168.0.128/28   | 192.168.0.129   |
| 10      | Admin        | Chamelco      | 192.168.0.144/28   | 192.168.0.145   |
| 20      | Contabilidad | El Rancho     | 192.168.0.160/29   | 192.168.0.161   |
| 40      | Servidores   | Cobán (HQ)    | 192.168.0.168/29   | 192.168.0.169   |
| 40      | Servidores   | DRP Site      | 192.168.0.176/29   | 192.168.0.177   |

---

## Switch Port Assignment

### SW-COBAN-N1 to N4 (Cobán HQ — Access Layer)

| Port Type    | VLAN        | Description                         |
|--------------|-------------|-------------------------------------|
| Access       | VLAN 10     | Admin workstation ports             |
| Access       | VLAN 20     | Contabilidad workstation ports      |
| Access       | VLAN 30     | IP phone ports (voice VLAN)         |
| Access       | VLAN 40     | Server ports (SERVER-WEB/BD/DHCP)   |
| Trunk        | All VLANs   | Uplinks to distribution/core        |
| Access       | VLAN 99     | Management SVI port                 |

> **SW-COBAN-N3.1** is an additional access-layer switch on floor 3, trunked to SW-COBAN-N3.

### SW-RANCHO-01 (El Rancho Branch)

| Port Type    | VLAN        | Description                         |
|--------------|-------------|-------------------------------------|
| Access       | VLAN 10     | Admin workstation ports             |
| Access       | VLAN 20     | Contabilidad workstation ports      |
| Trunk        | VLAN 10, 20 | Uplink to RTR-RANCHO-01             |
| Access       | VLAN 99     | Management SVI port                 |

### SW-CHAMELCO-01 (Chamelco Remote Site — VPN)

| Port Type    | VLAN        | Description                         |
|--------------|-------------|-------------------------------------|
| Access       | VLAN 10     | Admin workstation ports             |
| Trunk        | VLAN 10     | Uplink to RTR-CHAMELCO-01           |
| Access       | VLAN 99     | Management SVI port                 |

### SW-DRP-01 (DRP Site)

| Port Type    | VLAN        | Description                               |
|--------------|-------------|-------------------------------------------|
| Access       | VLAN 40     | DRP server ports (SRV-WEB/BD/DHCP-DRP)    |
| Trunk        | VLAN 40     | Uplink to RTR-DRP-01                      |
| Access       | VLAN 99     | Management SVI port                       |

---

## Inter-VLAN Routing

Inter-VLAN routing is performed at the distribution/core layer using Router-on-a-Stick (subinterfaces) or Layer 3 switching SVIs on RTR-COBAN-01/02 for the Cobán HQ site. Remote sites route locally through their respective routers (RTR-RANCHO-01, RTR-CHAMELCO-01, RTR-DRP-01) before traffic traverses WAN links back to HQ.

---

## VLAN 99 — Management Addresses

VLAN 99 is used exclusively for switch/router management (SSH, SNMP). Management IPs are assigned from within each site's largest available subnet or a dedicated range, and are not exposed to end-user VLANs.

---

## Site Summary

| Site          | VLANs Active          | Routers             | Switches                                        |
|---------------|-----------------------|---------------------|-------------------------------------------------|
| Cobán (HQ)    | 10, 20, 30, 40, 99    | RTR-COBAN-01/02     | SW-COBAN-N1, N2, N3, N3.1, N4                  |
| El Rancho     | 10, 20, 99            | RTR-RANCHO-01       | SW-RANCHO-01                                    |
| Chamelco      | 10, 99                | RTR-CHAMELCO-01     | SW-CHAMELCO-01                                  |
| DRP Site      | 40, 99                | RTR-DRP-01          | SW-DRP-01                                       |
