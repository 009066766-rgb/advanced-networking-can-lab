# Advanced Networking Lab: Campus Area Network (CAN) Design
## Project Overview

This repository contains the complete design, documentation, and configuration for a multi-building Campus Area Network (CAN) serving three two-story academic buildings and an outdoor common area.

### Campus Design Summary
- **Buildings**: A (Central Admin/IT), B (Science/Engineering), C (Humanities/Communication)
- **Hierarchical Design**: Access (floor switches) → Distribution (building aggregation) → Core (campus backbone in Building A)
- **Routing**: OSPF for campus backbone and inter-VLAN routing
- **Addressing**: 10.50.0.0/16 with VLSM/CIDR
- **Wireless**: Single SSID (CampusWiFi) with WPA2-PSK, APs on both floors + outdoor
- **Security**: Hardware firewall (ASA), DMZ, ACLs, IDS/IPS
- **Internet**: NAT/PAT via edge firewall to simulated ISP

### Major Network Devices
- Core multilayer switch (Building A server room)
- Building distribution multilayer switches
- Access switches in each floor switch closet
- Cisco ASA firewall (Internet edge + DMZ)
- Servers: Application (x2), File (primary + backup), Print, NAS
- Wireless Access Points
- IDS/IPS, UPS, KMS (labeled equivalents)

### VLAN Strategy
Departmental VLANs plus dedicated networks for Servers, Wireless, Management, DMZ, and IT Sandbox.

### Addressing Strategy
VLSM based on host requirements + growth. See `ip-addressing.md` for full calculations and table.

### Routing Protocol
OSPF (single area or multi-area as implemented) on routed links and SVIs.

### Wireless Design
Common SSID across all buildings and outdoor area. APs connected to access switches.

### Internet Connection
Simulated ISP router → Firewall outside interface. PAT for internal clients. Public web server in DMZ reachable via static NAT/port forward.

### DMZ Design
Firewall zones: Outside (Internet), DMZ (public services), Inside (campus).

### Security Strategy
- Firewall rules restrict Internet → Internal
- ACLs limit IT Sandbox and management access
- IDS/IPS positioned on key traffic paths
- Strong wireless security

See other files for details:
- `ip-addressing.md`
- `copilot-design-log.md`
- `verification.md`
