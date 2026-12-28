# Fault Injection Record

The lab was deliberately misconfigured. The list below is what the pre-fix screenshots show. The author has not yet confirmed which items were intentional, and no clean-baseline capture exists.

| ID | Device | Fault observed | Intentional? |
|---|---|---|---|
| F01 | R1, R2, IOU1, IOU2 | Required interfaces shut down | To be confirmed |
| F02 | R1, R2, IOU1, IOU2 | Wrong or missing IPv4 addresses | To be confirmed |
| F03 | IOU2 | SVIs Vlan6/Vlan10 present; Vlan5/Vlan9 absent | To be confirmed |
| F04 | IOU2 | Et0/2, Et0/3 without access VLAN | To be confirmed |
| F05 | R1, R2, IOU1, IOU2 | OSPF area/timer mismatches | To be confirmed |
| F06 | R1, IOU1, IOU2 | DHCP relay misplaced or mistargeted | To be confirmed |
| F07 | debian-1 | Invalid DHCP scope for 107.19.205.0/26 | To be confirmed |
| F08 | debian-1 | Wrong chrony allow subnets | To be confirmed |
| F09 | R1, IOU1 | Wrong NTP server address | To be confirmed |
| F10 | All four | Inconsistent syslog destinations (fix not shown) | To be confirmed |
