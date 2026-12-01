In [[lab1.pkt]] there are 3 PC, 2 Switches, and 1 router

refer file for topology diagram

About the addressing:

PC1,PC2, and router are in 192.168.1.0/24 subnet
now PC3 is in 10.0.0.1/24

what was done in it?
ping PC3 from PC1

Observations:

![[icmp and arp.png]]


* PC1 generated a ICMP echo request (ping), with destination ip address as 10.0.0.1
* its arp table had no mac address, so it kept the icmp and sent arp instead.
* then arp packets are sent, these are broadcast message so they went to all devices till router, not past the router.

## Related
- [[Network Layer#Address Resolution Protocol|ARP]]
- [[Network Layer#Subnetting|Subnetting]]
- [[Data Link Layer#Broadcast Domain|Broadcast Domain]]
- [[z - Error-Logs (gotchas)#Subnetting|Error Log: Subnetting]]