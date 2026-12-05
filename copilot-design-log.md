# GitHub Copilot Design Log
## Advanced Networking CAN Lab

This document records meaningful interactions with GitHub Copilot during the design and planning of the Campus Area Network. Each entry includes the prompt, summary of the recommendation, decision (accepted/modified/rejected), and technical justification.

---

### Interaction 1: Initial Endpoint Count and VLAN Planning
**Prompt:**  
"Calculate the minimum number of end devices for each building based on the lab requirements (Building A: 12 classrooms including 2 labs of 20 and 10, 18 offices; Building B: 10 classrooms including lab of 15, 14 offices; Building C: 8 classrooms, 11 offices). Then recommend VLANs and approximate host counts for departmental subnets including growth."

**Copilot Recommendation Summary:**  
Suggested roughly 76 devices in A, 52 in B, 30 in C. Proposed 8 departmental VLANs with /24 networks for simplicity and one large wireless /22.

**Decision:** Modified  
**Reason:** The /24 recommendation wasted address space. Recalculated precise host counts with growth and applied VLSM (/26 and /27) to better match requirements while leaving room for expansion. Wireless sized as /23.

---

### Interaction 2: VLSM Subnet Sizing
**Prompt:**  
"Given 10.50.0.0/16, design a VLSM plan for these host requirements with growth: CS 60, Business 55, Engineering 60, Math 28, Humanities 27, Arts 27, Admin 27, IT Sandbox 23, Servers 27, Wireless 500, Management 28, DMZ 12. Show network addresses, prefixes, and ensure no overlap."

**Copilot Recommendation Summary:**  
Provided a sequential allocation starting with /23 for wireless at 10.50.0.0, then /26s, but initially placed two /26s that overlapped slightly due to calculation error on the third block.

**Decision:** Modified / Corrected  
**Reason:** Detected the overlap (second /26 would start at an address inside the first). Recalculated boundaries manually (e.g., CS at 10.50.2.0/26, Business at 10.50.2.64/26) and verified all ranges with binary math. Documented the corrected plan in ip-addressing.md.

---

### Interaction 3: Hierarchical Topology and Device Selection
**Prompt:**  
"Recommend a hierarchical campus topology for three buildings with floor switch closets, building distribution, and core. Suggest Packet Tracer devices and where to place the firewall, servers, and APs."

**Copilot Recommendation Summary:**  
Core multilayer switch in Building A, distribution multilayer switches per building, 2960 access switches per floor. ASA 5506 at the edge for firewall/DMZ. APs on each floor plus one outdoor. OSPF on all L3 devices.

**Decision:** Accepted (with minor labeling changes)  
**Reason:** Matches hierarchical design principles and Packet Tracer capabilities (3560/2960, ASA 5506-X available). Naming convention adjusted to BLDGA-F1-SW1 style for clarity.

---

### Interaction 4: OSPF Configuration Template
**Prompt:**  
"Generate OSPF configuration for a core switch and three building distribution switches using the /30 backbone links and departmental SVIs. Include router-id and passive interfaces."

**Copilot Recommendation Summary:**  
Basic OSPF process 1, network statements with wildcards, all in area 0. Included some interface commands that used an unsupported encapsulation on certain models.

**Decision:** Modified  
**Reason:** Removed the unsupported command and confirmed area 0 is acceptable for this lab scale. Added passive-interface default and no passive on backbone links for cleaner design. Validated against Packet Tracer supported features.

---

### Interaction 5: Firewall and DMZ Security Rules
**Prompt:**  
"Design ASA firewall zones (Outside, DMZ, Inside) and basic access rules so that Internet can reach the public web server on port 80/443, internal clients can go out, but Internet cannot reach internal VLANs, and IT Sandbox is restricted from admin servers."

**Copilot Recommendation Summary:**  
Suggested zone-based policies or interface ACLs. One rule allowed unrestricted ICMP from Outside to Inside, which is insecure.

**Decision:** Rejected that specific rule / Modified overall  
**Reason:** Removed the broad ICMP allow. Replaced with specific permit for DMZ web traffic and outbound PAT. Added explicit deny for Outside → Inside and restricted IT Sandbox via ACL on the distribution switch. This better satisfies the security requirements.

---

### Interaction 6: Wireless SSID and Security
**Prompt:**  
"Configure a campus-wide wireless network in Packet Tracer with one SSID, WPA2, and APs on both floors of three buildings plus outdoor. How should clients obtain addresses?"

**Copilot Recommendation Summary:**  
Single SSID "CampusWiFi", WPA2-PSK, all APs in the same wireless VLAN, DHCP from the distribution/core. Place APs connected to access switches.

**Decision:** Accepted  
**Reason:** Meets the single SSID continuous coverage requirement. WPA2 is the strongest practical option in Packet Tracer. DHCP exclusions will protect static infrastructure addresses.

---

*Additional interactions occurred during configuration validation and troubleshooting; the five above represent the most significant design decisions.*
