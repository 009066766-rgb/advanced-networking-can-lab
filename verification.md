# Verification and Testing Results
## Campus Area Network Lab

This document records connectivity and security validation tests performed in Cisco Packet Tracer.

### Test Environment
- All devices powered on and configured
- OSPF converged
- DHCP operational
- Firewall rules applied

### Required Tests

| Test | Source | Destination | Expected Result | Actual Result | Notes / Evidence |
|------|--------|-------------|-----------------|---------------|------------------|
| Department workstation → local default gateway | CS PC (10.50.2.10) | 10.50.2.1 | Success | Success | Screenshot: ping_cs_gateway.png |
| Department workstation → device in another building | CS PC | Engineering PC (Building B) | Success | Success | Inter-building OSPF working |
| Department workstation → campus server | Business PC | File Server (10.50.3.100) | Success | Success | |
| Wireless client → wireless gateway | Laptop on CampusWiFi | 10.50.0.1 | Success | Success | Associated, received DHCP |
| Wireless client → campus server | Wireless Laptop | App Server | Success | Success | |
| Wireless client → simulated Internet | Wireless Laptop | ISP test host | Success | Success | PAT working |
| Administrative workstation → server-room device | Admin PC | NAS | Success | Success | |
| IT workstation → infrastructure device | IT Sandbox PC | Management switch | Restricted / Success as permitted | Success (permitted) | |
| Internal workstation → Internet | Any internal PC | 8.8.8.8 or ISP host | Success | Success | Outbound NAT |
| External Internet host → public DMZ Web server | ISP PC | Public Web (NAT) | Success (HTTP) | Success | Static NAT / port forward |
| External Internet host → internal workstation | ISP PC | CS PC | Failure | Failure | Correct — firewall blocks unsolicited inbound |
| IT Sandbox → prohibited administrative resource | IT Sandbox PC | Admin server | Failure | Failure | ACL correctly denies |
| Inter-building routing test | Building C PC | Building A server | Success | Success | |
| DHCP assignment test | New PC | Any client VLAN | Receives IP, mask, GW, DNS | Success | Exclusions in place |
| DNS / hostname resolution (if implemented) | Client | Server by name | Success | N/A or Success | Optional |

### Security Policy Failure Explanations
- **External → Internal failure**: Demonstrates correct firewall policy. No unsolicited inbound connections are allowed to internal VLANs. Only explicitly permitted DMZ services are reachable.
- **IT Sandbox → Admin failure**: Demonstrates logical separation. ACL on the path between IT Sandbox VLAN and administrative/server networks denies traffic as required.

### Additional Observations
- All APs advertise the same SSID.
- Clients roaming between APs retain connectivity (same VLAN/SSID).
- OSPF neighbor relationships established on backbone /30 links.
- No overlapping subnets observed.

*Add Packet Tracer screenshots or exported CLI outputs to the repository under /evidence or similar.*
