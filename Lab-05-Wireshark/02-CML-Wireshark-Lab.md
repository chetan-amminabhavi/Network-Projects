# Wireshark Packet Capture Lab in Cisco CML: DHCP Relay, ARP, ICMP, TCP and DNS

A beginner-friendly, hands-on lab. You will build a small routed network in Cisco CML (one PC, one switch, one router, one server), then capture real packets with Wireshark and learn to read them.

The PC and the server are in **different networks**, so the lab also demonstrates **DHCP relay** (`ip helper-address`), a very common production setup.

**Author:** [Chetan Amminabhavi](https://github.com/chetan-amminabhavi), Network Engineer (CCNA)

---

## Table of Contents

1. [Lab objective](#1-lab-objective)
2. [What is Wireshark and packet capture?](#2-what-is-wireshark-and-packet-capture)
3. [Topology](#3-topology)
4. [Addressing plan](#4-addressing-plan)
5. [Why DHCP relay is needed](#5-why-dhcp-relay-is-needed)
6. [Step 1: Build the lab in CML](#6-step-1-build-the-lab-in-cml)
7. [Step 2: Configure the switch (SW1)](#7-step-2-configure-the-switch-sw1)
8. [Step 3: Configure the router (R1)](#8-step-3-configure-the-router-r1)
9. [Step 4: Configure the server](#9-step-4-configure-the-server)
10. [Step 5: Start the capture and bring up PC1](#10-step-5-start-the-capture-and-bring-up-pc1)
11. [Capture 1: DHCP through the relay (DORA)](#11-capture-1-dhcp-through-the-relay-dora)
12. [Capture 2: ARP](#12-capture-2-arp)
13. [Capture 3: ICMP across networks](#13-capture-3-icmp-across-networks)
14. [Capture 4: TCP three-way handshake and HTTP](#14-capture-4-tcp-three-way-handshake-and-http)
15. [Capture 5: DNS](#15-capture-5-dns)
16. [Capture 6: A deliberate failure with an ACL](#16-capture-6-a-deliberate-failure-with-an-acl)
17. [Verification commands summary](#17-verification-commands-summary)
18. [Wireshark filter cheat sheet for this lab](#18-wireshark-filter-cheat-sheet-for-this-lab)
19. [Troubleshooting](#19-troubleshooting)
20. [What you learned](#20-what-you-learned)
21. [Repository structure and screenshot list](#21-repository-structure-and-screenshot-list)

---

## 1. Lab objective

- Build a simple routed network in Cisco CML
- Configure a VLAN, a router gateway, a DHCP server and DHCP relay
- Capture ARP, DHCP, ICMP, TCP and DNS traffic with Wireshark
- Read each packet and understand what it proves in a production network
- Learn to find **where** a packet is dropped by capturing on both sides of a device

**Skill level:** beginner. No prior Wireshark experience is needed.

---

## 2. What is Wireshark and packet capture?

**Packet capture** means recording the network traffic passing through a link. **Wireshark** is a free tool that records those packets and shows what is inside each one: who sent it, where it was going, which protocol it used, and how long replies took.

Think of the network as a road and packets as vehicles. Wireshark is a camera on the road.

**Why engineers use it in production**

| Problem reported | What a capture can prove |
| --- | --- |
| Device gets no IP address | DHCP Discover was sent, but no Offer came back |
| Application cannot connect | SYN sent with no SYN-ACK (a firewall drop), or a reset (closed port) |
| Website is slow | Slow DNS response, packet loss, or slow server |
| Traffic is blocked somewhere | The packet is visible before a device but not after it |

**The Wireshark screen**

| Area | What it shows |
| --- | --- |
| Display filter bar (top) | Where you type filters. Green means valid, red means invalid |
| Packet list | One line per packet: number, time, source, destination, protocol, length, info |
| Packet details | The selected packet broken into layers (Frame, Ethernet, IP, TCP/UDP, application) |
| Packet bytes | The raw packet in hexadecimal |

> Note: HTTPS traffic is encrypted. Wireshark shows who is talking and how the connection behaves, not the encrypted contents. This lab uses plain HTTP so you can read everything.

---

## 3. Topology

![Topology](screenshots/01-topology.png)

```
   PC1 ---- SW1 ---- R1 ---- Server
 (DHCP     (VLAN 10) (Gateway  (DHCP, DNS,
 client)             + relay)   web server)
```

| Device | CML node | Role | Interface | IP address |
| --- | --- | --- | --- | --- |
| PC1 | Ubuntu | DHCP client in the LAN | ens2 | Gets an address by DHCP (192.168.10.0/24) |
| SW1 | IOSvL2 | Access switch, VLAN 10 | Gi0/1 to PC1, Gi0/0 to R1 | VLAN 10 only |
| R1 | IOSv | Gateway and DHCP relay | Gi0/0.10 toward SW1, Gi0/1 toward server | 192.168.10.1 and 192.168.20.1 |
| Server | Ubuntu | DHCP, DNS and web server | ens2 | 192.168.20.10 |

**Connections**

- PC1 to SW1 Gi0/1
- SW1 Gi0/0 to R1 Gi0/0
- R1 Gi0/1 to Server ens2

---

## 4. Addressing plan

| Network | Subnet | Gateway | Used by |
| --- | --- | --- | --- |
| LAN (VLAN 10) | 192.168.10.0/24 | 192.168.10.1 (R1) | PC1 |
| Server network | 192.168.20.0/24 | 192.168.20.1 (R1) | Server at 192.168.20.10 |

The DHCP server hands out **192.168.10.100 to 192.168.10.200**, with gateway **192.168.10.1** and DNS server **192.168.20.10**.

---

## 5. Why DHCP relay is needed

A DHCP Discover is a **broadcast**, and routers do **not** forward broadcasts. Here the PC and the DHCP server are in different networks, so the Discover would never reach the server.

With `ip helper-address` on R1:

1. R1 receives the broadcast Discover on the LAN interface.
2. R1 converts it into a **unicast** packet and forwards it to the server.
3. R1 writes its own LAN address (192.168.10.1) into the packet as the **relay agent address (giaddr)**.
4. The server uses giaddr to pick the correct pool and sends the Offer back through the router.

This is how one central DHCP server serves many networks in production.

---

## 6. Step 1: Build the lab in CML

1. Create a new lab in CML.
2. Add four nodes: one **IOSv** router (R1), one **IOSvL2** switch (SW1), and two **Ubuntu** nodes (PC1 and Server).
3. Connect PC1 to SW1 Gi0/1, SW1 Gi0/0 to R1 Gi0/0, and R1 Gi0/1 to the Server.
4. Start all nodes and wait until they are booted.

![CML topology](screenshots/01-topology.png)

---

## 7. Step 2: Configure the switch (SW1)

The switch has one access port for the PC and one trunk port to the router.

```
enable
configure terminal
hostname SW1
vlan 10
 name LAN
exit
interface GigabitEthernet0/1
 description To PC1
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 no shutdown
exit
interface GigabitEthernet0/0
 description To R1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10
 no shutdown
exit
end
write memory
```

**What it does:** VLAN 10 is created, PC1 joins it through an access port, and the link to the router carries VLAN 10 as a dot1q trunk.

**Verify**

```
show vlan brief
show interfaces trunk
```

![SW1 verification](screenshots/02-sw1-vlan-trunk.png)

---

## 8. Step 3: Configure the router (R1)

R1 is the gateway for both networks and the DHCP relay agent.

```
enable
configure terminal
hostname R1
interface GigabitEthernet0/0
 no shutdown
exit
interface GigabitEthernet0/0.10
 description LAN gateway VLAN 10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
 ip helper-address 192.168.20.10
exit
interface GigabitEthernet0/1
 description To Server
 ip address 192.168.20.1 255.255.255.0
 no shutdown
exit
end
write memory
```

**What it does**

- `Gi0/0.10` is a subinterface acting as the gateway for VLAN 10.
- `ip helper-address 192.168.20.10` makes R1 forward the PC's DHCP broadcasts to the server as unicast.
- `Gi0/1` connects the server network.

**Verify**

```
show ip interface brief
show running-config interface GigabitEthernet0/0.10
```

![R1 verification](screenshots/03-r1-interfaces-helper.png)

---

## 9. Step 4: Configure the server

The server runs DHCP, DNS and a web server. First set its IP address (the exact method can differ by Ubuntu image):

```
sudo ip addr add 192.168.20.10/24 dev ens2
sudo ip link set ens2 up
sudo ip route add 192.168.10.0/24 via 192.168.20.1
```

The **route is important**: without it the server cannot send DHCP replies back to the LAN.

Install the services:

```
sudo apt update
sudo apt install -y isc-dhcp-server apache2
```

If the CML node has no internet access, use an image that already has these packages, or temporarily connect the node to an external connector in CML to install them.

Edit `/etc/dhcp/dhcpd.conf` and add the pool for the LAN:

```
subnet 192.168.10.0 netmask 255.255.255.0 {
  range 192.168.10.100 192.168.10.200;
  option routers 192.168.10.1;
  option domain-name-servers 192.168.20.10;
}

subnet 192.168.20.0 netmask 255.255.255.0 {
}
```

Set `INTERFACESv4="ens2"` in `/etc/default/isc-dhcp-server`, then start the service:

```
sudo systemctl restart isc-dhcp-server
sudo systemctl status isc-dhcp-server
```

The interface name (`ens2`) may differ on your node. Check it with `ip addr`.

![Server status](screenshots/04-server-dhcp-status.png)

---

## 10. Step 5: Start the capture and bring up PC1

**Start the capture first**, so you record the very first DHCP packets.

1. In CML, right-click the link between **PC1 and SW1** and choose **Packet Capture**. Start it.
2. Open the capture in Wireshark. This link shows everything PC1 sends and receives.
3. On PC1, request an address:

```
sudo dhclient -v ens2
ip addr show ens2
ip route
```

If your node uses a different DHCP client, release and renew with the method that fits your image.

**Expected result:** PC1 gets an address in 192.168.10.100 to 192.168.10.200 with 192.168.10.1 as its default gateway.

![PC1 address](screenshots/05-pc1-ip-route.png)

---

## 11. Capture 1: DHCP through the relay (DORA)

Stop the capture and apply the filter:

```
dhcp
```

You should see four packets, known as **DORA**.

| Step | Packet | Source | Destination | What it means |
| --- | --- | --- | --- | --- |
| 1 | DHCP **D**iscover | 0.0.0.0 | 255.255.255.255 | PC1 shouts: is there a DHCP server? |
| 2 | DHCP **O**ffer | Router or server | PC1 | The server offers an address |
| 3 | DHCP **R**equest | 0.0.0.0 | 255.255.255.255 | PC1 accepts the offer |
| 4 | DHCP **A**CK | Router or server | PC1 | The server confirms the lease |

![DORA packets](screenshots/06-dhcp-dora-pc1-link.png)

**See the relay itself:** capture on the link between **R1 and the Server**. Click the Discover and expand the DHCP section:

- **Relay agent IP address (giaddr)** is `192.168.10.1`. This is how the server knows which pool to use.
- The source is now R1 (`192.168.20.1`) and the destination is the server (`192.168.20.10`). It is a **unicast** instead of a broadcast.

This is the proof that the relay works.

![Relay Discover](screenshots/07-dhcp-relay-server-link.png)

**Production use:** if a user gets no IP, capturing on both sides of the relay shows whether the Discover left the router and whether the Offer came back.

---

## 12. Capture 2: ARP

Clear the ARP cache on PC1 and ping the gateway:

```
sudo ip neigh flush all
ping -c 2 192.168.10.1
```

Filter:

```
arp
```

- **ARP Request:** PC1 asks "Who has 192.168.10.1?" and sends it to the broadcast address `ff:ff:ff:ff:ff:ff`.
- **ARP Reply:** R1 answers with its MAC address, sent as unicast.

![ARP](screenshots/08-arp-request-reply.png)

**Production use:** ARP problems show up as requests with no reply, or two different MAC addresses answering for one IP (a duplicate IP).

---

## 13. Capture 3: ICMP across networks

From PC1 ping the server, which is in the other network:

```
ping -c 4 192.168.20.10
```

Filter:

```
icmp
```

You should see four Echo requests and four Echo replies. Capture the same ping on **both links** and compare:

- The **MAC addresses change** on each side of the router, but the **IP addresses stay the same**. A router rewrites Layer 2 and keeps Layer 3.
- On the PC1 link, the destination MAC is **R1's MAC**, because PC1 sends to its gateway.
- The **TTL drops by one** after crossing the router.

![ICMP PC1 link](screenshots/09-icmp-pc1-link.png)

![ICMP Server link](screenshots/10-icmp-server-link.png)

**Production use:** ping and TTL show whether traffic crosses the expected number of hops.

---

## 14. Capture 4: TCP three-way handshake and HTTP

From PC1 open the web page of the server:

```
curl http://192.168.20.10
```

Filter:

```
tcp.port == 80
```

What you should see:

1. **SYN** from PC1 (I want to connect)
2. **SYN-ACK** from the server (OK, I am ready)
3. **ACK** from PC1 (confirmed)
4. An **HTTP GET** request and a **200 OK** response
5. **FIN** and **ACK** packets that close the connection

To see only the first step:

```
tcp.flags.syn == 1 and tcp.flags.ack == 0
```

Right-click any packet and choose **Follow > TCP Stream** to read the whole exchange.

![TCP handshake](screenshots/11-tcp-handshake.png)

![Follow TCP stream](screenshots/12-follow-tcp-stream.png)

**Production use:** this proves the server is reachable and answering on that port. A SYN with no SYN-ACK points to a firewall drop or a dead server. A SYN followed by RST means the port is closed.

---

## 15. Capture 5: DNS

This step is optional unless you set up DNS records on the server. Run a lookup against the server:

```
nslookup example.local 192.168.20.10
```

Filter:

```
dns
```

- A **Standard query** from PC1 to the server on UDP port 53
- A **response**, or an error if the name does not exist (a non-zero response code)

Useful filter for failed lookups:

```
dns.flags.rcode != 0
```

![DNS](screenshots/13-dns-query-response.png)

**Production use:** slow or failing DNS is one of the most common causes of "the internet is slow".

---

## 16. Capture 6: A deliberate failure with an ACL

Block web traffic on R1 and see how it looks in a capture.

```
configure terminal
ip access-list extended BLOCK-WEB
 deny tcp 192.168.10.0 0.0.0.255 host 192.168.20.10 eq 80
 permit ip any any
exit
interface GigabitEthernet0/0.10
 ip access-group BLOCK-WEB in
end
```

Run `curl http://192.168.20.10` again on PC1 and capture on the PC1 link.

- You see a SYN, followed by an **ICMP Destination unreachable (administratively prohibited)** from R1.
- Filter: `icmp.type == 3`
- On the **Server link there is no SYN at all**, because R1 dropped it.

On most IOS versions the router sends this ICMP message by default. If you do not see it, check `show access-lists` for the hit counters.

![ICMP unreachable](screenshots/14-icmp-unreachable.png)

![ACL hit counters](screenshots/15-show-access-lists.png)

**Remove the block when you finish**

```
configure terminal
interface GigabitEthernet0/0.10
 no ip access-group BLOCK-WEB in
end
```

**Production use:** comparing both sides of a device tells you exactly where a packet was dropped.

---

## 17. Verification commands summary

| Device | Command | Shows |
| --- | --- | --- |
| SW1 | `show vlan brief` | VLAN 10 and its ports |
| SW1 | `show interfaces trunk` | Trunk to the router |
| SW1 | `show mac address-table` | MAC addresses learned |
| R1 | `show ip interface brief` | Interface status and IPs |
| R1 | `show ip route` | Connected networks |
| R1 | `show arp` | ARP table |
| R1 | `show access-lists` | ACL hit counters |
| R1 | `debug ip dhcp server packet` | DHCP activity (use carefully, turn off with `undebug all`) |
| PC1 | `ip addr`, `ip route` | Leased address and gateway |
| Server | `systemctl status isc-dhcp-server` | DHCP service state |
| Server | `cat /var/lib/dhcp/dhcpd.leases` | Leases given out |

---

## 18. Wireshark filter cheat sheet for this lab

| Goal | Filter |
| --- | --- |
| DHCP packets | `dhcp` |
| ARP packets | `arp` |
| Ping | `icmp` |
| ICMP errors | `icmp.type == 3` |
| Web traffic | `tcp.port == 80` |
| New TCP connections | `tcp.flags.syn == 1 and tcp.flags.ack == 0` |
| Resets | `tcp.flags.reset == 1` |
| Retransmissions | `tcp.analysis.retransmission` |
| DNS | `dns` |
| Failed DNS lookups | `dns.flags.rcode != 0` |
| One host | `ip.addr == 192.168.10.100` |
| Broadcast | `eth.dst == ff:ff:ff:ff:ff:ff` |

**Display filter vs capture filter:** a display filter hides packets after capture, and you can change it any time. A capture filter limits what is saved while recording, so unsaved packets are gone. For learning, capture everything and use display filters.

---

## 19. Troubleshooting

| Symptom | Likely cause | Check |
| --- | --- | --- |
| PC1 gets no IP | Missing `ip helper-address`, or subinterface down | `show running-config interface GigabitEthernet0/0.10` |
| Discover seen on PC1 link but not on server link | Relay not forwarding | Helper address and Gi0/1 status |
| Server receives Discover but no Offer returns | Server has no route to 192.168.10.0, or no pool | `ip route` on the server and `dhcpd.conf` |
| Ping to the server fails | Missing gateway or routes | `show ip route` on R1, `ip route` on PC1 |
| Trunk not working | Encapsulation or allowed VLAN mismatch | `show interfaces trunk` |
| Wireshark shows nothing | Wrong link captured, or capture not started | Restart capture on the correct link |

---

## 20. What you learned

- How a DHCP relay lets one server serve clients in other networks
- How ARP, ICMP, TCP, DHCP and DNS look as real packets
- How a router rewrites MAC addresses but keeps IP addresses
- How to find where a packet was dropped by capturing on both sides of a device
- How to use basic Wireshark display filters

---

## 21. Repository structure and screenshot list

```
CML-Wireshark-Lab/
├── README.md
├── configs/        <- SW1 and R1 configs, server dhcpd.conf
├── captures/       <- sample .pcapng files (lab IPs only)
└── screenshots/    <- images listed below
```

| File | What to capture |
| --- | --- |
| `01-topology.png` | CML topology |
| `02-sw1-vlan-trunk.png` | `show vlan brief` and `show interfaces trunk` on SW1 |
| `03-r1-interfaces-helper.png` | `show ip interface brief` and the helper-address config on R1 |
| `04-server-dhcp-status.png` | Server `ip addr` and DHCP service status |
| `05-pc1-ip-route.png` | PC1 `ip addr` and `ip route` after DHCP |
| `06-dhcp-dora-pc1-link.png` | DORA packets in Wireshark |
| `07-dhcp-relay-server-link.png` | Relay Discover with the relay agent address on the server link |
| `08-arp-request-reply.png` | ARP request and reply |
| `09-icmp-pc1-link.png` | ICMP on the PC1 link |
| `10-icmp-server-link.png` | ICMP on the server link (different MAC, lower TTL) |
| `11-tcp-handshake.png` | SYN, SYN-ACK, ACK |
| `12-follow-tcp-stream.png` | Follow TCP Stream window |
| `13-dns-query-response.png` | DNS query and response |
| `14-icmp-unreachable.png` | ICMP unreachable after the ACL |
| `15-show-access-lists.png` | ACL hit counters |

---

If this lab helped you, feel free to star the repository and share it.
