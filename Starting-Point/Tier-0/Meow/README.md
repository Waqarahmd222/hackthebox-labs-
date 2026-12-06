# Hack The Box - Meow

**Platform:** Hack The Box  
**Difficulty:** Very Easy  
**Tier:** 0  
**Status:** Completed

## 1. Reconnaissance

- Obtained target IP from HTB.
- Scanned the target using Nmap.
- Discovered TCP port 23 open.
- Identified Telnet service.

## 2. Enumeration

- Investigated the Telnet service.
- Connected to the target.
- Tested common usernames.
- Discovered root login with a blank password.

## 3. Initial Access

- Username: root
- Password: Blank
- Successfully obtained root access.

## 4. Post-Exploitation

- Explored the filesystem.
- Located flag.txt.
- Retrieved the flag.

## 5. Vulnerability

Remote root authentication through Telnet with an empty password.

## 6. Impact

- Unauthorized administrative access.
- Exposure of sensitive information.
- Potential complete system compromise.

## 7. Remediation

- Disable Telnet.
- Use SSH.
- Enforce strong authentication.
- Restrict remote root login.

## 8. Tools Used

- Kali Linux
- Nmap
- Telnet

## 9. Learning Outcomes

- Network reconnaissance
- Port scanning
- Service enumeration
- Telnet
- Linux privileges
- Authentication misconfiguration

## 10. Personal Reflection

This was my first completed Hack The Box machine.

I learned how an exposed service with weak authentication can lead to administrative access.
