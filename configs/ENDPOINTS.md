# Representative endpoints. DHCP clients get address/mask/gateway/DNS from their building distribution switch.
# Static devices use addresses inside the DHCP-excluded range.

| Hostname | PT model | Location | Switch/port | VLAN | Addressing |
|---|---|---|---|---|---|
| PC-A-LABA-01 | PC-PT | Bldg A F1 - Computer Lab A (CS) | BLDGA-F1-SW1 Fa0/1 | 10 COMP-SCI | DHCP |
| PC-A-LABB-01 | PC-PT | Bldg A F1 - Computer Lab B (Business) | BLDGA-F1-SW1 Fa0/9 | 20 BUSINESS | DHCP |
| PC-A-ADM-01 | PC-PT | Bldg A F1 - Administration office | BLDGA-F1-SW1 Fa0/15 | 70 ADMINISTRATION | DHCP |
| PR-A-ADM-01 | Printer-PT | Bldg A F1 - Administration office printer | BLDGA-F1-SW1 Fa0/16 | 70 ADMINISTRATION | static 10.50.3.130/27 gw 10.50.3.129 dns 10.50.2.202 |
| PC-A-CS-OFF01 | PC-PT | Bldg A F2 - CS faculty office | BLDGA-F2-SW1 Fa0/1 | 10 COMP-SCI | DHCP |
| PR-A-CS-01 | Printer-PT | Bldg A F2 - CS office printer | BLDGA-F2-SW1 Fa0/2 | 10 COMP-SCI | static 10.50.2.2/26 gw 10.50.2.1 dns 10.50.2.202 |
| PC-A-BUS-OFF01 | PC-PT | Bldg A F2 - Business faculty office | BLDGA-F2-SW1 Fa0/7 | 20 BUSINESS | DHCP |
| PC-A-IT-01 | PC-PT | Bldg A F2 - IT department workstation | BLDGA-F2-SW1 Fa0/13 | 90 IT-OPS | DHCP |
| PC-A-SBX-01 | PC-PT | Bldg A F2 - IT Sandbox test PC | BLDGA-F2-SW1 Fa0/17 | 80 IT-SANDBOX | DHCP |
| PC-B-LABC-01 | PC-PT | Bldg B F1 - Computer Lab C (Engineering) | BLDGB-F1-SW1 Fa0/1 | 30 ENGINEERING | DHCP |
| PC-B-MATH-01 | PC-PT | Bldg B F1 - Math & Science lecture PC | BLDGB-F1-SW1 Fa0/11 | 40 MATH-SCIENCE | DHCP |
| PC-B-ENG-OFF01 | PC-PT | Bldg B F2 - Engineering office | BLDGB-F2-SW1 Fa0/1 | 30 ENGINEERING | DHCP |
| PR-B-ENG-01 | Printer-PT | Bldg B F2 - Engineering office printer | BLDGB-F2-SW1 Fa0/2 | 30 ENGINEERING | static 10.50.2.66/26 gw 10.50.2.65 dns 10.50.2.202 |
| PC-B-MATH-OFF01 | PC-PT | Bldg B F2 - Math & Science office | BLDGB-F2-SW1 Fa0/9 | 40 MATH-SCIENCE | DHCP |
| PC-C-HUM-01 | PC-PT | Bldg C F1 - Humanities lecture PC | BLDGC-F1-SW1 Fa0/1 | 50 HUMANITIES | DHCP |
| PC-C-ARTS-01 | PC-PT | Bldg C F1 - Arts & Comm lecture PC | BLDGC-F1-SW1 Fa0/9 | 60 ARTS-COMM | DHCP |
| PC-C-HUM-OFF01 | PC-PT | Bldg C F2 - Humanities office | BLDGC-F2-SW1 Fa0/1 | 50 HUMANITIES | DHCP |
| PR-C-HUM-01 | Printer-PT | Bldg C F2 - Humanities office printer | BLDGC-F2-SW1 Fa0/2 | 50 HUMANITIES | static 10.50.3.34/27 gw 10.50.3.33 dns 10.50.2.202 |
| PC-C-ARTS-OFF01 | PC-PT | Bldg C F2 - Arts & Comm office | BLDGC-F2-SW1 Fa0/9 | 60 ARTS-COMM | DHCP |
| KMS-ADMIN1 | PC-PT | Server room - KMS administrative access station (keyboard/monitor console for IT admins) | SRVRM-SW1 Fa0/21 | 99 INFRA-CORE | static 10.50.3.230/28 gw 10.50.3.225 dns 10.50.2.202 |
| EXT-HOST1 | PC-PT | Simulated Internet | INET-SW1 Fa0/1 | n/a | static 192.0.2.10/24 gw 192.0.2.1 dns 192.0.2.80 |
| LT-A-F1-W01 | Laptop-PT + WPC300N (Wireless0) | Bldg A F1 (near AP-A-F1-01) | wireless SSID CAMPUS-WIFI | 120 WIRELESS | DHCP; WPA2-Enterprise AES user wifi-staff |
| LT-A-F2-W01 | Laptop-PT + WPC300N (Wireless0) | Bldg A F2 (near AP-A-F2-02) | wireless SSID CAMPUS-WIFI | 120 WIRELESS | DHCP; WPA2-Enterprise AES user wifi-student |
| LT-B-F1-W01 | Laptop-PT + WPC300N (Wireless0) | Bldg B F1 (near AP-B-F1-01) | wireless SSID CAMPUS-WIFI | 120 WIRELESS | DHCP; WPA2-Enterprise AES user wifi-student |
| LT-C-F2-W01 | Laptop-PT + WPC300N (Wireless0) | Bldg C F2 (near AP-C-F2-01) | wireless SSID CAMPUS-WIFI | 120 WIRELESS | DHCP; WPA2-Enterprise AES user wifi-staff |
| LT-OUTDOOR-W01 | Laptop-PT + WPC300N (Wireless0) | Outdoor common area (near AP-OUTDOOR-01) | wireless SSID CAMPUS-WIFI | 120 WIRELESS | DHCP; WPA2-Enterprise AES user wifi-student |

