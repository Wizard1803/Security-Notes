## Network layer
* it controls exchange of data packets, data packets are transferred from node to node until they reach target.
* to implement this, network layer identifies the individual network nodes, sets up and clear connection channels, takes care of routing and data flow control.
* layer 3 is responsible for these functions:
	* Logical Addressing
	* Routing
* Protocols are defined for each layer, they are transparent to protocols of layers above and below, some protocols fulfill tasks of several layers, two or more layers also.
* Most used protocols in this layer are: 
	* IPv4 / IPv6
	* IPsec
	* ICMP - Internet control message protocol
	* IGMP - Internet Group management protocol
	* RIP - routing information protocol
	* OSPF - Open shortest path first

## IP Addresses
* Each host in network can be identified by MAC address, that allows data exchange in this one network.
* If the host in another network, knowledge of MAC address is not enough, Addressing on Internet is done via IPv4 / IPv6 address.
* IPv4 / IPv6 - describes the unique postal address and district of the receiver's building.
* MAC - describes the exact floor and apartment of the receiver.

## Subnetting
* division of address range of IPv4 addresses into smaller address ranges is `Subnetting `.
* subnet is a logical segment of a network 
* refer hand notes for subnetting 
* and this chat for practice in more detail : https://claude.ai/share/d812be63-98c1-413b-98ed-1767ccb3acc8 (for me only, private chat)

## MAC Address
* Each host in a network has its own `48`-bit (`6 octets`) `Media Access Control` (`MAC`) address, represented in hexadecimal format. `MAC` is the `physical address` for our network interfaces.
* When an IP packet is delivered, it must be addressed on `layer 2` to the destination host's physical address or to the router / NAT, which is responsible for routing. Each packet has a `sender address` and a `destination address`.
* The MAC address consists of a total of `6 bytes`. The first half (`3 bytes` / `24 bit`) is the so-called `Organization Unique Identifier` (`OUI`) defined by the `Institute of Electrical and Electronics Engineers` (`IEEE`) for the respective manufacturers.
* The last half of the MAC address is called the `Individual Address Part` or `Network Interface Controller` (`NIC`), which the manufacturers assign. The manufacturer sets this bit sequence only once and thus ensures that the complete address is unique.

* the last two bits in the first octet can play another essential role. The last bit can have two states, 0 and 1, as we already know. The last bit identifies the MAC address as `Unicast` (`0`) or `Multicast` (`1`). With `unicast`, it means that the packet sent will reach only one specific host.
* With `multicast`, the packet is sent only once to all hosts on the local network, which then decides whether or not to accept the packet based on their configuration. The `multicast` address is a unique address, just like the `broadcast` address, which has fixed octet values.

* The second last bit in the first octet identifies whether it is a `global OUI`, defined by the IEEE, or a `locally administrated` MAC address.
* 1101 11`0`0 - Global OUI
* 1101 11`1`0 -  Locally Administrated

## Address Resolution Protocol
* ARP is network protocol, used to resolve a network layer (layer 3) IP address to a link layer (layer 2) MAC address.
* When a device on a LAN wants to communicate with another device, it sends a broadcast message containing the destination IP address and its own MAC address. The device with the matching IP address responds with its own MAC address, and the two devices can then communicate directly using their MAC addresses. This process is known as **ARP resolution**.
* ARP Request -> ARP Reply

```shell

1   0.000000 10.129.12.100 -> 10.129.12.255 ARP 60  Who has 10.129.12.101?  Tell 10.129.12.100
2   0.000015 10.129.12.101 -> 10.129.12.100 ARP 60  10.129.12.101 is at AA:AA:AA:AA:AA:AA

3   0.000030 10.129.12.102 -> 10.129.12.255 ARP 60  Who has 10.129.12.103?  Tell 10.129.12.102
4   0.000045 10.129.12.103 -> 10.129.12.102 ARP 60  10.129.12.103 is at BB:BB:BB:BB:BB:BB
```

