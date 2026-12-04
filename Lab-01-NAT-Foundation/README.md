# NAT Foundation Lab (Cisco Packet Tracer)

Learn Static NAT, Dynamic NAT, PAT and Port Forwarding on one topology.

<img width="1732" height="625" alt="NAT" src="https://github.com/user-attachments/assets/f5de61bb-a6ab-4799-bac7-63fa4b0f0458" />


**Completed:** Labs 0-4. See <img width="1172" height="187" alt="image" src="https://github.com/user-attachments/assets/e84db955-369c-4849-b48c-35023dd7239e" />


| Folder | Contents |
|--------|----------|
| `configs/` | Stage-by-stage configs and the final R1 config |
| `docs/` | Captured results |
| `images/` | Diagram and screenshots |

## 1. Why do we need NAT?

Private addresses such as 192.168.x.x are used inside companies and homes. Internet routers do not route them. NAT changes the private address to a public address at the edge router, and changes it back for the reply.

Think of an office reception: staff have internal extension numbers, but outsiders see the office's public phone number.

| Private ranges (RFC 1918) |
|---|
| 10.0.0.0/8 |
| 172.16.0.0/12 |
| 192.168.0.0/16 |

> This lab uses 203.0.113.x and 198.51.100.x (documentation ranges) as pretend public addresses.

## 2. The four NAT words

| Term | Meaning | In this lab |
|------|---------|-------------|
| Inside local | Inside host's real address | 192.168.1.11 |
| Inside global | Address the internet sees for that host | for example 203.0.113.1 |
| Outside global | Internet host's real address | 8.8.8.8 |
| Outside local | Internet host as seen from inside | 8.8.8.8 (unchanged here) |

**Easy rule:** *inside/outside* = whose device it is. *local/global* = from which side you look at it.

### Packet walk

| Step | Source | Destination |
|------|--------|-------------|
| PC1 sends | 192.168.1.11 | 8.8.8.8 |
| Leaves R1 | **203.0.113.1** | 8.8.8.8 |
| Server replies | 8.8.8.8 | 203.0.113.1 |
| R1 delivers | 8.8.8.8 | **192.168.1.11** |

## 3. Types of NAT

| Type | Mapping | Typical use |
|------|---------|-------------|
| Static NAT | 1 private to 1 public, permanent | A server reachable from outside |
| Dynamic NAT | Many private to a pool, 1 to 1 while in use | A group sharing a few public addresses in turn |
| PAT (NAT overload) | Many private to 1 public, separated by port number | Normal user internet access |
| Port forwarding (static PAT) | 1 public IP and port to 1 inside IP and port | Publish only one service |

## 4. Build the base lab

Cabling: PC1-PC3 to SW1 Fa0/1-3, WEB to Fa0/4, SW1 G0/1 to R1 G0/0, R1 G0/1 to ISP G0/0, ISP G0/1 to INTERNET server.

Set these in **Desktop > IP Configuration** (Static):

| Device | IP | Mask | Gateway |
|--------|----|------|---------|
| PC1 | 192.168.1.11 | 255.255.255.0 | 192.168.1.254 |
| PC2 | 192.168.1.12 | 255.255.255.0 | 192.168.1.254 |
| PC3 | 192.168.1.13 | 255.255.255.0 | 192.168.1.254 |
| WEB | 192.168.1.100 | 255.255.255.0 | 192.168.1.254 |
| INTERNET | 8.8.8.8 | 255.255.255.0 | 8.8.8.1 |

Paste [`00-ISP.cfg`](configs/00-ISP.cfg) on ISP and [`00-R1-base.cfg`](configs/00-R1-base.cfg) on R1. SW1 needs no configuration.

### Lab 0: See the problem

| Test | Expected | Why |
|------|----------|-----|
| R1: `ping 8.8.8.8` | Works | R1 uses a public source address |
| PC1: `ping 8.8.8.8` | Fails | ISP cannot route the reply to 192.168.1.11 |

