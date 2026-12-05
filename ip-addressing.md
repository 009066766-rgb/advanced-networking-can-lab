# IPv4 / VLAN Addressing Plan

Campus block: **10.50.0.0/16**. Subnets are allocated with VLSM, **largest first**, so every network starts on its own boundary and nothing overlaps.
All networks were checked with Python's `ipaddress` module (see *Validation* at the end).

## Method

1. Count the hosts each network must support (from the building specifications).
2. Add growth: **50%** for user VLANs, **100%** for servers, DMZ and infrastructure (new services and APs tend to land there).
3. Add gateway addresses: 1 for a single SVI/firewall gateway, **3** where two core switches share an HSRP virtual gateway (VIP + 2 physical SVIs).
4. Host bits *h* = the smallest value with 2^h - 2 >= required addresses. Prefix = 32 - h.
5. Allocate in order of size (largest first). Routed links between switches/routers use /30 (2 usable).

Fixed conventions: the first usable address is always the default gateway (HSRP VIP on core VLANs). The low block of each subnet is excluded from DHCP and reserved for gateways, printers and static infrastructure.

## Endpoint counts

| Building | Source of hosts | Wired endpoints |
|---|---|---|
| A | Lab A 20 + Lab B 10 + 10 lecture PCs + 18 offices x (workstation + printer) | 76 |
| B | Lab C 15 + 9 lecture PCs + 14 offices x 2 | 52 |
| C | 8 lecture PCs + 11 offices x 2 | 30 |

Building A's 18 offices are split CS 5, Business 5, Administration 5, IT 3. Its 10 lecture PCs are split CS 5 / Business 5. Building B's 14 offices are split Engineering 7 / Math & Science 7, and lecture PCs 5 / 4. Building C's 11 offices are split Humanities 6 / Arts & Communication 5, and lecture PCs 4 / 4.
Assumptions (not given by the lab): IT Sandbox = 12 test devices; wireless = ~300 concurrent devices.

## Addressing table

