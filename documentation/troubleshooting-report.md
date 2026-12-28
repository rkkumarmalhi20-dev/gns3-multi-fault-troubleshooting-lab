# Network Troubleshooting Case Study

## 1. Lab Title

**Multi-Layer Network Fault Remediation in GNS3: Interfaces, VLANs, IPv4, OSPF, DHCP and NTP**

> This is a deliberately misconfigured training lab, not a production incident.

---

## 2. Executive Summary

The lab network has two routers (R1, R2), two multilayer switches (IOU1, IOU2), six virtual PCs and a Debian server providing DHCP and NTP. Four user VLANs (IT, Accounting, HR, Management) are intended to receive addresses from the central server and reach each other through OSPF.

The pre-fix captures show faults on all four network devices and both server services: shut-down interfaces, wrong or missing IPv4 addresses, missing access-VLAN assignments, mismatched OSPF areas and timers, misplaced DHCP relay statements, an invalid DHCP scope and wrong NTP addresses. The post-fix captures prove four OSPF-speaking devices with FULL adjacencies, DHCP leases on five PCs and NTP associations on all four devices. **End-to-end reachability was not captured, and two defects remain visible in the final state** (Accounting VLAN absent from OSPF; one wrong DHCP broadcast address).

---

## 3. Scenario and Objective

| Intended behaviour | Basis | Confidence |
|---|---|---|
| Each VLAN uses its SVI as default gateway | Topology labels match post-fix SVI addresses | CONFIRMED |
| PCs receive addresses from 107.19.205.1 | Post-fix `show ip` on PCs | CONFIRMED |
| OSPF connects R1, R2, IOU1 and IOU2 | Post-fix OSPF output | CONFIRMED |
| Network devices take time from 107.19.205.1 | Post-fix NTP output | CONFIRMED |
| All VLANs can reach each other | Implied by the design; never tested on screen | INFERENCE |
| Internet access through NAT | NAT clouds and `ip nat` interface commands only | INFERENCE |

---

## 4. Network Topology

![Topology](../topology/topology.png)

```text
        NAT1                                   NAT2
         |                                      |
         R1 .197 ------ 107.19.205.196/30 ------ .198 R2
         | .202                                 | .194
   107.19.205.200/30                      107.19.205.192/30
         | .201                                 | .193
        IOU1                                   IOU2
      /  |   \                             /   |   |   \
 debian-1 PC1  PC2                       PC4  PC3  PC6  PC5
 |__ VLAN 2 _| VLAN 3                    |_VLAN 5_| |_VLAN 9_|
     IT        Accounting                    HR      Management

 debian-1 also connects to Cloud1.
```

The switch port that each PC connects to is **not visible** in the topology.

### IP/VLAN Table (post-fix)

Evidence numbers refer to the filenames in `evidence/`.

| Device | Interface | VLAN | IP Address | Subnet | Gateway | Evidence |
|---|---|---|---|---|---|---|
| R1 | Fa0/1 | - | 107.19.205.197 | /30 | Not visible | 26 |
| R1 | Fa0/0 | - | 107.19.205.202 | /30 | Not visible | 26 |
| R2 | Fa0/1 | - | 107.19.205.198 | /30 | Not visible | 27 |
| R2 | Fa0/0 | - | 107.19.205.194 | /30 | Not visible | 27 |
| IOU1 | Et0/3 | routed | 107.19.205.201 | /30 | Not visible | 25, 28 |
| IOU1 | Vlan2 | 2 (IT) | 107.19.205.62 | /26 | - | 25, 28 |
| IOU1 | Vlan3 | 3 (Accounting) | 107.19.205.190 | /27 (topology label) | - | 25 |
| IOU2 | Et1/0 | routed | 107.19.205.193 | /30 | Not visible | 24, 29 |
| IOU2 | Vlan5 | 5 (HR) | 107.19.205.158 | /27 | - | 24, 29 |
| IOU2 | Vlan9 | 9 (Management) | 107.19.205.126 | /26 | - | 24, 29 |
| debian-1 | Not visible | 2 (HIGH CONFIDENCE) | 107.19.205.1 | /26 | Not visible | 32-36 |
| PC1 | - | 2 | 107.19.205.5 | /26 | 107.19.205.62 | 32 |
| PC2 | - | 3 | Not visible | Not visible | Not visible | - |
| PC3 | - | 5 | 107.19.205.133 | /27 | 107.19.205.158 | 33 |
| PC4 | - | 5 | 107.19.205.132 | /27 | 107.19.205.158 | 34 |
| PC5 | - | 9 | 107.19.205.65 | /26 | 107.19.205.126 | 35 |
| PC6 | - | 9 | 107.19.205.66 | /26 | 107.19.205.126 | 36 |

