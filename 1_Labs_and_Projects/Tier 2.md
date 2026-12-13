# Vaccine
(medium)
ftp +zip2john + hash cracking + reverse shell + linux sudo privilege escalation

there was ftp service poorly configured, I connected anonymously and got a backup zip file that was password protected, converted the zip into a hash with zip2john and cracked the hash to get the password of the file.

the file was unpacked, it had webpage files, and then visiting the site, it had login page
the index had admin user and password hardcoded, so logged in to site.

then it had postgres database, used sqlmap to check sql injection, it gave us, search variable is vulnerable, then we get into os-shell through sql injection.
in os shell we used payload to get reverse shell and got access, from that we got, then we found user flag in there, postgres@vaccine

For system flag:
need root
machine uses php and sql, we will find sudo password for postgres in dashboard.php, it was hardcoded, then connect through ssh(cuz now we have password and reverse shell dies )

now after connecting through ssh, we will check for sudo permissions of current user:
it has permission to execute vi on a .conf file
so check how we can exploit this on gtfobins.github.io 
from there we executed the command and opened the vi editor on that file, now we have root privileges
in the editor we typed the commands from gtfobins, it opened a shell in that and by crosschecking we got : whoami root :)
system flag was in root directory

## Things to remember, learnTier 2
Reverse shell payloads practice
url query string checking or tests for vulnerabilities
practice abusing privileges to escalate

---
# Oopsie
Linux