| VLAN | Department/Purpose | Network Address | CIDR Prefix | Subnet Mask | Default Gateway | Usable Host Range | Broadcast Address |
|---|---|---|---|---|---|---|---|
| 120 | WIRELESS - Campus-wide wireless clients (one SSID, all buildings + outdoor) | 10.50.0.0 | /23 | 255.255.254.0 | 10.50.0.1 | 10.50.0.1 - 10.50.1.254 | 10.50.1.255 |
| 10 | COMP-SCI - Computer Science (Lab A, 5 lecture PCs, 5 offices + printers) | 10.50.2.0 | /26 | 255.255.255.192 | 10.50.2.1 | 10.50.2.1 - 10.50.2.62 | 10.50.2.63 |
| 30 | ENGINEERING - Engineering (Lab C, 5 lecture PCs, 7 offices + printers) | 10.50.2.64 | /26 | 255.255.255.192 | 10.50.2.65 | 10.50.2.65 - 10.50.2.126 | 10.50.2.127 |
| 20 | BUSINESS - Business (Lab B, 5 lecture PCs, 5 offices + printers) | 10.50.2.128 | /26 | 255.255.255.192 | 10.50.2.129 | 10.50.2.129 - 10.50.2.190 | 10.50.2.191 |
| 100 | SERVERS - Server room: APP x2, FILE, BACKUP, PRINT, NAS, DNS, AAA/RADIUS | 10.50.2.192 | /27 | 255.255.255.224 | 10.50.2.193 | 10.50.2.193 - 10.50.2.222 | 10.50.2.223 |
| 40 | MATH-SCIENCE - Mathematics & Science (4 lecture PCs, 7 offices + printers) | 10.50.2.224 | /27 | 255.255.255.224 | 10.50.2.225 | 10.50.2.225 - 10.50.2.254 | 10.50.2.255 |
| 80 | IT-SANDBOX - IT Sandbox / test bench (isolated from production) | 10.50.3.0 | /27 | 255.255.255.224 | 10.50.3.1 | 10.50.3.1 - 10.50.3.30 | 10.50.3.31 |
| 50 | HUMANITIES - Humanities (4 lecture PCs, 6 offices + printers) | 10.50.3.32 | /27 | 255.255.255.224 | 10.50.3.33 | 10.50.3.33 - 10.50.3.62 | 10.50.3.63 |
| 91 | INFRA-A - Building A infrastructure: access-switch mgmt SVIs + LAPs (incl. outdoor) | 10.50.3.64 | /27 | 255.255.255.224 | 10.50.3.65 | 10.50.3.65 - 10.50.3.94 | 10.50.3.95 |
| 60 | ARTS-COMM - Arts & Communication (4 lecture PCs, 5 offices + printers) | 10.50.3.96 | /27 | 255.255.255.224 | 10.50.3.97 | 10.50.3.97 - 10.50.3.126 | 10.50.3.127 |
| 70 | ADMINISTRATION - Administration (5 offices + printers) | 10.50.3.128 | /27 | 255.255.255.224 | 10.50.3.129 | 10.50.3.129 - 10.50.3.158 | 10.50.3.159 |
| 90 | IT-OPS - IT department staff workstations (authorized management source) | 10.50.3.160 | /28 | 255.255.255.240 | 10.50.3.161 | 10.50.3.161 - 10.50.3.174 | 10.50.3.175 |
| 110 | DMZ - DMZ behind CAMPUS-FW1 (WEB-DMZ1, PROXY-DMZ1, DMZ-SW1 mgmt) | 10.50.3.176 | /28 | 255.255.255.240 | 10.50.3.177 | 10.50.3.177 - 10.50.3.190 | 10.50.3.191 |
| 92 | INFRA-B - Building B infrastructure: access-switch mgmt SVIs + LAPs | 10.50.3.192 | /28 | 255.255.255.240 | 10.50.3.193 | 10.50.3.193 - 10.50.3.206 | 10.50.3.207 |
| 93 | INFRA-C - Building C infrastructure: access-switch mgmt SVIs + LAPs | 10.50.3.208 | /28 | 255.255.255.240 | 10.50.3.209 | 10.50.3.209 - 10.50.3.222 | 10.50.3.223 |
| 99 | INFRA-CORE - Core/server-room management: WLC, SRVRM-SW1, KMS admin station | 10.50.3.224 | /28 | 255.255.255.240 | 10.50.3.225 | 10.50.3.225 - 10.50.3.238 | 10.50.3.239 |
| routed | P2P L01: CORE-SW1 Gi1/1/4 <-> CORE-SW2 Gi1/1/4 | 10.50.4.0 | /30 | 255.255.255.252 | n/a (point-to-point) | 10.50.4.1 - 10.50.4.2 | 10.50.4.3 |
| routed | P2P L02: CORE-SW1 Gi1/1/1 <-> BLDGA-DIST-SW1 Gi1/1/1 | 10.50.4.4 | /30 | 255.255.255.252 | n/a (point-to-point) | 10.50.4.5 - 10.50.4.6 | 10.50.4.7 |
| routed | P2P L03: CORE-SW2 Gi1/1/1 <-> BLDGA-DIST-SW1 Gi1/1/2 | 10.50.4.8 | /30 | 255.255.255.252 | n/a (point-to-point) | 10.50.4.9 - 10.50.4.10 | 10.50.4.11 |
| routed | P2P L04: CORE-SW1 Gi1/1/2 <-> BLDGB-DIST-SW1 Gi1/1/1 | 10.50.4.12 | /30 | 255.255.255.252 | n/a (point-to-point) | 10.50.4.13 - 10.50.4.14 | 10.50.4.15 |
| routed | P2P L05: CORE-SW2 Gi1/1/2 <-> BLDGB-DIST-SW1 Gi1/1/2 | 10.50.4.16 | /30 | 255.255.255.252 | n/a (point-to-point) | 10.50.4.17 - 10.50.4.18 | 10.50.4.19 |
| routed | P2P L06: CORE-SW1 Gi1/1/3 <-> BLDGC-DIST-SW1 Gi1/1/1 | 10.50.4.20 | /30 | 255.255.255.252 | n/a (point-to-point) | 10.50.4.21 - 10.50.4.22 | 10.50.4.23 |
| routed | P2P L07: CORE-SW2 Gi1/1/3 <-> BLDGC-DIST-SW1 Gi1/1/2 | 10.50.4.24 | /30 | 255.255.255.252 | n/a (point-to-point) | 10.50.4.25 - 10.50.4.26 | 10.50.4.27 |
| routed | P2P L08: CORE-SW1 Gi1/0/1 <-> IPS-RTR1 G0/0 | 10.50.4.28 | /30 | 255.255.255.252 | n/a (point-to-point) | 10.50.4.29 - 10.50.4.30 | 10.50.4.31 |
| routed | P2P L09: CORE-SW2 Gi1/0/1 <-> IPS-RTR1 G0/1 | 10.50.4.32 | /30 | 255.255.255.252 | n/a (point-to-point) | 10.50.4.33 - 10.50.4.34 | 10.50.4.35 |
| routed | P2P L10: IPS-RTR1 G0/2 <-> CAMPUS-FW1 G1/2 | 10.50.4.36 | /30 | 255.255.255.252 | n/a (point-to-point) | 10.50.4.37 - 10.50.4.38 | 10.50.4.39 |

