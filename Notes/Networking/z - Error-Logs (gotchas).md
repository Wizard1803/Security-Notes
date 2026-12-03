### Collision and broadcast domains
- Related: [[Data Link Layer#Collision Domain|Collision Domain]] · [[Data Link Layer#Broadcast Domain|Broadcast Domain]]
- Question / what I got wrong:  No. of collision domains, and broadcast domains
- What I said: 
- Why I got it wrong (mixed up two things / didn't know / guessed): had no clarity on how it works, so gave wrong answer

### Subnetting
- Related: [[Network Layer#Subnetting|Subnetting]] · [[ARP, subnetting and icmp lab]]
- Question / what I got wrong: host count
  just revise the numericals from hand notes.

another one:
* in block method, the block size are the starting points like:
* Ex :  block size 16, and .100 sits in the block that starts at 96, with the next block starting at 112.
* and this is ending on 111 not 112, 
* second mistake here was about usable hosts range, first and last will be excluded for them because they are network and broadcast respectively.

### Nmap states
- Question / what I got wrong: what filtered state tells 
- What I said: someone like admin had revoked us
- Correct answer : the firewall filtered out us and didn't allow us
- Why I got it wrong (mixed up two things / didn't know / guessed): because my thinking was same that, firewall or admin revoked us

### DNS
- Related: [[Application layer#DNS|DNS]]
- Question / what I got wrong: what happens before site is requested
- What I said: root server has the records
- Correct answer : root and tld just refers to another servers, the authoritative server holds the records

*  the flow becomes : root -> TLD -> Authoritative server

### NAT
- Related: [[1. Computer Networking]]
- Question / what I got wrong: the isp gives one ip, One ip for all devices on the network, 
						  how does the router know which data/reply is whose, where to send?
- What I said: router has route tables
- Correct answer : not the route tables, the NAT/PAT translation table remembers the connection ip and port no. so the response is sent back to that.
- **How it works (PAT, the home-router version):**
	1. Laptop A (192.168.1.10, source port 50001) sends a request to a website.
	2. The router rewrites the source to its **public IP and a unique port**, say 203.0.113.5:40001, and records it in the translation table: `40001 → 192.168.1.10:50001`.
	3. Laptop B and C get their own entries, for example `40002` and `40003`, using the same public IP.
	4. When a reply arrives for 203.0.113.5:40001, the router looks it up in the table, rewrites the destination back to 192.168.1.10:50001, and forwards it.