# Advanced Networking - Campus Area Network (CAN) Lab

Design, configuration and test documentation for a three-building college campus network with an outdoor common area, built in **Cisco Packet Tracer 9.0.1**. GitHub Copilot was used as a design aid (see `copilot-design-log.md`). Every subnet, command and recommendation was checked by hand before it was accepted.

| File | Contents |
|---|---|
| `ip-addressing.md` | VLSM plan for 10.50.0.0/16: addressing table, per-subnet calculations, static assignments |
| `verification.md` | The 15 required connectivity/security tests, with expected results and evidence |
| `copilot-design-log.md` | Documented GitHub Copilot interactions (prompt, recommendation, decision, reason) |
| `configs/` | Per-device configurations as CLI paste-in scripts (passwords shown as `<REDACTED>`), plus WLC, server and endpoint settings sheets |
| `configs-running/` | The same configurations in the form loaded into the .pkt (interface ranges expanded, no exec commands; secrets redacted) |
| `diagrams/` | Logical topology diagram (`logical-topology.png`, Graphviz source) |
| `screenshots/` | Packet Tracer evidence for each test |
| `advanced-networking-can-lab.pkt` | Final Packet Tracer 9.0.1 file (saved after the verification run) |

## Campus design

The campus has three academic buildings around an outdoor common area. Each building has two floors and a switch closet on each floor:

- **Building A (Central Administration & Technology):** Computer Science, Business, Administration, the IT department, the IT Sandbox, and the campus **server room / MDF**.
- **Building B (Science & Engineering):** Engineering, Mathematics & Science.
- **Building C (Humanities & Communication):** Humanities, Arts & Communication.

The network uses a **three-tier hierarchical design**:

1. **Access:** one Catalyst 3560-24PS in every floor closet (6 total). PoE powers the lightweight APs. Each switch has a 2-link PAgP (`desirable`/`desirable`) EtherChannel trunk up to its building distribution switch. PAgP was chosen over LACP because Packet Tracer 9.0.1 brought PAgP and static channels up reliably in testing while an LACP bundle stayed suspended; every device is Cisco, so the Cisco-proprietary protocol costs nothing here.
2. **Distribution:** one Catalyst 3650-24PS per building. It does inter-VLAN routing (SVIs) and DHCP for that building's VLANs, and connects by **fiber** to both core switches.
3. **Core:** two Catalyst 3650-24PS (CORE-SW1/CORE-SW2) in the Building A MDF. They connect to each other and to every building over **fiber routed links**, so every building keeps connectivity if one core switch or one fiber fails.

End devices in the .pkt are **representative** (1 to 2 per VLAN per location: lab PCs, office PCs, printers, and wireless laptops in each building and outdoors). Subnets are sized for the **full** endpoint counts in the specification plus growth. The real 158 wired endpoints (Building A 76, B 52, C 30) would use more, or 48-port, access switches on the same design.

## Major network devices

| Role | Hostname(s) | Packet Tracer model |
|---|---|---|
| Core | CORE-SW1, CORE-SW2 | 3650-24PS (+AC-POWER-SUPPLY, GLC-LH-SMD fiber SFPs) |
| Distribution | BLDGA-DIST-SW1, BLDGB-DIST-SW1, BLDGC-DIST-SW1 | 3650-24PS |
| Access (per floor) | BLDGA-F1-SW1 ... BLDGC-F2-SW1 | 3560-24PS (PoE) |
| Server room switch | SRVRM-SW1 | 2960-24TT |
| Wireless LAN controller | WLC-CORE1 | WLC-2504 |
| Access points | AP-A-F1-01 ... AP-C-F2-02, AP-OUTDOOR-01 (13) | LAP-PT |
| Hardware IDS/IPS | IPS-RTR1 | 2911 running IOS IPS (labeled "Hardware IDS/IPS") |
| Hardware firewall | CAMPUS-FW1 | ASA 5506-X |
| Internet edge | EDGE-RTR1 | ISR4331 |
| Servers | APP-SRV1, APP-SRV2, FILE-SRV1, BACKUP-SRV1, PRINT-SRV1, NAS-SRV1, DNS-SRV1, AAA-SRV1 | Server-PT (NAS labeled) |
| Other server-room items | UPS-SRVRM1, KMS-ADMIN1 | Power Distribution Device labeled UPS; PC-PT labeled KMS admin access station |
| DMZ | DMZ-SW1, WEB-DMZ1, PROXY-DMZ1 | 2960-24TT, Server-PT |
| Simulated Internet | ISP-RTR1, INET-SW1, INET-SRV1, EXT-HOST1 | ISR4331, 2960-24TT, Server-PT, PC-PT |

