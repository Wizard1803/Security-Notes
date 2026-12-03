# Security Notes

Personal cybersecurity and networking study notes, Cisco Packet Tracer labs, CLI cheat sheets, and Hack The Box writeups. I maintain this repo as an Obsidian vault and publish finished writeups to my blog.

> This is an active learning repo — some sections are rough notes or still being filled in as I study.

---

## What's Inside

### [`Notes/Networking/`](Notes/Networking/)
Core networking notes organized around the OSI / TCP-IP stack, plus a gotchas log where I track mistakes from practice:
- [1. Computer Networking](Notes/Networking/1.%20Computer%20Networking.md) — Protocols overview, proxies, client-server vs. P2P, L1–L7 devices, switching, OSI & TCP/IP models
- [Data Link Layer](Notes/Networking/Data%20Link%20Layer.md) — Collision & broadcast domains, VLANs, 802.1Q trunking, inter-VLAN routing, VLAN hopping
- [Network Layer](Notes/Networking/Network%20Layer.md) — IP addressing, subnetting, MAC/ARP, ARP spoofing, TTL
- [Application layer](Notes/Networking/Application%20layer.md) — DNS, client-server model, sockets, FTP
- [Wireless Networks](Notes/Networking/Wireless%20Networks.md) — Wi-Fi basics, 802.11 security, firewalls, VPNs & IPsec
- [z - Error-Logs (gotchas)](Notes/Networking/z%20-%20Error-Logs%20%28gotchas%29.md) — Mistakes and corrections on subnetting, NAT/PAT, DNS, and Nmap states
- [lab1.pkt](Notes/Networking/lab1.pkt) — Cisco Packet Tracer topology for ARP, subnetting, and ICMP across a router

### [`1_Labs_and_Projects/`](1_Labs_and_Projects/)
Hands-on lab logs and machine walkthroughs:
- [ARP, subnetting and icmp lab](1_Labs_and_Projects/ARP,%20subnetting%20and%20icmp%20lab.md) — Simulation walkthrough for `lab1.pkt`
- [Tier 0 Starting Point](1_Labs_and_Projects/Tier%200%20Starting%20Point.md) — HTB Starting Point Tier 0 notes (`Meow`, `Fawn`, `Dancing`, `Redeemer`)
- [Tier 2](1_Labs_and_Projects/Tier%202.md) — HTB `Vaccine` notes (FTP, SQLi, hash cracking, sudo privesc)

### [`2_Cheat_Sheets/`](2_Cheat_Sheets/)
Quick command references I use during labs:
- [Nmap](2_Cheat_Sheets/Nmap.md)
- [tcpdump](2_Cheat_Sheets/tcpdump.md)

### [`3_Blog_Pipeline/`](3_Blog_Pipeline/)
Cleaned-up writeups formatted for publishing:
- [HTB Starting Point (Tier 0)](3_Blog_Pipeline/htb-starting-point-tier0.md) — Published on [Hashnode](https://piyushblogss.hashnode.dev/htb-starting-point-tier-0)

### [`Assets/`](Assets/)
Diagrams, Packet Tracer screenshots, and terminal captures referenced across the notes and blog posts.

---

## Using This Locally

- **Browse on GitHub** or clone the repo and open the root folder as a vault in **Obsidian** (the networking notes use `[[wikilinks]]` and image embeds connected in Obsidian's graph view).
- `.pkt` lab files require **Cisco Packet Tracer** to open and simulate.

---

*Note: All offensive security techniques and walkthroughs documented here were practiced in authorized lab environments (Hack The Box and local simulations) for learning purposes.*