PC VLAN membership is **HIGH CONFIDENCE** (topology labels plus leased subnet); no `show vlan brief` was captured.

---

## 5. Technologies Used

| Technology | Where Used | Evidence | Confidence |
|---|---|---|---|
| Access VLANs and SVIs | IOU1, IOU2 | 01-11, 24-25 | CONFIRMED |
| Port security (max 3, sticky) | IOU1, IOU2 pre-fix | 02-03, 08-09 | CONFIRMED |
| Spanning-tree PortFast / BPDU guard settings | IOU1, IOU2 pre-fix | 02-03, 08-09 | CONFIRMED |
| Inter-VLAN routing | IOU1, IOU2 SVIs | 24-25, 29 | HIGH CONFIDENCE (no traffic test) |
| IPv4 subnetting (/26, /27, /30) | Whole network | 24-36 | CONFIRMED |
| OSPF (process 1) | R1, R2, IOU1, IOU2 | 26-29 | CONFIRMED |
| DHCP with relay | debian-1, SVIs | 30, 32-36 | Service CONFIRMED; relay HIGH CONFIDENCE |
| NTP (chrony server, IOS clients) | debian-1, four devices | 31, 37-40 | CONFIRMED |
| NAT | R1, R2 | 13, 18 | Interface markings CONFIRMED; operation UNKNOWN |
| Syslog destination, SNMP community | All four devices | 05, 11, 15, 20 | CONFIRMED configured; operation UNKNOWN |
| Trunking | - | No trunk configuration visible | UNKNOWN |
| DNS | - | PC DNS field is blank | Not demonstrated |

---

# 6. Initial Faulty State

**Expected:** addressed interfaces up, VLAN ports assigned, OSPF adjacencies formed, clients leasing addresses and devices synchronised.

**Observed in configuration:** none of that was possible as configured, chiefly because the required interfaces were shut down.

**Which hosts could communicate, error messages, failed pings or traceroutes:** UNKNOWN. None were captured.

### Initial Evidence

| Evidence | Observation | Confidence |
|---|---|---|
| 01-06 | IOU1 ports, uplink and SVIs shut down; wrong addresses, helper, logging and NTP | CONFIRMED |
| 07-11 | IOU2 ports and uplink shut down; SVIs Vlan6/Vlan10 instead of Vlan5/Vlan9 | CONFIRMED |
| 12-16 | R1 interfaces shut down; wrong address, area, timer, NTP | CONFIRMED |
| 17-21 | R2 interfaces shut down; wrong address, area, timer | CONFIRMED |
| 22 | chrony permits two wrong subnets | CONFIRMED |
| 23 | DHCP scope has wrong range, mask, broadcast and gateway | CONFIRMED |

IOU1 and IOU2 record a last configuration change on 17 Dec 2026; post-fix clocks read 27 Dec 2026, which supports the before/after order.

---

# 7. Observed Symptoms

No user-facing symptom was captured. The table lists **expected symptoms derived from the configuration**. They are not observations.

| # | Expected symptom | Evidence | Affected area | Confidence |
|---|---|---|---|---|
| 1 | No link on user ports and uplinks | 02-04, 08-10, 13, 18 | Whole network | HIGH CONFIDENCE |
| 2 | No OSPF neighbours | 03, 09, 13, 18 | Inter-device routing | HIGH CONFIDENCE |
| 3 | Clients fail to obtain DHCP leases | 03, 09, 23 | All user VLANs | INFERENCE |
| 4 | R1 and IOU1 cannot synchronise time | 06, 16 | NTP | HIGH CONFIDENCE |
| 5 | NTP requests from some subnets refused | 22 | NTP | INFERENCE |