**Naming convention:** `<BUILDING>-<FLOOR or ROLE>-<DEVICE><NUMBER>`. Building switches start with BLDGA/BLDGB/BLDGC, then F1/F2 for the floor closet or DIST for distribution (for example BLDGB-F2-SW1). Shared devices are named by role (CORE-SW1, CAMPUS-FW1, EDGE-RTR1, IPS-RTR1, WLC-CORE1, SRVRM-SW1). APs are AP-<building>-F<floor>-<number> (AP-C-F1-02, AP-OUTDOOR-01), servers are <SERVICE>-SRV<number> (FILE-SRV1), and end devices are PC-, PR- (printer) or LT- (laptop) followed by building and room (PC-A-LABA-01, PR-B-ENG-01, LT-OUTDOOR-W01).

Packet Tracer has no dedicated IDS/IPS appliance, NAS, UPS, proxy or KMS device. The closest device is used for each, and it is labeled with its intended function.

## VLAN strategy

| VLAN | Name | Where it is routed |
|---|---|---|
| 10 / 20 | Computer Science / Business | BLDGA-DIST-SW1 |
| 70 / 90 / 80 | Administration / IT-Ops / IT Sandbox | BLDGA-DIST-SW1 |
| 30 / 40 | Engineering / Math & Science | BLDGB-DIST-SW1 |
| 50 / 60 | Humanities / Arts & Communication | BLDGC-DIST-SW1 |
| 91 / 92 / 93 | Per-building infrastructure (access-switch management + APs) | each distribution switch |
| 99 | INFRA-CORE (WLC, server-room switch, KMS station) | core (HSRP) |
| 100 | Servers | core (HSRP) |
| 120 | Wireless clients (campus-wide) | core (HSRP), anchored at the WLC |
| 110 | DMZ | CAMPUS-FW1 dmz interface |
| 998 / 999 | Unused native VLAN / parked unused ports | none |

Department VLANs stay inside their own building, so each building is its own Layer-2 domain and only routed links cross between buildings. Unused ports are shut down in VLAN 999, and trunks use an unused native VLAN (998) with an explicit allowed-VLAN list. Access ports use PortFast + BPDU Guard, and spanning tree is Rapid-PVST+.

## Addressing strategy

The campus block **10.50.0.0/16** is divided with **VLSM, largest subnet first**. The wireless network is a /23, the larger departments /26, the smaller departments and servers /27, and IT-Ops, DMZ and infrastructure /28. Routed links are /30. Each prefix is sized from host count + growth (50% for user VLANs, 100% for servers/DMZ/infrastructure) + gateway addresses. The first usable address is always the gateway. The low block of each subnet is excluded from DHCP for gateways, printers and static devices. Only 10.50.0.0-10.50.4.39 is used, which leaves the rest of the /16 for expansion. Full table and calculations: `ip-addressing.md`.

DHCP: each distribution switch serves its own building's pools, with `ip dhcp excluded-address` ranges. The core pair serves the wireless pool as a split scope. AP pools include `option 43` so lightweight APs find the WLC across Layer 3. Infrastructure, servers, printers and firewall interfaces are static.

## Routing protocol

**Single-area OSPF (area 0)** runs on all Layer-3 switches and on IPS-RTR1. `passive-interface default` is set, and only the routed uplinks form adjacencies. The reference bandwidth is 10 Gb/s so link costs stay meaningful. Each distribution switch has two equal-cost fiber paths, one to each core switch. IPS-RTR1 has a static default route to CAMPUS-FW1 and advertises it into OSPF with `default-information originate`. CAMPUS-FW1 uses a static route back to 10.50.0.0/16. A single area is enough for this size (about 20 subnets, 6 OSPF routers).

## Wireless design

