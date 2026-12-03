## DNS
* It's global database system for Internet addressing, mail and other information. 
* DNS servers translate domain names to IP addresses.
* TLD - Top Level Domain: .com, .edu,       etc. etc.
* in Zones each domain name is typically served by 2 or more DNS servers (primary and secondary)
* Primary server contains master copy of data for a zone.
* Secondary servers get copies of this data through zone transfers.

	**Zone Transfer**
	* A primary server loads all information from the disk file.
	* The secondary server loads all information from the primary server.
	* When the primary downloads information from the secondary, it is called zone transfer.

 **Name Resolution Process**
 * The commonly used server is BIND (Berkeley Internal Name Domain).
	 * Runs under UNIX as a process called named
* When an application needs some information from the server, it invokes the DNS name resolver.
	* DNS translates a fully qualified domain name into the corresponding IP address.
	* Using the command nslookup.
	* If the name server does not have the information locally, it asks its primary server, and so on.
	* Recursive resolution
	* Iterative resolution

### DNS Resource Records (RR)
* Domain Name System's distributed database is composed of resource records (RRs), which are divided into classes for different kinds of networks.
* Resource records provide a mapping between domain names and network objects.
* The most common network objects are the addresses of Internet hosts, but the Domain Name System is designed to accommodate a wide range of different objects.
* A zone consists of a group of resource records, beginning with a Start of Authority (SOA) record.
* The SOA record identifies the domain name of the zone.
* There will be a name server (NS) record for the primary name server for this zone. There might also be NS records for the secondary name servers.
* The NS records are used to identify which of the name servers are authoritative.
## Client Server
* process that is offering some service - Server
* Process that is requesting the service - Client
* Server waits for client requests

* Server process initializes, then goes to sleep waiting for client request.
* Client request the server
* when the server process finishes it goes to sleep, waits for next request.

### Iterative Server
* Used when the server process knows in advance how long it takes to handle each request and it handles each request itself.
	* Single copy of server runs at all times.
	* A client may have to wait if the server is busy.

### Concurrent Servers
* Used when the amount of work required to handle a request is unknown; the server starts another process to handle each request.
	* A copy of the server caters to a client’s request in a dedicated fashion.
	* As many copies of server as there are client requests.
## socket - basic idea
* The *Socket* is the method for achieving inter-process communication (IPC).
* It is used to allow one process to speak to another (one same or different machine)

* When two processes located on two machines communicate, we define `Association` and `Socket`
	* `Association` : a 5-tuple
		* Protocol
		* Local Ip address
		* local port number
		* remote ip address
		* remote ip address
	* `Socket` : also k/a half association (a 3-tuple)
		* Protocol, local IP address, local port number
		* Protocol, remote IP address, remote port number
## FTP
* Facilitates transfer of files over network.
* Server/Client Model
* FTP often works with
	* TCP
	* Telnet
* Defined as RFC959

* The FTP client initiates the first connection, referred to as the control connection, to well-known ***port 21*** (the client’s port is typically ephemeral). It is on this port that an FTP server listens for and accepts new connections
* The control connection is used for all of the control commands a client user uses to log on to the server, manipulate files, and terminate a session. This is also the connection across which the FTP server will send messages to the client in response to these control commands.
* the data connection is established on server port 20.
* FTP transfers the data over data connection. FTP only opens a data connection when a client issues a command requiring a data transfer, such as a request to retrieve a file, or to view a list of the files available

![FTP control and data connection](../../Assets/Networking/canvas.png)

* The client FTP application is built with a protocol interpreter (PI), a data transfer process (DTP), and a user interface.
* The server FTP application typically only consists of a PI and DTP

![FTP client-server transfer flow](../../Assets/Networking/canvas.webp)

## HTTP
## Telnet
## SMTP
## Related
- [[1. Computer Networking#Client - Server|1. Computer Networking (Client - Server)]]
- [[z - Error-Logs (gotchas)#DNS|Error Log: DNS]]