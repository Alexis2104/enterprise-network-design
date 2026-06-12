# Known Limitations & Service Notes — AGRICOBAN Network

## Environment

Simulation environment: **Cisco Packet Tracer 8.2.2**

---

## Known Limitations

### 1. CME (Cisco Unified Communications Manager Express) — Routers 2911

**Issue:** The `telephony-service` command set required for Cisco Unified CME is **not supported** on the Cisco 2911 router model in Packet Tracer 8.2.2. Attempting to configure CME on a 2911 results in missing commands or no effect.

**Impact:** VOIP VLAN 30 phones cannot be registered to a CME hosted on RTR-COBAN-01 or RTR-COBAN-02 (both 2911 models) within the simulation.

**Documented workarounds:**

| Option | Description | Trade-off |
|--------|-------------|-----------|
| Use a dedicated Cisco 2811 | Add a separate 2811 router acting solely as the CME server; 2811 has full `telephony-service` support in PT 8.2.2 | Requires an extra device in the topology |
| Document the limitation | Acknowledge the gap in design documentation and note that production deployment would use a supported CME-capable platform (e.g., 2811, 2851, ISR 4000) | Simulation is incomplete for VoIP registration |

**Recommendation:** For simulation purposes, insert a dedicated **2811** router connected to SW-COBAN-N1 on VLAN 30 to host CME. In a real deployment, CME is supported on all ISR G2 platforms.

---

### 2. DNS Resolution — SERVER-DHCP as DNS Server

**Issue:** PCs across all sites receive their DHCP lease from **SERVER-DHCP (192.168.0.172)**, which is also configured as the DNS server address pushed via DHCP option 6. However, DNS zone records (A records, MX records for `agricoban.com`) are primarily hosted on **SERVER-WEB (192.168.0.170)**.

**Impact:** DNS queries from end hosts resolve against SERVER-DHCP, not SERVER-WEB. If DNS records are only present on SERVER-WEB, name resolution will fail for all DHCP clients.

**Required action:** All DNS resource records (A, MX, PTR, CNAME) defined on SERVER-WEB (.170) **must be replicated** to SERVER-DHCP (.172). In Packet Tracer, this means manually duplicating DNS entries in the SERVER-DHCP DNS service configuration.

| Record type | Example entry              | Must exist on         |
|-------------|----------------------------|-----------------------|
| A           | `www.agricoban.com → .170` | SERVER-DHCP (.172)    |
| A           | `mail.agricoban.com → .171`| SERVER-DHCP (.172)    |
| MX          | `agricoban.com → .171`     | SERVER-DHCP (.172)    |

> In a production environment this would be handled by DNS zone transfer (primary/secondary DNS) or a unified DNS server. Packet Tracer does not support zone transfers.

---

## Deployed Services

### DHCP — Centralized

**Server:** SERVER-DHCP — 192.168.0.172  
**Scope:** One DHCP pool per subnet/VLAN. IP helper-address (`ip helper-address 192.168.0.172`) must be configured on each router subinterface or SVI to relay DHCP requests from remote VLANs.

| Pool / Subnet         | Range (example)            | Gateway         |
|-----------------------|----------------------------|-----------------|
| Contabilidad-Cobán    | 192.168.0.2 – 192.168.0.62 | 192.168.0.1     |
| Admin-Cobán           | 192.168.0.66 – 192.168.0.94| 192.168.0.65    |
| VoIP-Cobán            | 192.168.0.98 – 192.168.0.126| 192.168.0.97   |
| Admin-Rancho          | 192.168.0.130 – 192.168.0.142 | 192.168.0.129 |
| Chamelco              | 192.168.0.146 – 192.168.0.158 | 192.168.0.145 |
| Cont-Rancho           | 192.168.0.162 – 192.168.0.166 | 192.168.0.161 |

---

### DNS

**Server:** SERVER-DHCP — 192.168.0.172 (as seen by DHCP clients)  
**Authoritative records also on:** SERVER-WEB — 192.168.0.170  
**Domain:** `agricoban.com`

DNS records must be manually synchronized between both servers (see limitation §2 above).

---

### HTTPS / Web

**Server:** SERVER-WEB — 192.168.0.170  
**Service:** HTTP and HTTPS  
**Domain:** `www.agricoban.com`

---

### Email — SMTP / POP3

**Server:** SERVER-BD — 192.168.0.171  
**Protocols:** SMTP (send), POP3 (receive)  
**Domain:** `agricoban.com`

**Configured mailboxes:**

| Username       | Email address                    | Description                    |
|----------------|----------------------------------|--------------------------------|
| admin          | admin@agricoban.com              | System / IT administrator      |
| contabilidad   | contabilidad@agricoban.com       | Accounting department (Cobán)  |
| rancho         | rancho@agricoban.com             | El Rancho branch               |
| chamelco       | chamelco@agricoban.com           | Chamelco remote site           |

> Email server role is co-located on SERVER-BD alongside the database engine. The DRP replica **SRV-BD-DRP (192.168.0.179)** should mirror these mailbox configurations for disaster recovery.
