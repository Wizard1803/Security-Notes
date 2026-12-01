### Collision Domain
* Hub is dumb (as always), whatever comes in one port, it forwards to every other port. without thinking
* If PC 1 and PC 3 transmit at same time, their signals collide on shared wire.
* that's why hub = one collision domain for the whole device.

* Switch is smart, it only sends frame on to specific port on which the destination MAC address is there.
* PC1 talking with PC2 and PC3 talking to PC4, these two communication does not cause any collision.
* Switch gives every single port its own collision domain.
  
### Broadcast Domain
* broadcast message is meant to go to everyone on the network.
* Switch does not send this message to single port, it sends to all the ports connected to it, except the one it came from (uffff smartness proven again), 
* So a switch isolates collision domains, but it does nothing to broadcast domains,
* switch = 1 broadcast domain (unless VLANs are configured)

* **Router** is does its work here. when broadcast comes to it, it checks and says "it is Layer 2 broadcast, it has no business to leave the network", it drops it. Because broadcasts are made to stay local
* Router = each of its interface is a separate broadcast domain.
* ```
[Switch A: PC1-4] --- [Router] --- [Switch B: PC5-8]
   1 broadcast domain  |  1 broadcast domain
   4 collision domains |  4 collision domains
```

### VLAN (Virtual LANs)
* A switch sends a broadcast message to all the devices, every port, and adding other switches just make the broadcast domain bigger, not separates.
* Example: in a company, Finance, HR, Engineering all plugged into same switches
* ***Fix: VLANs let one physical switch act like many logically separate switches.***
* Working : - 
	* Every port on the switch gets **tagged with a VLAN number** (VLAN 10, VLAN 20, etc.) by the admin.
		- PC1, PC2 → assigned to **VLAN 10** (say, Finance)
		- PC3, PC4 → assigned to **VLAN 20** (say, Engineering)
	- Now the switch enforces a simple rule: **a broadcast (or any frame) in VLAN 10 only goes to other VLAN 10 ports.** It will never leak out to VLAN 20 ports, even though they're on the exact same physical switch.
#### Trunking: connecting switches that both have VLANs
* Say Finance (VLAN 10) and Engineering (VLAN 20) each have devices spread across **two different switches** in two different rooms. You need one cable connecting Switch A to Switch B, but that one cable has to carry traffic for _both_ VLANs.
A normal port can only belong to one VLAN. So how does a single cable carry two VLANs' traffic without mixing them together?

This is what **trunking (802.1Q)** solves:
- A **trunk port** is configured to carry **multiple VLANs over one physical link**.
- Every frame sent over the trunk gets a small **VLAN tag inserted into it** (4 extra bytes, saying "I belong to VLAN 10" or "I belong to VLAN 20").
- The switch on the other end reads that tag, strips it off, and delivers the frame only to ports in the matching VLAN.
- To the VLANs themselves, it's invisible — they behave as if they have their own dedicated wire, when really they're sharing one physical cable with a tag distinguishing them.

Think of it like a two-lane highway merging into a single road, but every car gets a colored sticker (the tag) showing which lane it came from, so when the road splits again, cars go back to the correct lane.

| Access Port                                                                                                                                                                                         | Trunk Port                                                                                                                                            |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| connects to an **end device (a PC, a printer)**. It belongs to exactly **one** VLAN, and the device has no idea VLANs even exist; it just sees a normal network connection. No tags are added here. | connects **switch-to-switch (or switch-to-router)**. It carries **multiple VLANs**, each frame tagged so the receiving switch knows where it belongs. |
* **VLANs still can't talk to each other by themselves**
* **once devices are in different VLANs, they are in different broadcast domains AND different IP subnets by design** (VLAN 10 might be 192.168.10.0/24, VLAN 20 might be 192.168.20.0/24).
* So if Finance (VLAN 10) legitimately needs to reach a shared file server in a different VLAN, something has to do **[[Network Layer|Layer 3 routing]]** between them. That's called **inter-VLAN routing**, and there are two common ways:
	1. **Router-on-a-stick:** one single trunk cable connects the router to the switch. The router has one physical interface, but it's configured with multiple logical **sub-interfaces** (like Gi0/0.10 for VLAN 10, Gi0/0.20 for VLAN 20), each acting as the gateway for its VLAN.
	2. **Layer 3 switch:** a switch smart enough to do both switching and routing itself, no separate router needed. *(Common in real enterprise gear, we'll note it but focus on router-on-a-stick in Packet Tracer since that's the classic learning setup.)*
	
#### Attack angle, briefly 
**VLAN hopping** is the attack that abuses this. Two common techniques:

- **Switch spoofing:** an attacker's device pretends to be a switch asking to form a trunk, and if the real switch allows it (misconfigured "dynamic trunking"), the attacker's device becomes a trunk port and can now see traffic from **every VLAN**, not just its own.
- **Double tagging:** the attacker stacks two VLAN tags on a frame. The first switch strips the outer tag and forwards it, revealing the second tag underneath, which can land the frame in a VLAN it was never authorized to reach.

The defense: disable auto-trunking on access ports, explicitly set them as access-only, and never leave VLAN 1 (the default) in active use.

## Related
- [[1. Computer Networking]]
- [[ARP, subnetting and icmp lab]]
- [[z - Error-Logs (gotchas)#Collision and broadcast domains|Error Log: Collision and broadcast domains]]
