***USE NMAP ON ROOT OR SUDO ONLY.***

```shell
# core syntax
sudo nmap [Scan Type(s)] [Options] {target specification}
```
## Host Discovery
* -sn : Ping scan (disable port scan)
* -sL : List scan
* -Pn : skip host discovery

## Port Scanning
* -sT : triggers connect scan (completes 3-way handshake)
* -sS : sends TCP SYN packets  (aka Stealthy Scan)
* -sU : scan UDP services

## Version Detection
* -O : tries to guess OS
* -sV : enables version detection
* -A : enables OS, version detection, traceroute

## Timing
* -T0, -T1, -T2, -T3, -T4, -T5
* -------------------> timing speed increase, no. of requests increased

### Options

* --min-parallelism  {numprobes}
* --max-parallelism  {numprobes}

* --min-rate {number}
* --max-rate  {number}                                {  rates : Packets/Second   }

* **Host Timeout** :
		--host-timeout {time}