---

# 8. Troubleshooting Timeline

The captures show a **configuration audit** followed by verification. The order in which individual fixes were applied is UNKNOWN; the steps below follow dependency order.

### Step 1: Switch port and interface audit

**Test/Command:**
```text
show running-config
```
**Observed Output:** IOU1 Et0/0-0/3 and IOU2 Et0/0-0/3, Et1/0 are `shutdown`. IOU2 Et0/2 and Et0/3 have no access VLAN.

**Interpretation:** No host or uplink on these ports can forward traffic.

**Next Investigation:** SVIs and IP addressing.

**Finding:** CONFIRMED

**Evidence:** 02-04, 08-10

### Step 2: Layer 3 addressing audit

**Test/Command:**
```text
show running-config
```
**Observed Output:** Wrong or missing addresses on R1, R2, IOU1 and IOU2 (section 9).

**Interpretation:** Point-to-point peers were not in a common subnet and VLAN gateways did not exist.

**Next Investigation:** OSPF interface settings.

**Finding:** CONFIRMED

**Evidence:** 03, 05, 09, 11, 13, 18

### Step 3: OSPF parameter audit

**Test/Command:**
```text
show running-config
```
**Observed Output:** R1 area 1 and hello 32; IOU1 area 0 and hello 9; R2 area 2 and dead 39; IOU2 area 1.

**Interpretation:** Neighbours must agree on area, hello and dead intervals. Both router-to-switch links disagreed.

**Next Investigation:** DHCP relay and server.

**Finding:** CONFIRMED

**Evidence:** 03, 09, 13, 18

### Step 4: DHCP relay and scope audit

**Test/Command:** `show running-config` on the devices; the DHCP configuration file opened in `nano` on debian-1 (filename not visible).

**Observed Output:** Helper statements on routed uplinks, two pointing to wrong addresses. The IT scope has four errors.

**Interpretation:** Relay belongs on the interface that receives the client broadcast (here, the SVIs).

**Next Investigation:** NTP server and clients.

**Finding:** CONFIRMED

**Evidence:** 03, 09, 13, 23

### Step 5: NTP audit

**Test/Command:** chrony configuration file opened in `nano`; `show running-config`.

**Observed Output:** Two wrong `allow` subnets; R1 points to 107.19.204.120 and IOU1 to 108.19.204.0.

**Interpretation:** Clients must target 107.19.205.1 and the server must permit their source addresses.

**Next Investigation:** Verify the repaired state.

**Finding:** CONFIRMED

**Evidence:** 06, 16, 22

### Step 6: Post-fix interface verification

**Test/Command:**
```text
show ip int br
```
**Observed Output:** Used switch ports, uplinks and SVIs are up/up.

**Interpretation:** Layers 1-3 are operational on both switches.

**Next Investigation:** OSPF.

**Finding:** CONFIRMED

**Evidence:** 24-25

### Step 7: Post-fix OSPF verification

**Test/Command:**
```text
do show ip ospf nei
do show ip ospf int br
```
**Observed Output:** All three inter-device links are FULL in area 0. IOU1 does not list Vlan3.

**Interpretation:** Adjacencies are repaired; the Accounting subnet is not an OSPF interface.

**Next Investigation:** `show ip route` for 107.19.205.160/27.

**Finding:** CONFIRMED

**Evidence:** 26-29

### Step 8: Post-fix service verification

**Test/Command:**
```text
ip dhcp
show ip
do show ntp associations
do show clock
```
**Observed Output:** Five PCs hold leases; four devices mark 107.19.205.1 with `*`.

**Interpretation:** DHCP and NTP work for the tested clients.

**Next Investigation:** End-to-end ping and traceroute.

**Finding:** CONFIRMED

**Evidence:** 32-40

### Recommended Additional Evidence

