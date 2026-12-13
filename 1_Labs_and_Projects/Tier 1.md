## Appointment

*(Note: All techniques were executed in authorized HTB lab environments.)*
## The Engineer's Perspective 
*(Write 2-3 sentences here. What was your biggest takeaway? Did a specific protocol surprise you? How does this vulnerability happen in the real world? Share your thoughts, not a Wikipedia definition.)* 

---
# Appointment: SQL Injection
**OS:** Linux | **Difficulty:** Easy

## Executive Summary
Initial access was achieved by exploiting a misconfigured [Service/Protocol], followed by privilege escalation leveraging [Misconfiguration/CVE]. 

## 1. Discovery
A network scan revealed [Number] open ports, with the primary attack surface being an exposed [Service Name] service on port [Port Number].

```bash
# Clean, truncated Nmap output
````

## 2. Exploitation (Foothold)

Because the service failed to enforce [Security Control, e.g., authentication / input validation], I was able to [Action performed].

```bash
# Exact exploit command
```

_(Screenshot of foothold)_

## 3. Privilege Escalation

Enumerating the internal system revealed [Misconfiguration]. By exploiting this, I escalated to administrative privileges.

```bash
# Exact privesc command
```

_(Screenshot of root)_

## 4. Remediation

To secure this infrastructure, system administrators must implement the following:

**Fix 1:** (e.g., Disable anonymous access in vsftpd.conf)
    
**Fix 2:** (e.g., Implement least-privilege RBAC)

---
# Sequel: [Core Vulnerability]
**OS:** Linux | **Difficulty:** Easy

## Executive Summary
Initial access was achieved by exploiting a misconfigured [Service/Protocol], followed by privilege escalation leveraging [Misconfiguration/CVE]. 

## 1. Discovery
A network scan revealed [Number] open ports, with the primary attack surface being an exposed [Service Name] service on port [Port Number].

```bash
# Clean, truncated Nmap output
````

## 2. Exploitation (Foothold)

Because the service failed to enforce [Security Control, e.g., authentication / input validation], I was able to [Action performed].

```bash
# Exact exploit command
```

_(Screenshot of foothold)_

## 3. Privilege Escalation

Enumerating the internal system revealed [Misconfiguration]. By exploiting this, I escalated to administrative privileges.

```bash
# Exact privesc command
```

_(Screenshot of root)_

## 4. Remediation

To secure this infrastructure, system administrators must implement the following:

**Fix 1:** (e.g., Disable anonymous access in vsftpd.conf)
    
**Fix 2:** (e.g., Implement least-privilege RBAC)

---
# Crocodile: [Core Vulnerability]
**OS:** Linux | **Difficulty:** Easy

## Executive Summary
Initial access was achieved by exploiting a misconfigured [Service/Protocol], followed by privilege escalation leveraging [Misconfiguration/CVE]. 

## 1. Discovery
A network scan revealed [Number] open ports, with the primary attack surface being an exposed [Service Name] service on port [Port Number].

```bash
# Clean, truncated Nmap output
````

## 2. Exploitation (Foothold)

Because the service failed to enforce [Security Control, e.g., authentication / input validation], I was able to [Action performed].

```bash
# Exact exploit command
```

_(Screenshot of foothold)_

## 3. Privilege Escalation

Enumerating the internal system revealed [Misconfiguration]. By exploiting this, I escalated to administrative privileges.

```bash
# Exact privesc command
```

_(Screenshot of root)_

## 4. Remediation

To secure this infrastructure, system administrators must implement the following:

**Fix 1:** (e.g., Disable anonymous access in vsftpd.conf)
    
**Fix 2:** (e.g., Implement least-privilege RBAC)

---
# Responder: [Core Vulnerability]
**OS:**  Windows | **Difficulty:** Easy

## Executive Summary
Initial access was achieved by exploiting a misconfigured [Service/Protocol], followed by privilege escalation leveraging [Misconfiguration/CVE]. 

## 1. Discovery
A network scan revealed [Number] open ports, with the primary attack surface being an exposed [Service Name] service on port [Port Number].

```bash
# Clean, truncated Nmap output
````

## 2. Exploitation (Foothold)

Because the service failed to enforce [Security Control, e.g., authentication / input validation], I was able to [Action performed].

```bash
# Exact exploit command
```

_(Screenshot of foothold)_

## 3. Privilege Escalation

Enumerating the internal system revealed [Misconfiguration]. By exploiting this, I escalated to administrative privileges.

```bash
# Exact privesc command
```

_(Screenshot of root)_

## 4. Remediation

To secure this infrastructure, system administrators must implement the following:

**Fix 1:** (e.g., Disable anonymous access in vsftpd.conf)
    
**Fix 2:** (e.g., Implement least-privilege RBAC)

---
# Three: Miscofigured AWS S3 bucket
**OS:** Linux  | **Difficulty:** Easy

## Executive Summary
Initial access was achieved by exploiting a misconfigured [Service/Protocol], followed by privilege escalation leveraging [Misconfiguration/CVE]. 
Enumerated the website, (passive - found that it is in .php) subdomain enumeration revealed that it has "s3" subdomain, then used aws-cli to get access and uploaded a shell php file, that helped to execute commands on server,  then after establishing reverse shell, a flag found on the server, in the /var/www/

## 1. Discovery
A network scan revealed 2 open ports, with the primary attack surface being an **http** service on port 80.

```bash
# Nmap output

Starting Nmap 7.98 ( https://nmap.org )
Nmap scan report for 10.129.227.248
Host is up (0.85s latency).
Not shown: 998 closed tcp ports (reset)
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 7.6p1 Ubuntu 4ubuntu0.7 (Ubuntu Linux; protocol 2.0)
| ssh-hostkey: 
|   2048 17:8b:d4:25:45:2a:20:b8:79:f8:e2:58:d7:8e:79:f4 (RSA)
|   256 e6:0f:1a:f6:32:8a:40:ef:2d:a7:3b:22:d1:c7:14:fa (ECDSA)
|_  256 2d:e1:87:41:75:f3:91:54:41:16:b7:2b:80:c6:8f:05 (ED25519)
80/tcp open  http    Apache httpd 2.4.29 ((Ubuntu))
|_http-server-header: Apache/2.4.29 (Ubuntu)
|_http-title: The Toppers
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 34.12 seconds
````

* After enumerating the IP address, Enumerated the website:
	* First the passive site data, from the source, it showed index.php and other .php files, that confirmed that server port is running on php.

* Second Enumerated the Sub-domains:

```shell
# Gobuster Output

```

* There was an active "s3.thetoppers.htb", 
## 2. Exploitation (Foothold)

Because the service failed to enforce [Security Control, e.g., authentication / input validation], I was able to [Action performed].

```bash
# Exact exploit command
```

_(Screenshot of foothold)_

## 3. Privilege Escalation

Enumerating the internal system revealed [Misconfiguration]. By exploiting this, I escalated to administrative privileges.

```bash
# Exact privesc command
```

_(Screenshot of root)_

## 4. Remediation

To secure this infrastructure, system administrators must implement the following:

**Fix 1:** (e.g., Disable anonymous access in vsftpd.conf)
    
**Fix 2:** (e.g., Implement least-privilege RBAC)