# Lightweight APs (LAP-PT, PoE from the 3560-24PS access switch; DHCP + option 43 -> WLC 10.50.3.228)

| AP | Location | Switch/port | VLAN |
|---|---|---|---|
| AP-A-F1-01 | Building A Floor 1 | BLDGA-F1-SW1 Fa0/19 | 91 INFRA-A |
| AP-A-F1-02 | Building A Floor 1 | BLDGA-F1-SW1 Fa0/20 | 91 INFRA-A |
| AP-OUTDOOR-01 | Outdoor common area (between Buildings A, B, C) | BLDGA-F1-SW1 Fa0/21 | 91 INFRA-A |
| AP-A-F2-01 | Building A Floor 2 | BLDGA-F2-SW1 Fa0/21 | 91 INFRA-A |
| AP-A-F2-02 | Building A Floor 2 | BLDGA-F2-SW1 Fa0/22 | 91 INFRA-A |
| AP-B-F1-01 | Building B Floor 1 | BLDGB-F1-SW1 Fa0/19 | 92 INFRA-B |
| AP-B-F1-02 | Building B Floor 1 | BLDGB-F1-SW1 Fa0/20 | 92 INFRA-B |
| AP-B-F2-01 | Building B Floor 2 | BLDGB-F2-SW1 Fa0/19 | 92 INFRA-B |
| AP-B-F2-02 | Building B Floor 2 | BLDGB-F2-SW1 Fa0/20 | 92 INFRA-B |
| AP-C-F1-01 | Building C Floor 1 | BLDGC-F1-SW1 Fa0/19 | 93 INFRA-C |
| AP-C-F1-02 | Building C Floor 1 | BLDGC-F1-SW1 Fa0/20 | 93 INFRA-C |
| AP-C-F2-01 | Building C Floor 2 | BLDGC-F2-SW1 Fa0/19 | 93 INFRA-C |
| AP-C-F2-02 | Building C Floor 2 | BLDGC-F2-SW1 Fa0/20 | 93 INFRA-C |

# Non-network: UPS-SRVRM1 = 'Power Distribution Device' placed in the server room and labeled 'UPS (Uninterruptible Power Supply)'.