Public / simulated-Internet addressing (RFC 5737 documentation ranges, outside the campus block):

| Network | Use | Addresses |
|---|---|---|
| 203.0.113.0/29 | CAMPUS-FW1 outside <-> EDGE-RTR1 | EDGE-RTR1 203.0.113.1, CAMPUS-FW1 203.0.113.2 (PAT address), WEB-DMZ1 static NAT 203.0.113.5 |
| 198.51.100.0/30 | EDGE-RTR1 <-> ISP-RTR1 | ISP 198.51.100.1, EDGE 198.51.100.2 |
| 192.0.2.0/24 | Simulated Internet LAN | ISP gateway 192.0.2.1, EXT-HOST1 192.0.2.10, INET-SRV1 192.0.2.80 |

## Per-subnet calculations

| VLAN | Name | Hosts | Growth | Gateway addrs | Required | Host bits | Prefix | Usable | Mask | Network | First | Last | Broadcast | Gateway | DHCP excluded |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 120 | WIRELESS | 300 | +150 (50%) | 3 | 453 | 9 | /23 | 510 | 255.255.254.0 | 10.50.0.0 | 10.50.0.1 | 10.50.1.254 | 10.50.1.255 | 10.50.0.1 | 10.50.0.1 - 10.50.0.10 |
| 10 | COMP-SCI | 35 | +18 (50%) | 1 | 54 | 6 | /26 | 62 | 255.255.255.192 | 10.50.2.0 | 10.50.2.1 | 10.50.2.62 | 10.50.2.63 | 10.50.2.1 | 10.50.2.1 - 10.50.2.15 |
| 30 | ENGINEERING | 34 | +17 (50%) | 1 | 52 | 6 | /26 | 62 | 255.255.255.192 | 10.50.2.64 | 10.50.2.65 | 10.50.2.126 | 10.50.2.127 | 10.50.2.65 | 10.50.2.65 - 10.50.2.79 |
| 20 | BUSINESS | 25 | +13 (50%) | 1 | 39 | 6 | /26 | 62 | 255.255.255.192 | 10.50.2.128 | 10.50.2.129 | 10.50.2.190 | 10.50.2.191 | 10.50.2.129 | 10.50.2.129 - 10.50.2.143 |
| 100 | SERVERS | 8 | +8 (100%) | 3 | 19 | 5 | /27 | 30 | 255.255.255.224 | 10.50.2.192 | 10.50.2.193 | 10.50.2.222 | 10.50.2.223 | 10.50.2.193 | 10.50.2.193 - 10.50.2.202 |
| 40 | MATH-SCIENCE | 18 | +9 (50%) | 1 | 28 | 5 | /27 | 30 | 255.255.255.224 | 10.50.2.224 | 10.50.2.225 | 10.50.2.254 | 10.50.2.255 | 10.50.2.225 | 10.50.2.225 - 10.50.2.234 |
| 80 | IT-SANDBOX | 12 | +6 (50%) | 1 | 19 | 5 | /27 | 30 | 255.255.255.224 | 10.50.3.0 | 10.50.3.1 | 10.50.3.30 | 10.50.3.31 | 10.50.3.1 | 10.50.3.1 - 10.50.3.10 |
| 50 | HUMANITIES | 16 | +8 (50%) | 1 | 25 | 5 | /27 | 30 | 255.255.255.224 | 10.50.3.32 | 10.50.3.33 | 10.50.3.62 | 10.50.3.63 | 10.50.3.33 | 10.50.3.33 - 10.50.3.42 |
| 91 | INFRA-A | 7 | +7 (100%) | 1 | 15 | 5 | /27 | 30 | 255.255.255.224 | 10.50.3.64 | 10.50.3.65 | 10.50.3.94 | 10.50.3.95 | 10.50.3.65 | 10.50.3.65 - 10.50.3.74 |
| 60 | ARTS-COMM | 14 | +7 (50%) | 1 | 22 | 5 | /27 | 30 | 255.255.255.224 | 10.50.3.96 | 10.50.3.97 | 10.50.3.126 | 10.50.3.127 | 10.50.3.97 | 10.50.3.97 - 10.50.3.106 |
| 70 | ADMINISTRATION | 10 | +5 (50%) | 1 | 16 | 5 | /27 | 30 | 255.255.255.224 | 10.50.3.128 | 10.50.3.129 | 10.50.3.158 | 10.50.3.159 | 10.50.3.129 | 10.50.3.129 - 10.50.3.138 |
| 90 | IT-OPS | 6 | +3 (50%) | 1 | 10 | 4 | /28 | 14 | 255.255.255.240 | 10.50.3.160 | 10.50.3.161 | 10.50.3.174 | 10.50.3.175 | 10.50.3.161 | 10.50.3.161 - 10.50.3.165 |
| 110 | DMZ | 3 | +3 (100%) | 1 | 7 | 4 | /28 | 14 | 255.255.255.240 | 10.50.3.176 | 10.50.3.177 | 10.50.3.190 | 10.50.3.191 | 10.50.3.177 | 10.50.3.177 - 10.50.3.181 |
| 92 | INFRA-B | 6 | +6 (100%) | 1 | 13 | 4 | /28 | 14 | 255.255.255.240 | 10.50.3.192 | 10.50.3.193 | 10.50.3.206 | 10.50.3.207 | 10.50.3.193 | 10.50.3.193 - 10.50.3.197 |
| 93 | INFRA-C | 6 | +6 (100%) | 1 | 13 | 4 | /28 | 14 | 255.255.255.240 | 10.50.3.208 | 10.50.3.209 | 10.50.3.222 | 10.50.3.223 | 10.50.3.209 | 10.50.3.209 - 10.50.3.213 |
| 99 | INFRA-CORE | 3 | +3 (100%) | 3 | 9 | 4 | /28 | 14 | 255.255.255.240 | 10.50.3.224 | 10.50.3.225 | 10.50.3.238 | 10.50.3.239 | 10.50.3.225 | 10.50.3.225 - 10.50.3.229 |

