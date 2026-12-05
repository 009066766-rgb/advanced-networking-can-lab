# Campus Network Topology and Configuration Guide
## Packet Tracer Implementation Notes

### Recommended Physical/Logical Topology

**Building A (Central Administration & Technology)**
- Floor 1 Switch Closet: BLDGA-F1-SW1 (2960)
- Floor 2 Switch Closet: BLDGA-F2-SW1 (2960)
- Distribution: BLDGA-DIST-SW1 (3560 multilayer)
- Server Room / Core: CORE-SW1 (3560) + all servers + Firewall
- Computer Lab A (20 PCs) and Lab B (10 PCs) connected to appropriate floor switches
- Offices and classroom lecture PCs distributed

**Building B**
- BLDGB-F1-SW1, BLDGB-F2-SW1
- BLDGB-DIST-SW1
- Lab C (15 PCs)

**Building C**
- BLDGC-F1-SW1, BLDGC-F2-SW1
- BLDGC-DIST-SW1

**Outdoor Common Area**
- AP-OUTDOOR-01 connected to nearest building switch (or dedicated)

**Edge**
- CAMPUS-FW1 (ASA 5506-X)
- EDGE-RTR1 or ISP-RTR1 (simulating Internet)
- External test PC

**Wireless APs** (minimum)
- AP-A-F1-01, AP-A-F2-01
- AP-B-F1-01, AP-B-F2-01
- AP-C-F1-01, AP-C-F2-01
- AP-OUTDOOR-01
SSID: CampusWiFi | Security: WPA2-PSK

### Device Naming Examples
- BLDGA-F1-SW1
- CORE-SW1
- CAMPUS-FW1
- APP-SRV1, FILE-SRV1, BACKUP-SRV1, PRINT-SRV1, NAS-SRV1
- WEB-DMZ1, PROXY-DMZ1
- IDS-IPS1 (use Server or generic device labeled)

### Key Configuration Snippets

#### Example Access Switch VLAN Configuration (BLDGA-F1-SW1)
```
vlan 10
 name Computer_Science
vlan 20
 name Business
vlan 110
 name Wireless
!
interface GigabitEthernet0/1
 description Trunk to Distribution
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,40,50,60,70,80,100,110,120
!
interface FastEthernet0/1
 description CS Lab PC
 switchport mode access
 switchport access vlan 10
!
interface FastEthernet0/24
 description AP-A-F1-01
 switchport mode access
 switchport access vlan 110
```

#### Example Distribution / Core SVI + OSPF (CORE-SW1 or Dist)
```
ip routing
!
interface Vlan10
 description CS Gateway
 ip address 10.50.2.1 255.255.255.192
!
interface Vlan110
 description Wireless Gateway
 ip address 10.50.0.1 255.255.254.0
!
interface GigabitEthernet0/1
 description Backbone to Building B
 no switchport
 ip address 10.50.4.5 255.255.255.252
!
router ospf 1
 router-id 1.1.1.1
 network 10.50.0.0 0.0.255.255 area 0
 passive-interface default
 no passive-interface GigabitEthernet0/1
```

#### DHCP Example (on Core or Server)
```
ip dhcp excluded-address 10.50.2.1 10.50.2.10
ip dhcp pool CS-POOL
 network 10.50.2.0 255.255.255.192
 default-router 10.50.2.1
 dns-server 10.50.3.100
```

#### Firewall / NAT Notes (ASA)
- Outside interface: connected to ISP
- DMZ interface: WEB-DMZ1 and PROXY-DMZ1
- Inside interface: connected to Core
- Static NAT for web server
- Dynamic PAT for internal clients
- Access rules: permit Outside → DMZ web ports; deny Outside → Inside

### Implementation Tips for Packet Tracer
1. Place buildings in separate areas of the workspace and use text labels + rectangles.
2. Use copper for access, fiber (or labeled) for building-to-building.
3. Power on all devices.
4. Configure basic management IPs first, then VLANs/trunks, then routing, then DHCP, then security.
5. Test layer-by-layer (ping gateway → ping other VLAN → ping Internet).
6. For wireless: set AP SSID and security, connect clients, verify association.

### Servers in Building A Server Room
- APP-SRV1, APP-SRV2
- FILE-SRV1 (primary), BACKUP-SRV1
- PRINT-SRV1
- NAS-SRV1
- UPS (label a device or just document)
- IDS-IPS1 (inline or mirrored)
- KMS (labeled management server)
- CAMPUS-FW1
- Appropriate switches

This guide plus the addressing plan should allow rapid construction of a working topology that meets all lab requirements.
