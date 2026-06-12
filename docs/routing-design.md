# Routing Design — AGRICOBAN Corporate Network

## Routing Protocol Summary

| Site          | Protocol | Role                                      |
|---------------|----------|-------------------------------------------|
| Cobán (HQ)    | OSPF     | Area 0 — backbone domain                 |
| El Rancho     | RIPv2    | Branch routing                            |
| DRP Site      | RIPv2    | DR site routing                           |
| Chamelco      | GRE/VPN  | Remote site tunneled into HQ              |
| RTR-COBAN-01  | Both     | Mutual redistribution OSPF ↔ RIPv2        |

---

## OSPF — Area 0 (Cobán HQ)

OSPF single-area (Area 0) is deployed within the Cobán HQ site. All internal LAN subnets and loopback interfaces of HQ routers participate in Area 0.

- **Process:** OSPF Area 0
- **Routers:** RTR-COBAN-01, RTR-COBAN-02
- **Networks advertised:** 192.168.0.0/26, 192.168.0.64/27, 192.168.0.96/27, 192.168.0.168/29

---

## RIPv2 — Branch Sites

RIPv2 (classless, with `no auto-summary`) runs on both branch routers and on RTR-COBAN-01's WAN-facing interfaces toward those branches.

- **El Rancho:** RTR-RANCHO-01 advertises 192.168.0.128/28 and 192.168.0.160/29
- **DRP Site:** RTR-DRP-01 advertises 192.168.0.176/29

---

## Mutual Redistribution — RTR-COBAN-01

RTR-COBAN-01 is the redistribution boundary between OSPF Area 0 and RIPv2. Both directions are configured:

| Direction          | Command reference                          |
|--------------------|--------------------------------------------|
| RIPv2 → OSPF       | `redistribute rip subnets` under OSPF      |
| OSPF → RIPv2       | `redistribute ospf <pid> metric <hops>`    |

> Routes learned via RIPv2 (El Rancho, DRP) are injected into OSPF Area 0 as external Type 2 (E2) routes, and vice versa.

---

## GRE Tunnel — Chamelco Remote Site

Chamelco connects to HQ via a GRE tunnel over the WAN-Chamelco /30 link. The tunnel encapsulates traffic so that Chamelco's subnet appears reachable through the HQ routing domain.

| Parameter        | RTR-COBAN-01               | RTR-CHAMELCO-01            |
|------------------|----------------------------|----------------------------|
| Interface        | Tunnel0                    | Tunnel0                    |
| Physical source  | Gi0/2 — 192.168.0.193      | Se0/0/0 — 192.168.0.194    |
| Tunnel source    | 192.168.0.193              | 192.168.0.194              |
| Tunnel destination | 192.168.0.194            | 192.168.0.193              |
| Remote subnet    | —                          | 192.168.0.144/28           |

Static routes (or OSPF extended into the tunnel) are used to forward Chamelco traffic (192.168.0.144/28) through Tunnel0.

---

## HSRP — Gateway Redundancy (Cobán HQ)

HSRP is configured between RTR-COBAN-01 (active) and RTR-COBAN-02 (standby) to provide a highly available default gateway for all HQ VLANs.

| Parameter       | Value                     |
|-----------------|---------------------------|
| Protocol        | HSRP (Hot Standby Router Protocol) |
| Active router   | RTR-COBAN-01              |
| Standby router  | RTR-COBAN-02              |
| Virtual IP      | Subnet gateway (.1, .65, .97, .169 per VLAN) |

End devices use the HSRP virtual IP as their default gateway. If RTR-COBAN-01 fails, RTR-COBAN-02 assumes the active role transparently.

---

## Firewall — Border Connectivity

The edge firewall connects to both HQ routers for redundancy:

| Firewall Interface | Connected To              | Router Interface |
|--------------------|---------------------------|------------------|
| Et0/1              | RTR-COBAN-01              | Gi0/0            |
| Et0/0              | RTR-COBAN-02              | Gi0/0            |