`ping`, `traceroute`, `show ip route`, `show vlan brief`, post-fix `show running-config`.

---

# 9. Root Cause Analysis

"CONFIRMED" here means the defect is visible in configuration. Its effect on traffic was not observed.

| # | Root Cause | Technology | Expected symptom | Evidence | Confidence |
|---|---|---|---|---|---|
| 1 | Required interfaces shut down | Interfaces | No connectivity | 02-05, 08-11, 13, 18 | CONFIRMED |
| 2 | Wrong or missing IPv4 addresses and SVIs | IPv4 | No gateways or peer reachability | 03, 05, 09, 11, 13, 18 | CONFIRMED |
| 3 | Access VLAN missing on two IOU2 ports | VLAN | Hosts left in VLAN 1 | 09 | CONFIRMED |
| 4 | OSPF area and timer mismatches | OSPF | No adjacency | 03, 09, 13, 18 | CONFIRMED |
| 5 | DHCP relay misplaced or mistargeted | DHCP relay | No remote leases | 03, 09, 13 | CONFIRMED |
| 6 | Invalid DHCP scope | DHCP | Bad client parameters | 23 | CONFIRMED |
| 7 | chrony permits wrong subnets | NTP server | Clients refused | 22 | CONFIRMED |
| 8 | Wrong NTP server on R1 and IOU1 | NTP client | No synchronisation | 06, 16 | CONFIRMED |

### Root Cause #1: Interfaces shut down
**Problem:** R1 and R2 Fa0/0 and Fa0/1; IOU1 Et0/0-0/3, Vlan2, Vlan3; IOU2 Et0/0-0/3, Et1/0, Vlan6, Vlan10.
**Evidence:** `shutdown` under each interface.
**Impact:** All user access and all inter-device links.
**Why it causes the symptom:** An administratively down interface forwards nothing, so every higher layer fails.
**Confidence:** CONFIRMED

### Root Cause #2: Wrong or missing addressing
| Device / interface | Before | After |
|---|---|---|
| R1 Fa0/0 | 107.19.205.166/30 | 107.19.205.202/30 |
| R1 Fa0/1 | no address | 107.19.205.197/30 |
| R2 Fa0/0 | 107.19.205.162/30 | 107.19.205.194/30 |
| R2 Fa0/1 | no address | 107.19.205.198/30 |
| IOU1 Et0/3 | 107.19.20.165/24 | 107.19.205.201/30 |
| IOU1 Vlan2 | 107.19.205.125/30 | 107.19.205.62/26 |
| IOU1 Vlan3 | no address | 107.19.205.190 |
| IOU2 Et1/0 | 107.19.205.161/27 | 107.19.205.193/30 |
| IOU2 HR gateway | Vlan6 107.19.206.191/24 | Vlan5 107.19.205.158/27 |
| IOU2 Management gateway | Vlan10 107.19.205.52/25 | Vlan9 107.19.205.126/26 |

The pairing of Vlan6 with HR and Vlan10 with Management is **INFERENCE**; what is CONFIRMED is that Vlan5 and Vlan9 SVIs were absent.
**Impact and logic:** Hosts need a gateway in their own subnet, and point-to-point peers need a shared subnet. Several pre-fix addresses also fall inside the Accounting range (107.19.205.160/27).
**Confidence:** CONFIRMED

### Root Cause #3: Missing access VLAN
**Problem:** IOU2 Et0/2 has port security but no `switchport access vlan`; Et0/3 has no switchport VLAN configuration.
**Evidence:** 09
**Impact:** Ports default to VLAN 1. Which PCs attach there is not visible; Management (VLAN 9) is HIGH CONFIDENCE because Et0/0-0/1 already held VLAN 5.
**Why:** A host in the wrong VLAN cannot reach its gateway or DHCP scope.
**Confidence:** CONFIRMED (missing assignment)

### Root Cause #4: OSPF mismatches
| Link | Router side | Switch side |
|---|---|---|
| R1 - IOU1 | area 1, hello 32 | area 0, hello 9 |
| R2 - IOU2 | area 2, dead 39 | area 1, default timers (10/40) |

