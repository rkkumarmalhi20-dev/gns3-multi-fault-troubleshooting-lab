# Screenshot Checklist

## Provided
- [x] Topology
- [x] Pre-fix configuration: R1, R2, IOU1, IOU2
- [x] Pre-fix DHCP (one scope) and chrony files
- [x] Post-fix `show ip int br` (IOU1, IOU2)
- [x] Post-fix OSPF neighbours and interfaces (all four)
- [x] Post-fix DHCP and chrony files
- [x] DHCP leases: PC1, PC3, PC4, PC5, PC6
- [x] NTP associations and clocks (all four)

## Still needed, after fixing the two open issues
- [ ] `show ip ospf int br` on IOU1 showing Vl3
- [ ] Corrected 107.19.205.64/26 DHCP scope
- [ ] `ip dhcp` and `show ip` on PC2
- [ ] `show ip route` on R1, R2, IOU1, IOU2
- [ ] `ping` from PC1 and PC2 to PC3 and PC5
- [ ] `trace 107.19.205.133` from PC2
- [ ] `show vlan brief` on IOU1, IOU2
- [ ] `show running-config` on all four (post-fix)
- [ ] `show ntp associations` after several minutes
- [ ] `show ip nat translations`, only if NAT is part of the design

## For the next lab
- [ ] Clean baseline
- [ ] Each injected fault
- [ ] Failing test before each fix
- [ ] Fix command
- [ ] Same test passing after the fix
