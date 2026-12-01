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


## Related
- [[1. Computer Networking]]
- [[Data Link Layer]]
- [[Wireless Networks#IPsec|Wireless Networks (IPsec)]]
- [[ARP, subnetting and icmp lab]]
- [[z - Error-Logs (gotchas)#Subnetting|Error Log: Subnetting]]
