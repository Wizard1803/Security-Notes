In [[lab1.pkt]] there are 3 PC, 2 Switches, and 1 router

refer file for topology diagram

### About the addressing:

PC1,PC2, and router are in 192.168.1.0/24 subnet
now PC3 is in 10.0.0.1/24
??
what was done in it?
ping PC3 from PC1

### Observations:

![Packet Tracer ICMP and ARP event list](../Assets/Networking/icmp%20and%20arp.png)


* PC1 generated a ICMP echo request (ping), with destination ip address as 10.0.0.1
* its arp table had no mac address, so it kept the icmp and sent arp instead.
* then arp packets are sent, these are broadcast message so they went to all devices till router, not past the router.
* after ARP reply came back, ARP table was updated with the mac addresses.
* then ICMP request started with source and destination IP as : 192.168.1.10 and 10.0.0.1
* and the destination MAC address was of the router in that network.
* after the request came to router, it checked the mac address and confirmed, because dest. mac address is in its receiving part.
* then it sees the dest. IP and makes the packet a hop, and the TTL is subtracted by 1.
* and the dest. mac is updated for the request, and passed on to the network of that device.

## Related
- [[Network Layer#Address Resolution Protocol|ARP]]
- [[Network Layer#Subnetting|Subnetting]]
- [[Data Link Layer#Broadcast Domain|Broadcast Domain]]
- [[z - Error-Logs (gotchas)#Subnetting|Error Log: Subnetting]]