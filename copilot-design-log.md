# GitHub Copilot Design Log

GitHub Copilot Chat was used as a design aid. Every recommendation was checked against the lab requirements, my
addressing plan (`ip-addressing.md`) and Cisco Packet Tracer 9.0.1 before anything was used. Nothing below is
treated as correct just because Copilot produced it.

- Tool: GitHub Copilot Chat (github.com), model selector "Auto"
- Conversation: https://github.com/copilot/c/a89176fa-9d98-4ad3-a209-a28198225c0c
- Screenshots of each reply: `screenshots/copilot/01.png` ... `08.png`, follow-ups `F1.png`, `F1b.png`, `F2.png`, `F3.png`, `F4.png`, `F4b.png`
- Quotes below are copied from the replies. "..." marks text left out for length.

| # | Topic | Decision |
|---|---|---|
| 1 | Endpoint count | No usable answer (my prompt error). Redone in F1, where Copilot miscounted Building A (caught error) |
| 2 | VLSM plan | Partly accepted, modified |
| 3 | ASA NAT / DMZ / ACL | Accepted core syntax, corrected addressing and ICMP |
| 4 | OSPF design | Accepted single area, changed default-route origination (F3, confirmed) |
| 5 | 3560 access template | Accepted security parts, **rejected native VLAN 10 and LACP, corrected in F2**. AP trunks later restored after PT testing |
| 6 | IT Sandbox ACL | Accepted with small changes |
| 7 | Wireless security / AP discovery | Accepted |
| 8 | Wireless troubleshooting order | Accepted with corrections (F4, all fixed) |

---

## Interaction 1 - Endpoint count
**Prompt:** "Here are the building specs for a 3-building campus: [paste Building A/B/C facilities]. Count the wired
endpoints per building, counting every office as one workstation plus one printer. Show the math."

**Copilot:** "Please paste the Building A/B/C facilities data (room types, counts, and other endpoint details). I'll
calculate the totals and show the math."

**Decision: no recommendation to evaluate.** I sent the prompt with the placeholder still in it, so Copilot correctly
asked for the data instead of guessing. I counted the endpoints by hand (A = 20 + 10 + 10 lecture PCs + 18 x 2 = 76,
B = 15 + 9 + 14 x 2 = 52, C = 8 + 11 x 2 = 30) and sent the real data as follow-up F1 to check my count.

