# Enterprise Multi-Site Network Design — AGRICOBAN

Design and simulation of a multi-site enterprise network for the fictional agricultural company **AGRICOBAN**: HQ with 4 floors (Cobán), two branches (El Rancho, Chamelco via GRE VPN), and a Disaster Recovery site. Covers VLSM addressing, OSPF/RIPv2 redistribution, HSRP failover, GRE tunneling, VoIP, and centralized services.

---

## How to Open This Project

1. **Clone the repository**
   ```bash
   git clone https://github.com/Alexis2104/enterprise-network-design.git
   cd enterprise-network-design
   ```

2. **Open the simulation**  
   Open [`packet-tracer/agricoban-network.pkt`](packet-tracer/agricoban-network.pkt) in **Cisco Packet Tracer 8.2.2 or later**.  
   See [`packet-tracer/README.md`](packet-tracer/README.md) for device inventory and lab credential notes.

3. **Read the documentation**  
   All design documents are under [`docs/`](docs/):
   - [`docs/addressing-plan.md`](docs/addressing-plan.md) — VLSM subnets and server inventory
   - [`docs/vlan-design.md`](docs/vlan-design.md) — VLAN definitions and port assignments
   - [`docs/routing-design.md`](docs/routing-design.md) — OSPF, RIPv2, GRE, HSRP
   - [`docs/known-limitations.md`](docs/known-limitations.md) — Packet Tracer constraints and workarounds

---

## Topology Diagram

![Topology](diagrams/topology.png)

```mermaid
graph TD
    Internet(["Internet"])

    subgraph HQ["Cobán HQ — OSPF Area 0"]
        FW["FIREWALL"]
        R1["RTR-COBAN-01\nActive — OSPF + RIPv2 redistribution"]
        R2["RTR-COBAN-02\nStandby — HSRP"]
    end

    subgraph Rancho["El Rancho — RIPv2"]
        R_RAN["RTR-RANCHO-01"]
    end

    subgraph DRP["DRP Site — RIPv2"]
        R_DRP["RTR-DRP-01"]
    end

    subgraph Chamelco["Chamelco — GRE Tunnel"]
        R_CHAM["RTR-CHAMELCO-01"]
    end

    Internet --- FW
    FW --- R1
    FW --- R2
    R1 -- "Se0/0/1 · 192.168.0.188/30" --- R_RAN
    R1 -- "Se0/0/0 · 192.168.0.184/30" --- R_DRP
    R1 -. "Gi0/2 · GRE Tunnel0\n192.168.0.192/30" .-> R_CHAM
```

> Solid lines = physical WAN links. Dotted line = GRE logical tunnel.

---

## VLSM Addressing Plan

Address space: **192.168.0.0/24** — subnets allocated largest-to-smallest (VLSM).

| Subnet           | Site          | Network           | Prefix | Gateway         |
|------------------|---------------|-------------------|--------|-----------------|
| Contabilidad-Cobán | Cobán HQ    | 192.168.0.0       | /26    | 192.168.0.1     |
| Admin-Cobán      | Cobán HQ      | 192.168.0.64      | /27    | 192.168.0.65    |
| VoIP-Cobán       | Cobán HQ      | 192.168.0.96      | /27    | 192.168.0.97    |
| SRV-Cobán        | Cobán HQ      | 192.168.0.168     | /29    | 192.168.0.169   |
| SRV-DRP          | DRP Site      | 192.168.0.176     | /29    | 192.168.0.177   |
| WAN-DRP          | HQ ↔ DRP      | 192.168.0.184     | /30    | —               |
| WAN-Rancho       | HQ ↔ Rancho   | 192.168.0.188     | /30    | —               |
| WAN-Chamelco     | HQ ↔ Chamelco | 192.168.0.192     | /30    | —               |

Full VLSM table, server inventory, and router interface summary: [`docs/addressing-plan.md`](docs/addressing-plan.md)

---

## VLANs

| VLAN | Name         | Purpose                                      |
|------|--------------|----------------------------------------------|
| 10   | Admin        | Administrative workstations                  |
| 20   | Contabilidad | Accounting workstations                      |
| 30   | VoIP         | IP phones — QoS priority traffic             |
| 40   | Servidores   | Server infrastructure (web, DB, DHCP, email) |
| 99   | Management   | Switch/router out-of-band management         |

Per-site VLAN activation, switch port assignments, and inter-VLAN routing notes: [`docs/vlan-design.md`](docs/vlan-design.md)

---

## Routing Design

| Area / Domain     | Protocol | Routers involved                          |
|-------------------|----------|-------------------------------------------|
| Cobán HQ          | OSPF     | RTR-COBAN-01, RTR-COBAN-02 (Area 0)       |
| El Rancho, DRP    | RIPv2    | RTR-RANCHO-01, RTR-DRP-01                 |
| Redistribution    | Both     | RTR-COBAN-01 (OSPF ↔ RIPv2, mutual)       |
| Chamelco          | GRE      | RTR-COBAN-01 Gi0/2 ↔ RTR-CHAMELCO-01 Se0/0/0 |
| HQ gateway HA     | HSRP     | RTR-COBAN-01 (active) / RTR-COBAN-02 (standby) |

- **OSPF Area 0** runs within Cobán HQ, advertising all local LAN subnets.
- **RIPv2** (classless, `no auto-summary`) runs on branch routers and on RTR-COBAN-01's WAN interfaces toward those branches.
- **Mutual redistribution** on RTR-COBAN-01 injects RIPv2 routes into OSPF as E2 externals and OSPF routes into RIPv2.
- **GRE Tunnel0** encapsulates Chamelco traffic over the 192.168.0.192/30 WAN link (.193 ↔ .194), making the remote subnet reachable through the HQ domain.
- **HSRP** provides a redundant virtual gateway for all HQ VLANs; RTR-COBAN-02 takes over transparently on RTR-COBAN-01 failure.

Full configuration reference: [`docs/routing-design.md`](docs/routing-design.md)

---

## Device Configurations

All device configurations (routers, switches, firewall, servers, VoIP phones) are embedded in the Packet Tracer simulation file:

- [`packet-tracer/agricoban-network.pkt`](packet-tracer/agricoban-network.pkt) — open with Packet Tracer 8.2.2+
- [`packet-tracer/README.md`](packet-tracer/README.md) — device inventory, PT version requirement, and lab credentials notice

---

## Disaster Recovery Site

The DRP site provides full service continuity for Cobán HQ via mirror servers and a dedicated WAN link.

| Component       | Detail                                         |
|-----------------|------------------------------------------------|
| WAN link        | 192.168.0.184/30 — RTR-COBAN-01 Se0/0/0 ↔ RTR-DRP-01 Se0/0/0 |
| Subnet          | SRV-DRP — 192.168.0.176/29, GW 192.168.0.177  |
| SRV-WEB-DRP     | 192.168.0.178 — Web server replica             |
| SRV-BD-DRP      | 192.168.0.179 — Database + email replica       |
| SRV-DHCP-DRP    | 192.168.0.180 — DHCP server replica            |
| Routing         | RIPv2, reachable via redistribution into OSPF  |
| Router / Switch | RTR-DRP-01, SW-DRP-01                          |

In a failover scenario, the DRP site mirrors all production services: HTTP/HTTPS, SMTP/POP3 (`agricoban.com`), DHCP, and DNS.

---

The VoIP design is based on a real PBX deployment — see [voip-pbx-deployment](https://github.com/Alexis2104/voip-pbx-deployment).
