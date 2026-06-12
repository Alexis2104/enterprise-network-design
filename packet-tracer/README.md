# Packet Tracer Simulation — AGRICOBAN Network

## Requirements

**Cisco Packet Tracer 8.2.2 or later** is required to open this file.  
Earlier versions may fail to load certain device models or service configurations.

## File

`agricoban-network.pkt` — complete network simulation for the AGRICOBAN corporate network.

## Contents

The file contains the full topology with all devices pre-configured:

- **Routers:** RTR-COBAN-01/02, RTR-DRP-01, RTR-RANCHO-01, RTR-CHAMELCO-01
- **Switches:** SW-COBAN-N1 through N4 (+ N3.1), SW-DRP-01, SW-RANCHO-01, SW-CHAMELCO-01
- **Firewall:** edge firewall with dual uplinks to HQ routers
- **Servers:** SERVER-WEB, SERVER-BD (email), SERVER-DHCP at Cobán HQ; replica servers at DRP site
- **VoIP phones:** IP phones on VLAN 30 (Cobán HQ)
- **End devices:** workstations per VLAN at all sites

Routing (OSPF Area 0 + RIPv2 + redistribution), HSRP, GRE tunnel to Chamelco, VLANs, and all services (DHCP, DNS, HTTP/HTTPS, SMTP/POP3) are configured as documented in `../docs/`.

## Lab Credentials

Credentials used throughout the simulation are **generic practice values** — not production secrets.