**Impact:** No adjacency, so no learned routes.
**Why:** OSPF rejects hellos whose area or timers differ.
**Also:** No SVI had a visible OSPF statement and `router ospf 1` on the switches was empty, so VLAN subnets were not advertised (HIGH CONFIDENCE).
**Confidence:** CONFIRMED (mismatches)

### Root Cause #5: DHCP relay
| Device | Interface | Helper configured | Problem |
|---|---|---|---|
| R1 | Fa0/0 | 107.19.205.12 | wrong address |
| IOU1 | Et0/3 | 107.19.207.29 | wrong address and interface |
| IOU2 | Et1/0 | 107.19.205.1 | right address, wrong interface |

**Why:** Relay forwards broadcasts only from the interface carrying it. VLAN 3, 5 and 9 clients are not on the server's subnet.
**Confidence:** CONFIRMED

### Root Cause #6: DHCP scope 107.19.205.0/26
| Setting | Before | After |
|---|---|---|
| range | .0 to .62 (includes network, server and gateway) | .2 to .61 |
| subnet-mask | 255.255.255.0 | 255.255.255.192 |
| broadcast-address | 107.19.205.64 | 107.19.205.63 |
| routers | 107.10.205.63 | 107.19.205.62 |

The other three scopes are **not visible** pre-fix. Whether they were absent is UNKNOWN.
**Confidence:** CONFIRMED

### Root Cause #7: chrony access list
**Problem:** `107.18.205.160/27` and `107.19.207.64/26` instead of the `107.19.205.x` subnets. No /30 `allow` lines or `local stratum 10` are visible.
**Impact:** Accounting and Management were not permitted. Devices sourcing requests from /30 links would be refused (INFERENCE).
**Confidence:** CONFIRMED (wrong subnets)

### Root Cause #8: Wrong NTP server
**Problem:** R1 used 107.19.204.120; IOU1 used 108.19.204.0.
**Why:** Neither is the lab server, 107.19.205.1.
**Note:** R2 already pointed to 107.19.205.1. IOU2's pre-fix NTP line is not visible.
**Confidence:** CONFIRMED

### Anomalies not proven as root causes
| Observation | Evidence | Status |
|---|---|---|
| Syslog hosts differ: .12, 107.19.204.120, 107.19.205.240, 107.29.205.120 | 05, 11, 15, 20 | Intended target UNKNOWN; fix not shown |
| `ip nat inside` on R1 both ports; no NAT rule visible | 13, 15, 18 | NAT design UNKNOWN |
| Empty `ip access-list standard r0` on R1 | 15 | Purpose UNKNOWN |
| PortFast and BPDU guard disabled on IOU2 | 08-09 | Hardening concern |
| SNMP community `public` | 05, 11, 20 | Hardening concern |

---

# 10. Corrective Actions

No fix commands were captured. Every block below is a **reconstructed example, not directly visible in the evidence**.

### Fix #1: Enable interfaces
**Incorrect State:** `shutdown`. **Correction:**
```text
interface range Ethernet0/0 - 3
 no shutdown
```
**Expected Effect:** Links come up (verified, 24-25).

### Fix #2: Correct addressing
```text
interface Vlan2
 ip address 107.19.205.62 255.255.255.192
 no shutdown
interface Vlan5
 ip address 107.19.205.158 255.255.255.224
 no shutdown
```
**Expected Effect:** Gateways and point-to-point subnets exist (verified, 24-29).

### Fix #3: Assign access VLANs
```text
interface range Ethernet0/2 - 3
 switchport mode access
 switchport access vlan 9
```
**Expected Effect:** Management hosts join VLAN 9 (supported by leases, 35-36).

### Fix #4: Align OSPF
```text
interface FastEthernet0/0
 no ip ospf hello-interval
 no ip ospf dead-interval
 ip ospf 1 area 0
```
**Expected Effect:** FULL adjacencies (verified, 26-29).

### Fix #5: Move DHCP relay to client SVIs
```text
interface Vlan5
 ip helper-address 107.19.205.1
```
**Expected Effect:** Remote VLANs obtain leases (supported by 33-36).