* `ARP spoofing`, also known as `ARP cache poisoning` or `ARP poison routing`, is an attack that can be done using tools like [Ettercap](https://github.com/Ettercap/ettercap) or [Cain & Abel](https://github.com/xchwarze/Cain) in which we send falsified ARP messages over a LAN. The goal is to associate our MAC address with the IP address of a legitimate device on the company's network, effectively allowing us to intercept traffic intended for the legitimate device.

### TTL (Time-To-Live)
* It prevents packets from circulating indefinitely on the network in the event of routing loops. Each time a packet passes through a router, the router decrements the `TTL value by 1`. 
* When the TTL value reaches `0`, the router discards the packet and sends an ICMP `Time Exceeded` message back to the sender.
* We can also use `TTL` to determine the number of hops a packet has taken and the approximate distance to the destination. For example, if a packet has a `TTL` of 10 and takes 5 hops to reach its destination, it can be inferred that the destination is approximately 5 hops away.
* Windows systems (`2000/XP/2003/Vista/10`) typically have a default `TTL` value of 128, while macOS and Linux systems typically have a default `TTL` value of 64 and Solaris' default `TTL` value of 255.

### VoIP (Voice over IP)

### Routing 
* Router with each packet :
	1. Receives a frame, strips the L2 header, and reads the **destination IP**.
	2. Looks it up in the **routing table**.
	3. Finds the **best match**, then ARPs for the next hop's MAC (if not cached), builds a new frame, and forwards.
	4. Decrements **TTL** by 1. If TTL hits 0, it drops the packet and sends ICMP Time Exceeded.
	5. If nothing matches and there's no default route, it drops the packet and sends ICMP "destination unreachable".

* **Three kinds of entries:**
	- **Connected:** networks directly attached to its interfaces (added automatically)
	- **Static:** typed in by an admin
	- **Default (`0.0.0.0/0`):** "anything not listed goes here" (usually towards the internet)

**Longest prefix wins.** If a table has `10.0.0.0/8` and `10.1.1.0/24`, a packet to 10.1.1.5 uses the /24

### When two routes have the same prefix
The router compares **administrative distance (AD)**, a trust rating where lower is better:

| Source    | AD  |
| --------- | --- |
| Connected | 0   |
| Static    | 1   |
| OSPF      | 110 |
| RIP       | 120 |
Longest prefix is checked first, then AD, then metric.

> **on a compromised host, `ip route` / `route print` shows which networks it can reach. That is how you find pivot targets.**
> The first thing to check on a compromised host is `ip route` (Linux) or `route print` (Windows). Extra routes or a second interface point to other networks, which are your pivot targets.
#### Static vs dynamic routing

- **Static:** you type the routes. Simple, predictable and invisible to attackers on the wire, but it doesn't adapt to failures and doesn't scale.
- **Dynamic:** routers exchange routes with each other (RIP, OSPF, BGP, EIGRP) and adapt when a link fails. These are Tier 3 for us, so you only need the idea: routers share what they know, and that's why a dynamic protocol can be abused if its messages aren't authenticated.

## NAT (Network Address Translation)
* IPv4 ran short, and private ranges can't be routed on internet.
* Private ranges :
		* 10.0.0.0/8
		* 172.16.0.0/12
		* 192.168.0.0/16

| Term              | Meaning                                                      |
| ----------------- | ------------------------------------------------------------ |
| **Inside local**  | The host's private IP (192.168.1.10)                         |
| **Inside global** | The same host's public IP as seen from outside (203.0.113.5) |
| **Outside**       | The remote server                                            |
### Types of NAT

|Type|Mapping|Used for|
|---|---|---|
|**Static NAT**|1 private IP ↔ 1 fixed public IP|Publishing a server (inbound access works)|
|**Dynamic NAT**|Private IPs ↔ a **pool** of public IPs (first come, first served)|Rare today|
|**PAT / NAT overload**|Many private IPs ↔ **1 public IP**, separated by **port numbers**|Home and office routers|
#### How PAT works, step by step
1. PC1 (192.168.1.10:50001) sends to 8.8.8.8:80.
2. The router rewrites the **source** to 203.0.113.5:40001 and records it in the NAT table.
3. The reply arrives for 203.0.113.5:40001. The router looks it up, rewrites the **destination** back to 192.168.1.10:50001, and forwards it.
4. Unsolicited traffic (no table entry) is dropped.

* NAT rewrites addresses in the **IP header** and the **ports in the TCP/UDP header**, and recalculates the checksums.

**Red team link:**
- Reverse shells work because the target initiates the connection.
- On an internal pentest, you're usually behind the target's NAT too, so your callback address must be reachable from them.
- A host's **public IP ≠ its real IP**: many machines share one public IP, so don't treat a public IP as one machine in your scope.

## IPv6
* **128-bit** addresses written in hex, e.g. `2001:db8:1::10`. `::` replaces one run of zero groups, and leading zeros can be dropped.
- **No broadcast.** It uses **multicast** and **NDP (Neighbor Discovery Protocol)** instead of ARP.
- Address types:
    - **Link-local** `fe80::/10`: auto-assigned on every interface, works only on the local segment
    - **Global unicast** `2000::/3`: routable internet addresses
    - **Unique local** `fc00::/7`: the IPv6 equivalent of private addresses
    - **Loopback** `::1`
- **Auto-configuration (SLAAC):** hosts build their own address from a router's advertisement, with no DHCP needed.
- NAT is generally not used, because there are plenty of addresses.

**Why it matters for red team:** Windows enables IPv6 by default and prefers it, even on networks that only run IPv4. An attacker can send **rogue router advertisements or DHCPv6 replies** (tools like **mitm6**) and become the victim's DNS server. This is a classic way to start AD attacks (relay attacks through ntlmrelayx). Defenders often forget IPv6 exists, so scanning it often reveals extra attack surface.
## Related
- [[1. Computer Networking]]
- [[Data Link Layer]]
- [[Wireless Networks#IPsec|Wireless Networks (IPsec)]]
- [[ARP, subnetting and icmp lab]]
- [[z - Error-Logs (gotchas)#Subnetting|Error Log: Subnetting]]
