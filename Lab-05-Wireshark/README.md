# Lab 05: Wireshark Packet Capture

Learn to capture and read network traffic with Wireshark, from the basics to real troubleshooting. This lab is split into two parts: first the theory, then a hands-on lab built in Cisco CML.

**Author:** [Chetan Amminabhavi](https://github.com/chetan-amminabhavi), Network Engineer (CCNA)

---

## Start here

| Part | File | What you will learn |
| --- | --- | --- |
| 1. Theory | [01-Wireshark-Theory.md](01-Wireshark-Theory.md) | What Wireshark and packet capture are, why they matter in production, the Wireshark screen, display and capture filters, a filter cheat sheet, and troubleshooting scenarios |
| 2. Hands-on lab | [02-CML-Wireshark-Lab.md](02-CML-Wireshark-Lab.md) | Build a PC, switch, router and server topology in Cisco CML, configure DHCP relay, and capture DHCP, ARP, ICMP, TCP and DNS packets |

**Suggested order:** read the theory first, then do the lab.

---

## What this lab covers

- Capturing live traffic and reading it layer by layer (Ethernet, IP, TCP/UDP)
- Display filters and capture filters
- DHCP relay (`ip helper-address`) and the DHCP DORA exchange
- ARP, ICMP and the TCP three-way handshake
- DNS lookups and failures
- Finding where traffic is dropped by capturing on both sides of a device

## Who it is for

Beginners who want to learn packet capture, and network engineers who want a practical refresher. No prior Wireshark experience is needed.

## Requirements

- Wireshark
- Cisco CML (for the hands-on lab)
- Basic networking knowledge (IP addressing, VLANs, routing)

---

## Folder contents

```
Lab-05-Wireshark/
├── README.md
├── 01-Wireshark-Theory.md
├── 02-CML-Wireshark-Lab.md
└── screenshots/
```

If this lab helped you, feel free to star the repository and share it.