### Fix #6: Repair DHCP scope
The corrected file **is** visible (30); see [`configs/after/dhcpd-scopes.txt`](../configs/after/dhcpd-scopes.txt).

### Fix #7: Repair chrony access list
The corrected file **is** visible (31); see [`configs/after/chrony-excerpt.txt`](../configs/after/chrony-excerpt.txt).

### Fix #8: Point clients to the lab server
```text
ntp server 107.19.205.1
```
**Expected Effect:** Association with the server (verified, 37-40).

### Outstanding fixes (not yet applied)
```text
! IOU1 (reconstructed suggestion)
interface Vlan3
 ip ospf 1 area 0
```
```text
# dhcpd, 107.19.205.64/26 scope
option broadcast-address 107.19.205.127;
```

---

# 11. Before vs After Evidence

| Area | Before | After | Evidence |
|---|---|---|---|
| Interfaces | Shut down | Up/up | 02-04, 08-10 → 24-25 |
| VLAN | IOU2 ports unassigned; wrong SVIs | SVIs 2, 3, 5, 9 up | 09, 11 → 24-25 |
| Trunk | None visible | None visible | UNKNOWN |
| OSPF | Area/timer mismatches | FULL in area 0 | 03, 09, 13, 18 → 26-29 |
| Routing table | Not captured | Not captured | UNKNOWN |
| DHCP | Bad relay and scope | Five leases | 23 → 30, 32-36 |
| NTP | Wrong targets and allow list | Associations selected | 06, 16, 22 → 31, 37-40 |
| Connectivity | Not captured | Not captured | UNKNOWN |

---

# 12. Verification

| Test | Expected Result | Actual Result | Status | Evidence |
|---|---|---|---|---|
| Switch interfaces | Used ports up/up | Up/up | PASS | 24-25 |
| OSPF neighbours | Three links FULL | Three links FULL | PASS | 26-29 |
| All VLAN SVIs in OSPF | Vl2, Vl3, Vl5, Vl9 | Vl3 missing | **FAIL** | 28-29 |
| DHCP, PC1, PC3-PC6 | Lease in correct subnet | Correct lease and gateway | PASS | 32-36 |
| DHCP, PC2 | Lease in .160/27 | Not captured | NOT TESTED | - |
| DHCP scope values | All valid | .64/26 broadcast is .126, should be .127 | **FAIL** | 30 |
| NTP association | Server selected | Selected, `reach 1` | PASS (early) | 37-40 |
| NTP stability | `reach 377`, small offset | IOU offsets about -2 s | NOT VERIFIED | 39-40 |
| Ping / traceroute | Success | Not captured | NOT TESTED | - |
| NAT | Translations | Not captured | NOT TESTED | - |

---

# 13. Troubleshooting Methodology

1. **Interface state:** a shut port hides every other fault.
2. **VLAN membership:** decides which gateway and DHCP scope a host can reach.
3. **IP addressing:** peers must share a subnet.
4. **SVIs and gateways:** prerequisite for inter-VLAN routing.
5. **OSPF neighbours:** area and timers, then advertised interfaces.
6. **Routing table:** confirms every subnet is learned.
7. **Services:** DHCP relay and scope, then NTP.
8. **End to end:** ping and traceroute.

Working upward means each test depends only on layers already proven. Testing DHCP while the uplink is down would give a failure that says nothing about DHCP. In this lab, steps 6 and 8 are still to be done.

---

# 14. What Made This Troubleshooting Difficult?

These points are reasoning from the configurations (INFERENCE); no intermediate test output was captured.

- **Masking:** shut interfaces would hide addressing, OSPF, DHCP and NTP faults.
- **Stacked faults on one link:** R1-IOU1 had shutdown, subnet, area and hello errors together. Fixing any one would not restore the adjacency.
- **One symptom, many causes:** a failed DHCP request could come from the port, VLAN, SVI, relay, route or scope.
- **Narrowing tests:** `show ip int br` separates interface faults from protocol faults; `show ip ospf int br` exposes missing subnets even when neighbours are FULL.
- **Healthy-looking but incomplete:** all neighbours are FULL, yet Vlan3 is not in OSPF.
- **Whether one fix revealed another:** UNKNOWN.