There is **one SSID, `CAMPUS-WIFI`, campus-wide**, with **WPA2-Enterprise (802.1X/EAP, AES)**. Authentication runs through AAA-SRV1 (RADIUS), the strongest wireless security Packet Tracer 9.0.1 supports (it has no WPA3). There are 13 LAP-PT access points: 2 per floor in every building (12) plus **AP-OUTDOOR-01** for the common area. All of them join **WLC-CORE1** over CAPWAP (they get their own address in the building infrastructure VLAN 91/92/93, with DHCP option 43 pointing to the WLC). All wireless clients share one wireless VLAN (120, 10.50.0.0/23), with its HSRP gateway and DHCP on the two cores, so a client keeps the same IP address as it roams between buildings and outdoors. In Packet Tracer a lightweight AP puts client traffic on its own wired port, tagged with the WLAN's VLAN, instead of tunneling it to the WLC (Cisco's own Packet Tracer WLC examples trunk every AP port). For that reason each AP port is an 802.1Q trunk (native = the building's AP VLAN, VLAN 120 tagged). VLAN 120 is also carried at Layer 2 over the floor EtherChannels and over one dedicated copper trunk from each distribution switch to each core (Gi1/0/23-24, VLAN 120 only, with the cores as STP root). All other VLANs stay routed at the distribution layer. Packet Tracer does not model real RF, so coverage is shown by AP placement and labels in the physical/logical views.

## Internet connection

Path: CAMPUS-FW1 (outside) -> EDGE-RTR1 -> ISP-RTR1 -> simulated Internet (EXT-HOST1, INET-SRV1). The links use RFC 5737 documentation addresses (203.0.113.0/29, 198.51.100.0/30, 192.0.2.0/24). Internal clients reach the Internet through **PAT on CAMPUS-FW1** (all of 10.50.0.0/16 is translated to the firewall's outside address).

## DMZ design

The DMZ is a separate firewall interface (security level 50) with its own switch and subnet (10.50.3.176/28). It holds **WEB-DMZ1** (public HTML site) and **PROXY-DMZ1**. WEB-DMZ1 has a static NAT to 203.0.113.5, and the outside ACL permits only HTTP/HTTPS to it. The DMZ can reach the Internet but **cannot start connections into the campus**.

## Security strategy

- **Firewall zones:** ASA 5506-X with outside (0) / dmz (50) / inside (100). Unsolicited inbound traffic to the inside is dropped. Only web traffic to the DMZ web server is allowed in. Stateful inspection handles return traffic (ICMP, DNS and HTTP are inspected).
- **IDS/IPS:** IPS-RTR1 sits **inline between the core and the firewall**, so it inspects every campus-to-Internet and campus-to-DMZ flow with IOS IPS. Alerts go to the syslog server on DNS-SRV1.
- **IT Sandbox isolation:** `SANDBOX-IN` on VLAN 80 permits only DHCP, DNS, its own gateway and the Internet. All other 10.50.0.0/16 destinations (Administration, servers, infrastructure) are denied.
- **Management-plane restriction:** SSH v2 only, with local accounts. A `MGMT-ONLY` access-class on all VTY lines (and `ssh` statements on the ASA) allows only the IT-Ops VLAN and the server-room KMS station.
- **Layer-2 hardening:** unused ports shut down and parked, an unused native VLAN, no DTP on trunks, PortFast/BPDU Guard on edge ports.
- **No secrets in this repository:** all passwords and keys in `configs/` appear as `<REDACTED>`.

## Known limitations

- Each building has one distribution switch. Redundancy is provided at the core, on the dual fiber uplinks, and on the EtherChannel bundles, not with a second distribution switch.
- IOS IPS on an ISR stands in for a dedicated IPS appliance, which Packet Tracer does not have.
- The NAS, UPS, proxy and KMS station are labeled representations of those devices.
- Packet Tracer 9.0.1 dropped the `ip ips` commands the first time the generated file was opened (the securityk9 license and `flash:ipsdir` did load). I entered the IPS configuration on IPS-RTR1 from its CLI and saved; after a reload the commands were still there. If they are ever missing, paste them from `configs/IPS-RTR1.txt`.
- On the first load the floor EtherChannels did not bundle (duplex mismatch between members), and the uplinks ran as separate trunks with spanning tree blocking one. Setting `speed 1000` on the members of both ends and bouncing the ports fixed it, and the saved file has all bundles up (see `verification.md`, check 0e). Packet Tracer rejected `duplex full` on these ports, so the configs set only the speed.
- The wireless DHCP split scope between CORE-SW1 and CORE-SW2 does not behave like real IOS in Packet Tracer (both cores answered). Wireless clients still get correct leases in 10.50.0.0/23.

## Testing summary

All 15 required tests plus the 8b control test were run in the final file: 15 PASS and 1 PARTIAL (test 14, one screenshot missing). Results, observed output and screenshots are in `verification.md` and `screenshots/`.
