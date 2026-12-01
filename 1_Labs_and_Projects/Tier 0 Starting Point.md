# Meow 
piece of cake
port scanning->port 23 open-> telnet-> root(without password)-> flag

## Fawn
piece of cake
Ports scan -> ftp port open -> use ftp client to connect -> login with anonymous -> get flag file

## Dancing 
(easy must have knowledge of smbclient)
***SMB*** <u>Server message Block</u>:
SMB runs at the Application or Presentation layers of the OSI mode. Using the SMB protocol, an application (or the user of an application) can access files at a remote server,
along with other resources such as printers. Thus, a client application can read, create, and update files on the remote server.

An SMB-enabled storage on the network is called a ***share*** .
If SMB allows clients to create, edit, retrieve, and remove files on a share, there is a clear need for an authentication mechanism. At a user level, SMB clients are required to provide a username/password combination to see or interact with the contents of the SMB share.
A network administrator can sometimes make mistakes and accidentaly allow logins without any valid credentials or using either guest accounts or anonymous log-ons .

![[Pasted image 20260813001206.png]]

### Foothold
**smbclient** :  is a command-line tool in the Samba suite that lets Linux and Unix systems connect to SMB/CIFS file shares and printers on Windows or network servers .

tried : admin, c, workshares

Common Commands
- **List available shares:** `smbclient -L //server_ip_or_name -U username`
- **Connect to a specific share:** `smbclient //server_ip_or_name/share_name -U username`
- **Connect with no password (guest/anonymous):** `smbclient /server_ip_or_name/share_name -N`
- **List files inside the share (interactive mode):** Type `ls` or `dir` at the `smb: \>` prompt.
- **Download a file:** `get filename`
- **Upload a file:** `put local_filename remote_filename`
- **Exit the interactive shell:** `exit` or `quit`

## Redeemer
(knowledge of redis-cli)

***Redis*** -- <u>Remote Dictionary Server</u> :
It is a No SQL database, it stores data in key : value pairs (Dictionaries). Mostly it is used to store cache data .
 In-memory databases are the ones that rely essentially on the primary memory for data storage (meaning that the database is managed in the RAM of the system) .
In-memory databases like Redis are typically used to cache data that is frequently requested for quick retrieval. For example, if there is a website that returns some prices on the front page of the site. The website may be written to first check if the needed prices are in Redis, and if not, then check the traditional database (like MySQL or MongoDB). When the value is loaded from the database, it is then stored in Redis for some shorter period of time (seconds or minutes or hours), to handle any similar requests that arrive during that timeframe. For a site with lots of traffic, this configuration allows for much faster retrieval for the majority of requests, while still having stable long term storage in the main database.

redis-cli commands used : -h hostname - to connect
info : in this command we got server version etc. but Keyspace is important, it showed us database and keys
select 0: to work on db0
keys * : to get all keys
get <keyname> : to show values of key from database


flow:-
first nmap revealed that redis service is open, then using redis-cli tool, gave access to redis service, and using redis shell, info could be gathered that revealed that there is only 1 database, after selecting that database, we checked the keys present using `keys *` and here we got flag key.
then i downloaded the key:value using `get` command

## Target: [Machine Name] | IP: [IP Address]

## 1. Nmap Dump

```bash
# Paste raw Nmap output here
````

## 2. Enumeration / Rabbit Holes

- Port 80:
    
- Port 445:
    
- Note: (e.g., "Tried admin/admin on the login panel, didn't work. Moving to SMB.")
    

## 3. Foothold

- **Vector:**
    
- **Payload/Command used:**
    
```bash
# Paste the exact reverse shell or exploit command here
```

_(Drop screenshot of user shell here)_

## 4. Privilege Escalation

- **Vector:**
    
- **Command used:**
    
```bash
# Paste the privesc command here
```

_(Drop screenshot of root shell here)_

## 5. Loot (Credentials, Hashes, Flags)

- User.txt:
    
- Root.txt:
    
- Hashes: