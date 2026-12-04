# VLAN-Based Internet Routing with Dual ISP

**One router, two ISPs.** A Cisco Packet Tracer lab where each VLAN uses its own ISP.

![Topology](images/topology.png)

| VLAN | Subnet | Gateway | Exit | NAT address |
|------|--------|---------|------|-------------|
| 10 SALES | 192.168.10.0/24 | 192.168.10.254 | ISP1 (203.0.113.1) | R1 G0/1 |
| 20 HR | 192.168.20.0/24 | 192.168.20.254 | ISP2 (198.51.100.1) | R1 G0/2 |

Switch ports: Fa0/1 to R1, Fa0/2-3 VLAN 10, Fa0/4-5 VLAN 20.

## Design

- **Policy-based routing** selects the ISP by source subnet
- **NAT overload** uses a separate rule and exit interface for each VLAN
- **OSPF** connects R1 and SW1 and advertises the default route
- **DHCP** server on R1, with relay on the switch
- ISPs are simulated with routers; loopbacks stand in for internet hosts

## Build

Apply `ISP1.cfg`, `ISP2.cfg`, `R1.cfg` and `SW1.cfg` from [`configs/`](configs), then set each PC to DHCP.

## Verify

| Where | Command | Expected |
|-------|---------|----------|
| SW1 | `show ip route` | OSPF default route via 10.1.1.2 |
| PC0 | `ping 9.9.9.9` | Replies (exists only on ISP1) |
| PC2 | `ping 208.67.222.222` | Replies (exists only on ISP2) |
| All PCs | `ping 8.8.8.8` | Replies |
| R1 | `show ip nat translations` | VLAN 10 uses 203.0.113.x, VLAN 20 uses 198.51.100.x |

## Troubleshooting notes

| Symptom | Cause | Fix |
|---------|-------|-----|
| PCs got no IP address | OSPF not enabled on R1's LAN link | Add the `network` statement |
| Destination host unreachable | No default route for SW1 to learn | Add default routes on R1 |
| Private hosts had no return path | NAT missing | Add NAT overload per VLAN |
| `ip dhcp` rejected on PC | Not a Packet Tracer command | Use `ipconfig /renew` |

## Limitations and next steps

- No ISP failover: each VLAN depends on its assigned ISP
- ISP next-hop addresses are static in the route-map and default routes
- Next: add IP SLA tracking failover in GNS3 or EVE-NG

## Credit

Scenario based on the PM Networking video "VLAN-Based Internet Routing with Dual ISP | One Router, Two ISPs! Route VLAN Traffic to Multiple ISP". This Packet Tracer build adds a routing and NAT solution to the scenario.