Worked example (Computer Science): 35 hosts + 18 growth (50%, rounded up) + 1 gateway = 54 addresses. 2^5 - 2 = 30 is too small; 2^6 - 2 = 62 fits, so h = 6 and the prefix is /26 (255.255.255.192). Allocated 10.50.2.0/26: first 10.50.2.1 (gateway), last 10.50.2.62, broadcast 10.50.2.63.

Worked example (Administration): 10 + 5 + 1 = 16. A /28 gives only 14 usable, so it needs a /27 (30 usable).

Host notes:

- **WIRELESS**: Assumption: ~300 concurrent student/staff wireless devices across 3 buildings + common area. HSRP VIP + 2 core SVIs.
- **COMP-SCI**: Lab A 20 + 5 lecture PCs + 5 office workstations + 5 office printers = 35
- **ENGINEERING**: Lab C 15 + 5 lecture PCs + 7 office workstations + 7 office printers = 34
- **BUSINESS**: Lab B 10 + 5 lecture PCs + 5 office workstations + 5 office printers = 25
- **SERVERS**: 8 servers; 100% growth because new services land here; HSRP VIP + 2 core SVIs
- **MATH-SCIENCE**: 4 lecture PCs + 7 office workstations + 7 office printers = 18
- **IT-SANDBOX**: Assumption: 12 test devices (spec gives no count)
- **HUMANITIES**: 4 lecture PCs + 6 office workstations + 6 office printers = 16
- **INFRA-A**: 2 access switches + 4 indoor LAPs + 1 outdoor LAP = 7; 100% growth for more APs
- **ARTS-COMM**: 4 lecture PCs + 5 office workstations + 5 office printers = 14
- **ADMINISTRATION**: 5 office workstations + 5 office printers = 10
- **IT-OPS**: 3 IT offices x (workstation + printer) = 6
- **DMZ**: WEB + PROXY + DMZ switch mgmt = 3; 100% growth; ASA dmz interface is the gateway
- **INFRA-B**: 2 access switches + 4 LAPs = 6
- **INFRA-C**: 2 access switches + 4 LAPs = 6
- **INFRA-CORE**: WLC + SRVRM-SW1 + KMS-ADMIN1 = 3; HSRP VIP + 2 core SVIs

