# IPv4 Addressing Plan — Campus Area Network
## Starting Block: 10.50.0.0/16

All subnets are non-overlapping and sized using VLSM based on calculated host requirements + growth allowance.

### Subnet Calculation Methodology
For each network:
1. Count required hosts (end devices + infrastructure on that subnet)
2. Add growth allowance
3. Determine minimum host bits needed (2^n - 2 ≥ required + growth)
4. Choose CIDR prefix
5. Calculate network, usable range, broadcast, gateway

---

### Departmental and Special Networks

| VLAN | Department/Purpose          | Network Address | CIDR Prefix | Subnet Mask     | Default Gateway | Usable Host Range          | Broadcast Address | Required Hosts | Growth | Host Bits | Notes |
|------|-----------------------------|-----------------|-------------|-----------------|-----------------|----------------------------|-------------------|----------------|--------|-----------|-------|
| 10   | Computer Science            | 10.50.2.0       | /26         | 255.255.255.192 | 10.50.2.1       | 10.50.2.2 – 10.50.2.62     | 10.50.2.63        | 45         | 15     | 6         | Labs A/B + CS offices/classrooms |
| 20   | Business                    | 10.50.2.64      | /26         | 255.255.255.192 | 10.50.2.65      | 10.50.2.66 – 10.50.2.126   | 10.50.2.127       | 25         | 30     | 6         | Business offices + classrooms |
| 30   | Engineering                 | 10.50.2.128     | /26         | 255.255.255.192 | 10.50.2.129     | 10.50.2.130 – 10.50.2.190  | 10.50.2.191       | 35         | 25     | 6         | Lab C + Engineering spaces |
| 40   | Mathematics and Science     | 10.50.2.192     | /27         | 255.255.255.224 | 10.50.2.193     | 10.50.2.194 – 10.50.2.222  | 10.50.2.223       | 18         | 10     | 5         | Math/Science offices + classrooms |
| 50   | Humanities                  | 10.50.2.224     | /27         | 255.255.255.224 | 10.50.2.225     | 10.50.2.226 – 10.50.2.254  | 10.50.2.255       | 12         | 15     | 5         | Humanities spaces |
| 60   | Arts and Communication      | 10.50.3.0       | /27         | 255.255.255.224 | 10.50.3.1       | 10.50.3.2 – 10.50.3.30     | 10.50.3.31        | 12         | 15     | 5         | Arts spaces |
| 70   | Administration              | 10.50.3.32      | /27         | 255.255.255.224 | 10.50.3.33      | 10.50.3.34 – 10.50.3.62    | 10.50.3.63        | 15         | 12     | 5         | Admin offices |
| 80   | IT Sandbox                  | 10.50.3.64      | /27         | 255.255.255.224 | 10.50.3.65      | 10.50.3.66 – 10.50.3.94    | 10.50.3.95        | 8          | 18     | 5         | Isolated testing network |
| 100  | Servers                     | 10.50.3.96      | /27         | 255.255.255.224 | 10.50.3.97      | 10.50.3.98 – 10.50.3.126   | 10.50.3.127       | 12         | 15     | 5         | App, File, Backup, Print, NAS |
| 110  | Wireless Clients            | 10.50.0.0       | /23         | 255.255.254.0   | 10.50.0.1       | 10.50.0.2 – 10.50.1.254    | 10.50.1.255       | 100        | 400    | 9         | Campus-wide single SSID |
| 120  | Network Management          | 10.50.3.128     | /27         | 255.255.255.224 | 10.50.3.129     | 10.50.3.130 – 10.50.3.158  | 10.50.3.159       | 16         | 12     | 5         | Switches, routers, APs, IDS |
| 130  | DMZ                         | 10.50.3.160     | /28         | 255.255.255.240 | 10.50.3.161     | 10.50.3.162 – 10.50.3.174  | 10.50.3.175       | 4          | 8      | 4         | Proxy + Public Web Server |

### Point-to-Point Backbone Links (/30)
| Link Description              | Network Address | CIDR | Subnet Mask     | Usable Addresses | Notes |
|-------------------------------|-----------------|------|-----------------|------------------|-------|
| Core ↔ Building A Dist        | 10.50.4.0       | /30  | 255.255.255.252 | .1 – .2          | Fiber |
| Core ↔ Building B Dist        | 10.50.4.4       | /30  | 255.255.255.252 | .5 – .6          | Fiber |
| Core ↔ Building C Dist        | 10.50.4.8       | /30  | 255.255.255.252 | .9 – .10         | Fiber |
| Firewall Inside ↔ Core        | 10.50.4.12      | /30  | 255.255.255.252 | .13 – .14        | |
| Firewall Outside ↔ ISP        | 203.0.113.0     | /30  | 255.255.255.252 | .1 – .2          | Public simulation |

### Detailed Calculations Example (Computer Science VLAN 10)
- Required hosts: 45 (Lab A:20, Lab B portion or related, offices, printers, classrooms)
- Growth allowance: 15
- Total needed: 60
- Host bits required: 6 (2^6 - 2 = 62 ≥ 60)
- CIDR prefix: /26
- Subnet mask: 255.255.255.192
- Network: 10.50.2.0
- First usable: 10.50.2.2 (gateway is .1)
- Last usable: 10.50.2.62
- Broadcast: 10.50.2.63
- Default Gateway: 10.50.2.1 (SVI on distribution/core switch)

*(Similar calculations apply to all other networks as summarized in the table above.)*

### Allocation Order
Largest subnets allocated first from 10.50.0.0/16 to minimize fragmentation:
1. Wireless /23 (10.50.0.0/23)
2. Departmental /26s and /27s sequentially in 10.50.2.0–10.50.3.0 range
3. Infrastructure and links in 10.50.4.0 range

All networks leave significant unused space in the /16 for future expansion.
