# Hack The Box - Fawn

**Platform:** Hack The Box
**Difficulty:** Very Easy
**Tier:** 0
**Status:** Completed

## 1. Objective
Gain access to the target FTP service and retrieve the flag.

## 2. Reconnaissance
- Obtained the target IP from HTB.
- Scanned the target using Nmap.
- Discovered the FTP service running on TCP port 21.

## 3. Enumeration
- Investigated the FTP service.
- Connected to the target using an FTP client.
- Encountered an authentication prompt.
- Tested anonymous authentication.
- Successfully logged in using the username `anonymous` and a blank password.

## 4. Initial Access
Anonymous FTP authentication was accepted.

## 5. Post-Exploitation
- Explored accessible FTP directories.
- Located flag.txt.
- Retrieved the flag successfully.

## 6. Security Finding

**Finding:** Anonymous FTP access.

**Impact:**
- Unauthorized access to exposed files.
- Potential sensitive information disclosure.
- Potential file modification if write permissions are enabled.

## 7. Remediation
- Disable anonymous FTP if it is not required.
- Restrict FTP access to authorized users.
- Apply least-privilege file permissions.
- Prefer secure file transfer protocols such as SFTP or FTPS.
- Monitor FTP access logs.

## 8. Tools Used
- Kali Linux
- Nmap
- FTP client
- OpenVPN

## 9. Learning Outcomes
- FTP service identification.
- FTP enumeration.
- Anonymous authentication.
- File retrieval.
- Understanding access control misconfigurations.

## 10. Personal Reflection

This was my second completed Hack The Box machine.

I learned how anonymous FTP authentication can expose files to users who do not have individual credentials.

**Next Machine:** Dancing