## Static assignments

| Device | Address | Subnet |
|---|---|---|
| HSRP VIP / CORE-SW1 / CORE-SW2 | 10.50.0.1 / 10.50.0.2 / 10.50.0.3 | WIRELESS |
| HSRP VIP / CORE-SW1 / CORE-SW2 | 10.50.2.193 / 10.50.2.194 / 10.50.2.195 | SERVERS |
| HSRP VIP / CORE-SW1 / CORE-SW2 | 10.50.3.225 / 10.50.3.226 / 10.50.3.227 | INFRA-CORE |
| APP-SRV1 | 10.50.2.196 | SERVERS |
| APP-SRV2 | 10.50.2.197 | SERVERS |
| FILE-SRV1 | 10.50.2.198 | SERVERS |
| BACKUP-SRV1 | 10.50.2.199 | SERVERS |
| PRINT-SRV1 | 10.50.2.200 | SERVERS |
| NAS-SRV1 | 10.50.2.201 | SERVERS |
| DNS-SRV1 | 10.50.2.202 | SERVERS |
| AAA-SRV1 | 10.50.2.203 | SERVERS |
| WEB-DMZ1 | 10.50.3.178 | DMZ |
| PROXY-DMZ1 | 10.50.3.179 | DMZ |
| WLC-CORE1 management | 10.50.3.228 | INFRA-CORE |
| WLC-CORE1 WIRELESS dynamic interface | 10.50.0.4 | WIRELESS |
| SRVRM-SW1 | 10.50.3.229 | INFRA-CORE |
| KMS-ADMIN1 | 10.50.3.230 | INFRA-CORE |
| DMZ-SW1 | 10.50.3.180 | DMZ |
| CAMPUS-FW1 dmz | 10.50.3.177 | DMZ |
| BLDGA-F1-SW1 | 10.50.3.66 | INFRA-A |
| BLDGA-F2-SW1 | 10.50.3.67 | INFRA-A |
| BLDGB-F1-SW1 | 10.50.3.194 | INFRA-B |
| BLDGB-F2-SW1 | 10.50.3.195 | INFRA-B |
| BLDGC-F1-SW1 | 10.50.3.210 | INFRA-C |
| BLDGC-F2-SW1 | 10.50.3.211 | INFRA-C |
| PR-A-ADM-01 | 10.50.3.130 | ADMINISTRATION |
| PR-A-CS-01 | 10.50.2.2 | COMP-SCI |
| PR-B-ENG-01 | 10.50.2.66 | ENGINEERING |
| PR-C-HUM-01 | 10.50.3.34 | HUMANITIES |

Wireless DHCP uses a split scope: CORE-SW1 leases the lower half of 10.50.0.0/23 and CORE-SW2 the upper half, so either core can fail without stopping wireless DHCP.

Unused space: everything from 10.50.4.40 to 10.50.255.255 is unallocated, leaving room for new buildings, VLANs or larger subnets.

## Validation

`gen/check.py` (kept outside the repo) verifies with Python `ipaddress` that: every subnet is inside 10.50.0.0/16; no two subnets overlap (LANs, /30 links and public ranges); each gateway is a usable host of its own subnet; no static address is a network or broadcast address; static addresses are unique and fall inside the DHCP-excluded range; and every subnet has room for its required hosts. Last run: all checks passed.