Interfaces are already marked `ip nat inside` and `ip nat outside`, but nothing translates until there is a NAT rule.

## Lab 1: Static NAT

Apply [`01-static-nat.cfg`](configs/01-static-nat.cfg) on R1:

    ip nat inside source static 192.168.1.100 198.51.100.10

Read it as: *translate the inside source 192.168.1.100 to 198.51.100.10, always.*

| Test | Expected |
|------|----------|
| INTERNET: `ping 198.51.100.10` | Replies from the web server |
| WEB: `ping 8.8.8.8` | Works |
| PC1: `ping 8.8.8.8` | Still fails (no rule for PC1) |
| R1: `show ip nat translations` | A permanent entry for .100 |

## Lab 2: Dynamic NAT

Apply [`02-dynamic-nat.cfg`](configs/02-dynamic-nat.cfg).

- **ACL 1** = who may be translated
- **NATPOOL** = which public addresses can be used (only two)
- The last command joins them

| Test, in this order | Expected |
|------|----------|
| PC1: `ping 8.8.8.8` | Works |
| PC2: `ping 8.8.8.8` | Works |
| PC3: `ping 8.8.8.8` | Should fail: the pool is used up |
| R1: `show ip nat statistics` | Shows pool usage and misses |

Run the three pings one after another. If PC3 works, check `show ip nat translations` to see whether an earlier entry has already expired.

The web server still uses .10 because its static rule takes priority.

**Question:** how can PC3 get access without buying more addresses?

## Lab 3: PAT

Apply [`03-pat.cfg`](configs/03-pat.cfg).

    ip nat inside source list 1 interface g0/1 overload

`overload` lets many hosts share one address. R1 tracks each conversation by port number (for ping, the ICMP identifier).

| Test | Expected |
|------|----------|
| All three PCs: `ping 8.8.8.8` | All work |
| PC1 and PC2 web browser: `http://8.8.8.8` | Page loads |
| R1: `show ip nat translations` | Same inside global 203.0.113.1, different ports |

## Lab 4: Port forwarding

Apply [`04-port-forwarding.cfg`](configs/04-port-forwarding.cfg).

| Test | Expected |
|------|----------|
| INTERNET web browser: `http://198.51.100.11` | Web server page loads |
| INTERNET: `ping 198.51.100.11` | Fails: only TCP port 80 is forwarded |

You now have a **complete edge setup**: PAT for users plus one published service.

## 5. Commands for checking NAT

| Command | Shows |
|---------|-------|
| `show ip nat translations` | Current translation table |
| `show ip nat statistics` | Inside/outside interfaces, hits and misses |
| `show access-lists` | Whether traffic matches the ACL |
| `debug ip nat` | Live translations (`undebug all` to stop) |
| `clear ip nat translation *` | Removes dynamic entries |

## 6. Troubleshooting checklist

1. Can R1 ping 8.8.8.8? If not, fix routing first.
2. Are `ip nat inside` and `ip nat outside` on the correct interfaces?
3. Does the ACL permit the real private source?
4. Does the ISP have a route to the public pool?
5. Does each host have the correct gateway?

## 7. Break and fix challenge

Start from the finished Lab 4. Make one change, predict the result, test, then repair it.

| Break it | What to observe |
|----------|-----------------|
| R1 G0/0: `no ip nat inside` | PCs cannot reach the internet; no new translations |
| Change ACL 1 to permit 192.168.2.0 | No matches in `show access-lists` |
| R1: remove the default route | R1 cannot reach 8.8.8.8 |
| ISP: remove the 198.51.100.0 route | Port forwarding fails but PAT still works |

To change ACL 1, run `no access-list 1`, add the new line, then run `clear ip nat translation *`.

## 8. Interview questions

1. What is the difference between NAT and PAT?
2. What are inside local and inside global addresses?
3. Why did PC3 fail in Lab 2?
4. Why does PAT keep working when the ISP loses the pool route?
5. Does NAT replace a firewall? (No. It translates addresses; security policy is a separate job.)