---

# 15. Lessons Learned

1. A FULL adjacency does not prove every subnet is advertised. Compare the OSPF interface list with the SVI list.
2. Put `ip helper-address` on the client-facing Layer 3 interface.
3. Derive network, host range and broadcast from the mask before writing a DHCP scope. `.126` and `.127` are easy to confuse in a /26.
4. Check OSPF area and timers on both ends of a link together.
5. `reach 1` means NTP has only just answered. Wait before declaring it stable.
6. Include link subnets in server access lists, because devices source packets from their outgoing interface.
7. Capture the failing test before fixing anything. Without it, impact can only be argued, not proven.

---

# 16. Skills Demonstrated

| Skill | Evidence |
|---|---|
| VLAN and SVI configuration repair | 09, 11 → 24-25 |
| IPv4 subnetting | 24-36 |
| OSPF adjacency troubleshooting | 03, 09, 13, 18 → 26-29 |
| DHCP server repair | 23 → 30, 32-36 |
| NTP client/server repair | 06, 16, 22 → 31, 37-40 |
| CLI configuration review | 01-21 |
| Root-cause analysis | Sections 9 and 14 |

Trunk troubleshooting and routing-table analysis are **not** claimed: there is no evidence for them.

---

# 17. Interview Explanation

"I built a small GNS3 network with two routers, two multilayer switches, four VLANs and a Debian DHCP and NTP server, then deliberately misconfigured it. My captures of the broken state showed shut-down interfaces, wrong addresses, ports missing their VLAN, OSPF area and timer mismatches, DHCP relay on the wrong interfaces and a bad scope, and wrong NTP addresses. I worked from the bottom up: interfaces, VLANs, addressing, OSPF, then services. Afterwards the switch interfaces were up, all three OSPF links were FULL, five PCs received leases and all four devices associated with the time server. Reviewing my own evidence, I found two things I had missed: the Accounting VLAN was not in OSPF, and one DHCP scope had the wrong broadcast address. I also hadn't captured ping tests. My lesson is that green neighbour states are not enough; I verify each subnet end to end and record the failure before fixing it."

---

# 18. GitHub README

See [`README.md`](../README.md).

---

# 19. Repository Structure

```text
gns3-multi-fault-troubleshooting-lab/
├── README.md
├── .gitignore
├── topology/topology.png
├── evidence/
│   ├── 01-before/        (screenshots 01-23)
│   └── 02-after/         (screenshots 24-40)
├── configs/
│   ├── before/           (transcribed excerpts)
│   └── after/
└── documentation/
    ├── troubleshooting-report.md
    ├── fault-injection.md
    └── screenshot-checklist.md
```

---

# 20. Recommended Missing Evidence

See the [screenshot checklist](screenshot-checklist.md).

**Provided:** pre-fix configurations of four devices, DHCP and chrony excerpts, post-fix interface, OSPF, DHCP and NTP output, one topology.

**Missing:** symptom tests, routing tables, VLAN table, post-fix running configs, PC2, end-to-end tests, NAT.

---

# 21. Final Evidence Summary

| Finding | Evidence Available? | Confidence |
|---|---|---|
| Interfaces were shut down pre-fix | Yes | CONFIRMED |
| Addressing and SVIs were wrong | Yes | CONFIRMED |
| OSPF area/timer mismatches | Yes | CONFIRMED |
| DHCP relay and scope faults | Yes | CONFIRMED |
| NTP server and client faults | Yes | CONFIRMED |
| OSPF adjacencies restored | Yes | CONFIRMED |
| DHCP relay now on client SVIs | Partial | HIGH CONFIDENCE |
| Vlan3 absent from OSPF after fixes | Yes | CONFIRMED |
| PC2 is unreachable from the IOU2 side | No | INFERENCE |
| End-to-end connectivity restored | No | UNKNOWN |
| NAT / internet access works | No | UNKNOWN |
