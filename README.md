# GNS3 Multi-Fault Network Troubleshooting Lab

**VLAN · IPv4 · OSPF · DHCP · NTP**

![Topology](topology/topology.png)

## Overview

A small enterprise-style network that I deliberately misconfigured and then repaired in GNS3. It is a training lab, not production work. Every finding is labelled by how well the screenshots support it.

**Status:** core services restored, with [two known open issues](#known-open-issues). End-to-end ping tests have not been captured yet.

📄 **[Read the full case study](documentation/troubleshooting-report.md)**

## Objectives

- Restore gateway connectivity for four VLANs
- Form OSPF adjacencies between two routers and two multilayer switches
- Serve DHCP to every VLAN from one Debian server
- Synchronise network devices to a local NTP server

## Network Topology

```mermaid
flowchart TB
    NAT1((NAT1)) --- R1
    NAT2((NAT2)) --- R2
    R1 ---|107.19.205.196/30| R2
    R1 ---|107.19.205.200/30| IOU1
    R2 ---|107.19.205.192/30| IOU2
    IOU1 --- IT["VLAN 2 IT: debian-1, PC1"]
    IOU1 --- ACC["VLAN 3 Accounting: PC2"]
    IOU2 --- HR["VLAN 5 HR: PC3, PC4"]
    IOU2 --- MGMT["VLAN 9 Management: PC5, PC6"]
```

## Technologies

GNS3, Cisco IOS routers, IOU multilayer switches, VPCS, Debian, ISC-style DHCP configuration, chrony, OSPF, SVIs, port security.

## Network Design

| VLAN | Name | Subnet | Gateway |
|---|---|---|---|
| 2 | IT | 107.19.205.0/26 | 107.19.205.62 |
| 3 | Accounting | 107.19.205.160/27 | 107.19.205.190 |
| 5 | HR | 107.19.205.128/27 | 107.19.205.158 |
| 9 | Management | 107.19.205.64/26 | 107.19.205.126 |

DHCP and NTP server: `107.19.205.1`

## Initial Faults

| Area | Fault |
|---|---|
| Interfaces | Required ports, uplinks and SVIs shut down |
| IPv4 | Wrong or missing addresses; wrong SVI numbers on IOU2 |
| VLAN | Two IOU2 ports without an access VLAN |
| OSPF | Area and hello/dead timer mismatches |
| DHCP | Relay on wrong interfaces or addresses; invalid scope |
| NTP | Wrong server on R1 and IOU1; wrong subnets in the server allow list |

## Troubleshooting Process

The captures show a configuration audit (`show running-config` and server files), then verification. Analysis follows dependency order: interfaces → VLANs → addressing → OSPF → DHCP → NTP. The actual order of fixes was not recorded.

## Root Causes

Eight configuration defects, each with evidence, in [section 9 of the report](documentation/troubleshooting-report.md#9-root-cause-analysis).

## Corrective Actions

Enabled interfaces, corrected addressing and VLANs, aligned OSPF in area 0, repaired DHCP relay and scope, and fixed NTP on both sides. IOS fix commands were not captured; those in the report are marked as reconstructed.

## Verification

| Test | Result | Evidence |
|---|---|---|
| Switch interfaces up/up | ✅ Pass | [IOU1](evidence/02-after/25-iou1-ip-interface-brief.png), [IOU2](evidence/02-after/24-iou2-ip-interface-brief.png) |
| OSPF neighbours FULL | ✅ Pass | [R1](evidence/02-after/26-r1-ospf.png), [R2](evidence/02-after/27-r2-ospf.png) |
| DHCP on PC1, PC3-PC6 | ✅ Pass | [PC1](evidence/02-after/32-pc1-dhcp.png), [PC5](evidence/02-after/35-pc5-dhcp.png) |
| NTP server selected | ✅ Pass, only just synced | [R1](evidence/02-after/37-r1-ntp.png), [IOU1](evidence/02-after/39-iou1-ntp.png) |
| PC2 DHCP, ping, traceroute, NAT | ⬜ Not tested | - |

### Known Open Issues

1. **IOU1 Vlan3 is not an OSPF interface**, so remote devices may have no route to Accounting.
2. **DHCP scope 107.19.205.64/26** advertises broadcast `.126`; it should be `.127`.

## Lessons Learned

- FULL neighbours do not prove every subnet is advertised.
- DHCP relay belongs on the client-facing SVI.
- Capture the failing test before applying the fix.

## Skills Demonstrated

VLAN/SVI repair, IPv4 subnetting, OSPF adjacency troubleshooting, DHCP and NTP repair, CLI review, root-cause analysis.

## Evidence

- [`evidence/01-before`](evidence/01-before): faulty configuration
- [`evidence/02-after`](evidence/02-after): post-fix state
- [`configs`](configs): transcribed excerpts
- [Fault list](documentation/fault-injection.md) · [Screenshot checklist](documentation/screenshot-checklist.md)

## Limitations

- No failed-state tests, routing tables, VLAN table or post-fix running configs.
- NAT and syslog operation are unverified.
- The topology's "107.19.205.0/24" label beside the NAT clouds overlaps the internal subnets.
- The lab uses publicly routable address space; a real network should use its own allocation or RFC 1918 ranges.
- Lab settings such as SNMP community `public` and passwordless console access are not safe for production.