Internet-bound traffic enters/exits through the firewall. Both routers have a default route pointing toward the firewall.

---

## Internal Cabling — Cobán HQ

### Router-to-Switch Uplinks

| From Device    | Interface | To Device     | Interface | Notes              |
|----------------|-----------|---------------|-----------|--------------------|
| RTR-COBAN-01   | Gi0/1     | SW-COBAN-N1   | Fa0/1     | Primary uplink     |
| RTR-COBAN-02   | Gi0/1     | SW-COBAN-N1   | Fa0/3     | Redundant uplink   |

### Inter-Switch Links (STP Active)

| From Switch    | Interfaces      | To Switch      | Interfaces      | Link Type           |
|----------------|-----------------|----------------|-----------------|---------------------|
| SW-COBAN-N1    | Fa0/3 + Fa0/4   | SW-COBAN-N2    | —               | Dual link (EtherChannel / STP redundancy) |
| SW-COBAN-N2    | Fa0/1 + Fa0/2   | SW-COBAN-N3    | —               | Dual link (EtherChannel / STP redundancy) |
| SW-COBAN-N3    | Fa0/1 + Fa0/2   | SW-COBAN-N4    | —               | Dual link (EtherChannel / STP redundancy) |
| SW-COBAN-N3    | —               | SW-COBAN-N3.1  | —               | Access expansion (floor 3) |

STP (Spanning Tree Protocol) prevents loops on dual inter-switch links. One link per pair is in forwarding state; the other is in blocking state unless the primary fails.

---

## Logical Topology Diagram

```mermaid
graph TD
    Internet(["Internet"])

    subgraph HQ["Cobán HQ — OSPF Area 0"]
        FW["FIREWALL\nEt0/0 · Et0/1"]
        R1["RTR-COBAN-01\nActive — OSPF + RIPv2 redistribution"]
        R2["RTR-COBAN-02\nStandby — HSRP"]
        N1["SW-COBAN-N1"]
        N2["SW-COBAN-N2"]
        N3["SW-COBAN-N3"]
        N31["SW-COBAN-N3.1\n(floor 3 expansion)"]
        N4["SW-COBAN-N4"]
    end

    subgraph Rancho["El Rancho — RIPv2"]
        R_RAN["RTR-RANCHO-01"]
        SW_RAN["SW-RANCHO-01"]
    end

    subgraph DRP["DRP Site — RIPv2"]
        R_DRP["RTR-DRP-01"]
        SW_DRP["SW-DRP-01"]
    end

    subgraph Chamelco["Chamelco — GRE Tunnel / VPN"]
        R_CHAM["RTR-CHAMELCO-01"]
        SW_CHAM["SW-CHAMELCO-01"]
    end

    Internet --- FW
    FW -- "Et0/1 → Gi0/0" --- R1
    FW -- "Et0/0 → Gi0/0" --- R2
    R1 -- "Gi0/1 → Fa0/1\nHSRP virtual GW" --- N1
    R2 -- "Gi0/1 → Fa0/3\nHSRP virtual GW" --- N1
    N1 -- "Fa0/3+Fa0/4 dual" --- N2
    N2 -- "Fa0/1+Fa0/2 dual" --- N3
    N3 -- "Fa0/1+Fa0/2 dual" --- N4
    N3 --- N31

    R1 -- "Se0/0/0\nWAN-DRP 192.168.0.184/30" --- R_DRP
    R_DRP --- SW_DRP

    R1 -- "Se0/0/1\nWAN-Rancho 192.168.0.188/30" --- R_RAN
    R_RAN --- SW_RAN

    R1 -. "Gi0/2 · Tunnel0\nGRE 192.168.0.192/30\n.193 ↔ .194" .-> R_CHAM
    R_CHAM --- SW_CHAM
```

> Solid lines represent physical WAN serial/Ethernet links. The dotted line represents the GRE tunnel logical overlay.