### Follow-up F1 (facilities data)
**Prompt:** "Sorry, my first message sent the placeholder instead of the data. Here are the facilities: Building A: 12
classrooms and 18 faculty/staff offices. Computer Lab A has 20 networked computers, Computer Lab B has 10. The other 10
classrooms each have 1 networked lecture computer. ..." (Buildings B and C as in my count above) "Count the wired
endpoints per building (every office = 1 workstation + 1 printer) and show the math."
**Copilot (quotes):** "**Total: 12 + 20 + 10 + 36 = 78 wired endpoints**" (it listed "Classrooms: 12 lecture
computers" and both labs separately), "**Total: 9 + 15 + 28 = 52 wired endpoints**", "**Total: 8 + 22 = 30 wired
endpoints**", and a table ending "**Campus total** | **160**".

**Checked:** Building B (52) and Building C (30) match my count. Building A is wrong. My data said Building A has 12
classrooms, but two of them are Computer Lab A and Computer Lab B, and "The other 10 classrooms each have 1 networked
lecture computer." Copilot counted all 12 classrooms as lecture computers and then counted the two labs again, so the
two lab rooms were counted twice. The correct figure is 10 + 20 + 10 + 36 = 76.

**Decision: rejected (caught error).** I kept my own numbers: A = 76, B = 52, C = 30, campus total 158 wired endpoints.
These are the numbers used to size the user VLANs in `ip-addressing.md`.

---

## Interaction 2 - VLSM plan
**Prompt:** "Using 10.50.0.0/16, create a VLSM plan for these networks: CS 35 hosts, Engineering 34, Business 25, Math
18, Humanities 16, Arts 14, Administration 10, IT-Ops 6, IT Sandbox 12, Servers 8, Wireless 300, DMZ 3, plus /30
links. Add 50% growth to user VLANs. Allocate largest first and list the network, mask, gateway, range and broadcast
for each."

**Copilot (summary + quotes):** applied 50% growth ("Administration 10 x 1.5 -> 15", "Wireless 300 x 1.5 -> 450"),
left Servers and DMZ at their stated sizes ("Servers and DMZ are infrastructure networks, so I left them at their
stated sizes"), and allocated Wireless 10.50.0.0/23, CS/Engineering/Business /26s from 10.50.2.0, Math, Humanities,
IT Sandbox, Arts and Administration /27s, "IT-Ops | 9 | 10.50.3.96/28", "Servers | 8 | 10.50.3.112/28", "DMZ | 3 |
10.50.3.128/29", and only one link: "Since you didn't specify how many point-to-point links you need, I've shown the
first /30 and the allocation pattern."

**Checked:** every network, gateway, range and broadcast is correct and nothing overlaps. Administration (15 hosts
with growth) correctly got a /27, because a /28 has only 14 usable addresses. IT-Ops /28 is also right.

**Decision: modified.**
- Kept: the /23 wireless, the three /26s, the /27 sizes and the largest-first method (my plan uses the same sizes).
- Changed: I add 100% growth to servers, DMZ and infrastructure, so Servers became a /27 (10.50.2.192/27) and the DMZ
  a /28 (10.50.3.176/28). A /29 DMZ with 3 hosts has no room for the proxy, a second web server or the DMZ switch.
- Changed: Copilot showed one /30. My design needs 10 point-to-point /30 links (core-core, core-distribution, core-IPS, IPS-ASA),
  so all /30s were placed in 10.50.4.0/24, away from the VLAN blocks.
- Added: management/infrastructure VLANs (91, 92, 93, 99) that my prompt did not mention.
- Order differs from mine after the /26s because equal-size blocks can go in any order; both are valid.

---

## Interaction 3 - ASA NAT, DMZ and inbound ACL
**Prompt:** "Write a Cisco ASA 5506-X config for Packet Tracer with inside/outside/dmz interfaces, PAT for
10.50.0.0/16, static NAT for a DMZ web server 10.50.3.178 to 203.0.113.5, and an ACL allowing only HTTP/HTTPS from the
Internet to the web server."

**Copilot (quotes):**
- "**Addressing note:** the earlier VLSM plan put the DMZ at 10.50.3.128/29, which does not contain 10.50.3.178. This
  config places the server in the otherwise unused 10.50.3.176/28 subnet, with 10.50.3.177 as its gateway."
- Outside `ip address 198.51.100.2 255.255.255.0`, inside `ip address 172.16.255.1 255.255.255.252`, DMZ
  `ip address 10.50.3.177 255.255.255.240`.
- `object network INSIDE-NET` / `subnet 10.50.0.0 255.255.0.0` / `nat (inside,outside) dynamic interface`
- `object network WEB-SERVER` / `host 10.50.3.178` / `nat (dmz,outside) static 203.0.113.5`
- "For modern ASA NAT syntax, the ACL uses the server's real (private) IP." /
  `access-list OUTSIDE-IN extended permit tcp any host 10.50.3.178 eq 80` (and `eq 443`) /
  `access-group OUTSIDE-IN in interface outside`

**Checked:**
- Correct: object NAT (8.3+ syntax, which PT's ASA uses), ACL written against the real IP 10.50.3.178, only 80/443
  permitted, implicit deny for everything else.
- The DMZ note was caused by Copilot's own /29 from Interaction 2. Its choice, 10.50.3.176/28 with gateway .177, happens
  to be exactly the DMZ in my plan, so I kept it.
- Problem: the static NAT address 203.0.113.5 is not in the example outside subnet 198.51.100.0/24. Without that, the
  edge router would have no route or ARP for 203.0.113.5. I put the outside interface in 203.0.113.0/29 (ASA .2, edge
  router .1) so the PAT and static NAT addresses are on the outside link.
- Problem: no `inspect icmp`. Without it the ASA drops the echo replies to inside hosts, so pings to the Internet fail
  even though NAT works. I added `inspect icmp` to `policy-map global_policy` (along with dns and http).
- Changed: inside transit 172.16.255.0/30 replaced with my 10.50.4.36/30 link to IPS-RTR1; added the PROXY-DMZ1 object.

**Decision: modified (core syntax accepted, addressing and ICMP inspection corrected).**

---

## Interaction 4 - OSPF design
**Prompt:** "Design OSPF for 2 core and 3 distribution Layer 3 switches connected by /30 routed links, with a default
route to the Internet through an inline router in front of a firewall. Should I use one area or several?"

**Copilot (quotes):** "use one OSPF area: area 0. That's simpler to operate and troubleshoot, and this topology is too
small to benefit much from multiple areas." "make user-facing SVIs passive" ... "Use OSPF point-to-point network type on
the /30s." "Keep the firewall and inline Internet router outside the campus OSPF domain unless there's a specific
reason to run OSPF across that boundary." "Have the core switch or switches that have a working path to the firewall
originate the default into OSPF." The example config had `passive-interface default` and `no passive-interface` on
the links but no `default-information originate` line ("Configure the firewall-facing static default and default
origination according to your firewall's inside addressing and redundancy design.").

**Decision: modified.**
- Accepted: single area 0, `passive-interface default` with `no passive-interface` only on routed links, fixed router
  IDs.
- Changed: in my topology the inline router (IPS-RTR1, the 2911 running IOS IPS) is the only device with a path to the
  ASA, and both cores connect to it. So IPS-RTR1 runs OSPF and holds `ip route 0.0.0.0 0.0.0.0 10.50.4.38` plus
  `default-information originate`; the cores do not originate a default. This is the "specific reason" Copilot
  mentions for running OSPF on the inline router. The ASA stays outside OSPF, as Copilot suggested.
- Not used: OSPF authentication and loopback router IDs (kept simple for the lab).
- Follow-up F3 asks Copilot to confirm the IPS-RTR1 config.

### Follow-up F3
**Prompt:** "In my topology the static default route to the ASA lives on the inline 2911 router (IPS-RTR1) ... Show the
OSPF config for IPS-RTR1 with the static default to the ASA inside address 10.50.4.38 and default-information
originate, and confirm the cores and distribution switches will then learn an O*E2 default."
**Copilot (quotes):** "Yes. If IPS-RTR1 has the static default in its routing table and advertises it into the same OSPF
domain, the cores ... will learn it as an `O*E2` default. Cisco's default external metric type is E2." Its config: `ip route 0.0.0.0 0.0.0.0 10.50.4.38` / `router ospf 10` /
`router-id <IPS-RTR1-router-id>` / `default-information originate`. It also explained that "Without `always`, the
default is withdrawn from OSPF if the static route disappears," and to verify with `show ip route`, expecting
`O*E2  0.0.0.0/0 [110/1] via <IPS-RTR1-next-hop>`.

**Checked:** the commands and the O*E2 explanation are correct, and leaving out `always` is what I want: if the link
to the ASA fails, the cores stop sending Internet traffic toward IPS-RTR1. Copilot assumed "OSPF process 10"; every
device in my build uses `router ospf 1`, so I kept process 1. In pilot testing the core showed
`O*E2 0.0.0.0/0 [110/1] via 10.99.0.6`, which is the same result Copilot predicted.

**Decision: accepted** (with my own process ID, router ID and network statements).

---

## Interaction 5 - 3560 access-switch template (correction)
**Prompt:** "Write a Catalyst 3560 access-switch config: an LACP EtherChannel trunk to the distribution switch, access
ports for VLANs 10 and 20, AP ports, unused ports shut down, SSH-only management restricted by an ACL."

**Copilot (quotes):** `interface range GigabitEthernet0/1 - 2` / `switchport trunk encapsulation dot1q` /
`switchport trunk native vlan 10` / `switchport trunk allowed vlan 10,20` / `channel-group 1 mode active`; AP ports
"Fa0/17-18 connect to APs that tag client traffic for VLANs 10/20" configured as trunks; unused ports
`description UNUSED` / `shutdown`; `line vty 0 15` / `login local` / `transport input ssh` /
`access-class SSH-MGMT in`; `crypto key generate rsa modulus 2048`; management SVI on `interface vlan 10`.

**Checked:**
- Correct and kept: `switchport trunk encapsulation dot1q` (required on the 3560), `transport input ssh`,
  `access-class` on the VTY lines, `login local`, BPDU guard and PortFast on edge ports, unused ports shut down.
- Wrong for my design: **native VLAN 10.** VLAN 10 is my Computer Science user VLAN (10.50.2.0/26). Making a user VLAN
  the native VLAN puts untagged traffic into production and helps VLAN-hopping. I use an unused native VLAN 998 on
  every trunk.
- Changed: **LACP to PAgP.** My own prompt asked for LACP, but in Packet Tracer 9.0.1 tests an LACP bundle to an
  access switch stayed suspended (`Po1(SD)`, members `(s)`), while PAgP `desirable` came up on every test (`(SU)`, `(P)`).
  All switches are Cisco, so I use `channel-group 1 mode desirable` on both ends.
- At first rejected, later restored: AP ports as trunks. I thought my LAP-PT access points tunnel all client traffic
  to the WLC over CAPWAP, so I asked for access ports in the infrastructure VLAN (see F2). Packet Tracer testing
  proved me wrong (see the note under F2).
- Changed: management on infrastructure VLAN 91-93 instead of user VLAN 10; RSA modulus 1024 (what my PT build uses);
  unused ports are also moved to parking VLAN 999 before shutdown.

**Decision: modified / partly rejected.** I sent the correction as follow-up F2.

### Follow-up F2 (correction)
**Prompt:** "Two problems with the 3560 template. First, native VLAN 10 conflicts with my design ... Use an unused,
non-routed native VLAN 998 on both ends of every trunk. Second, Packet Tracer 9.0.1 testing showed my LACP bundles to
some access switches staying suspended while PAgP came up reliably ... use PAgP: channel-group 1 mode desirable on both
sides. Also, my lightweight APs run CAPWAP in local mode, so their ports should be access ports in the building
infrastructure VLAN (VLAN 91), not trunks."
**Copilot (quotes):** `! Native VLAN 998 on both ends of every trunk` / `interface range GigabitEthernet0/1 - 2` /
`switchport trunk native vlan 998` / `switchport trunk allowed vlan 10,20,91,998` / `switchport nonegotiate` /
`channel-group 1 mode desirable`, the same trunk settings under `interface Port-channel1`, and
`! Lightweight APs in local mode use access ports in VLAN 91` / `interface range FastEthernet0/17 - 18` /
`switchport mode access` / `switchport access vlan 91` / `spanning-tree portfast` / `spanning-tree bpduguard enable`.
"Configure VLAN 998 as an unused, non-routed black-hole VLAN on both the access and distribution switches, and
configure PAgP as `desirable` on both ends."

**Checked:**
- Native VLAN 998, `channel-group 1 mode desirable` and the matching Port-channel1 settings are what I asked for and
  are correct. Copilot also added `switchport nonegotiate` (turns off DTP) and an explicit allowed list, which I kept.
- Not used: 998 in the allowed list. The native VLAN does not need to be in the allowed list for the trunk to work,
  and my trunks allow only the VLANs that each building uses.
- The AP part followed my instruction, but my instruction was wrong. In the Packet Tracer pilot, wireless clients
  associated to CAMPUS-WIFI with WPA2-Enterprise but got 169.254.x addresses, and the core had no DHCP bindings for
  VLAN 120. The PT lightweight AP puts client traffic on its own wired port tagged with the WLAN's VLAN, and every
  Cisco Packet Tracer WLC example I checked trunks its AP ports. So Copilot's original trunked AP ports in
  Interaction 5 were closer to right for Packet Tracer than my correction. Copilot accepted my wrong correction
  without questioning it.

**Decision: partly accepted.** Kept native VLAN 998, PAgP `desirable` and `nonegotiate`. AP ports in the final build
are trunks with native VLAN 91/92/93 (AP management, DHCP option 43) and VLAN 120 tagged for wireless clients. VLAN 120
is also carried to the cores over Layer 2 trunks, so wireless clients still use the HSRP gateway 10.50.0.1.

---

## Interaction 6 - IT Sandbox ACL
**Prompt:** "Write an extended ACL for VLAN 80 (10.50.3.0/27) so the IT Sandbox can use DHCP, DNS (10.50.2.202) and the
Internet but cannot reach anything else in 10.50.0.0/16. Where should it be applied?"

**Copilot (quotes):** "Apply the ACL **inbound on the VLAN 80 SVI**" ... `permit udp any eq 68 any eq 67` /
`permit udp 10.50.3.0 0.0.0.31 host 10.50.2.202 eq 53` / `permit tcp 10.50.3.0 0.0.0.31 host 10.50.2.202 eq 53` /
`deny ip 10.50.3.0 0.0.0.31 10.50.0.0 0.0.255.255` / `permit ip 10.50.3.0 0.0.0.31 any` /
`interface Vlan80` / `ip access-group VLAN80-IN in`. It also noted "it does not prevent same-VLAN hosts from
communicating directly at Layer 2."

**Checked:** placement (inbound on SVI 80) and order (permits, then deny 10.50.0.0/16, then permit any) are right, and
DHCP is permitted before the deny.

**Decision: accepted with small changes.** My `SANDBOX-IN` uses the same order. Differences: `permit udp any any eq
bootps` for DHCP (same effect), an added `permit icmp 10.50.3.0 0.0.0.31 host 10.50.3.1` so sandbox hosts can ping
their own gateway in tests, and DNS over UDP only. Internet access is still controlled by the ASA.

---

## Interaction 7 - Wireless security and AP discovery
**Prompt:** "What is the strongest wireless security I can configure in Packet Tracer 9 for a campus-wide single SSID
with a WLC-2504 and lightweight APs on different subnets? How do the APs find the WLC?"

**Copilot (quotes; the reply included a "Bing results" web-search line):** "**WPA3**: **NOT supported** in Cisco Packet
Tracer 9." "**WPA2 with 802.1X (RADIUS)**: Supported for learning, but simulation is limited and mostly for
authentication demonstration." "**DHCP Option 43**: **Supported in Packet Tracer.** You can configure a DHCP server with
Option 43 pointing APs to the WLC's management IP on another subnet." It added that DNS discovery is "Partial/Flaky"
and told me to "be sure to use the correct hex encoding for the WLC IP in the Option 43 field."

**Checked:** this matches what the PT 9.0.1 WLC offers (no WPA3; WPA2-Enterprise against a RADIUS server works).
APs on different subnets need a Layer 3 discovery method, and option 43 is the reliable one.

**Decision: accepted.** One SSID "CAMPUS-WIFI" with WPA2-Enterprise (AES) authenticated by AAA-SRV1 (RADIUS); every
building's AP pool has `option 43 ip 10.50.3.228`. Instead of hand-encoding hex, I use the IOS `option 43 ip` form,
which Packet Tracer's DHCP server accepts. I did not use WPA2-PSK, because a shared key for a whole campus is weaker
than per-user 802.1X.

---

## Interaction 8 - Troubleshooting a wireless client with no Internet access
**Prompt:** "A wireless client in Building C gets an IP address but can't reach the Internet, while wired clients can.
List the checks in order, using Packet Tracer show commands."

**Copilot (summary):** nine ordered steps: client IP/gateway, WLAN-to-VLAN mapping on the WLC (`show wlan summary`,
"CLI if available"), AP join (`show ap summary`), client/DHCP, routing on distribution/core (`show ip route`,
`show interface trunk`), DHCP relay, ACLs and firewall ("Verify the ASA has NAT/PAT for the wireless subnet"), default
route and NAT (`show ip ospf neighbor`, `show nat translations`, `show xlate`, `show conn`), then progressive pings
including `ping 10.50.80.1`.

**Checked:**
- Good: the order from client to gateway to routing to NAT, and checking the ASA's NAT for the wireless subnet.
- Missing: no HSRP check, but the wireless gateway 10.50.0.1 is an HSRP virtual IP on CORE-SW1/CORE-SW2 (VLAN 120);
  I added `show standby brief` right after the client check.
- Wrong address: `ping 10.50.80.1` is not in my plan (VLAN 80 is 10.50.3.0/27). The wireless gateway is 10.50.0.1.
- `show nat translations` is not a valid ASA command (it is `show xlate` / `show nat`); and the WLC in PT is configured
  through its web GUI, so the WLC CLI steps are done in the GUI.

**Decision: accepted with corrections**, sent as follow-up F4. The corrected order will be used in `verification.md`.

### Follow-up F4
**Prompt:** "Your checklist misses the first-hop redundancy check: the wireless gateway 10.50.0.1 is an HSRP virtual IP
shared by CORE-SW1 and CORE-SW2 on VLAN 120. Also, 10.50.80.1 is not an address in my plan ... On the ASA, show nat
translations is not a valid command. Please add an HSRP step with the right show command and fix those two items in
the ordered list."
**Copilot (summary + quotes):** a corrected nine-step list. Step 1 checks the client and "default gateway 10.50.0.1".
Step 2 is new: "**Check the wireless VLAN's HSRP gateway on both cores**" with `show standby brief`, "Confirm VLAN 120
has virtual IP 10.50.0.1, with one core active and the other standby." Step 5 checks "VLAN 120 and its Layer 2 path"
(`show vlan brief`, `show interfaces trunk`). Step 8 uses `show access-lists` / `show nat` / `show xlate` and says
"`show nat translations` is not a valid ASA command." Step 9 starts the pings with `ping 10.50.0.1`.

**Checked:** all three corrections are in: the HSRP step with the right command, the gateway 10.50.0.1 instead of
10.50.80.1, and valid ASA commands. The WLC CLI steps are still marked "If supported", which is fine because I use
the WLC web GUI in Packet Tracer.

**Decision: accepted.** This order is the troubleshooting order in `verification.md`. Step 5 (VLAN 120 and its Layer 2
path) is the check that found the real wireless fault in my pilot, where VLAN 120 never reached the AP ports.

---

## What I learned about using Copilot here
- Copilot was reliable on syntax and general design (single-area OSPF, object NAT with the real IP, SVI ACL placement)
  and was honest about Packet Tracer limits (WPA3).
- It did not know my design, so it made locally reasonable choices that conflicted with it: a user VLAN as native
  VLAN, a DMZ /29 with no growth, a static NAT address outside the outside subnet, and an address (10.50.80.1) that is
  not in my plan.
- It does not test anything. LACP vs PAgP, `inspect icmp` and the AP port mode were settled by testing in Packet
  Tracer, not by the chat.
- It made simple counting mistakes (F1 counted two lab rooms twice), so every number has to be checked by hand.
- It agrees with corrections too easily. In F2 it rewrote the AP ports exactly the way I asked, even though my
  correction was wrong for Packet Tracer. A correction I give it still has to be tested.
