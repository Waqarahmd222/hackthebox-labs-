# Hack The Box - Dancing

**Platform:** Hack The Box
**Difficulty:** Very Easy
**Tier:** 0
**Status:** Completed

## 1. Objective
Enumerate SMB services, access available shares, explore directories and retrieve the flag.

## 2. Reconnaissance

Nmap identified these open ports:

| Port | Service |
|---|---|
| 135/tcp | MSRPC |
| 139/tcp | NetBIOS-SSN |
| 445/tcp | SMB |
| 5985/tcp | WinRM |

## 3. Enumeration

Focused on SMB running on TCP port 445.

Command used:

```bash
smbclient -L //TARGET_IP/ -N
```

Discovered available SMB shares.

## 4. Initial Access

Connected to an accessible SMB share.

```bash
smbclient //TARGET_IP/SHARE_NAME -N
```

Successfully accessed the share without providing a password.

## 5. Directory Enumeration

- Listed available directories.
- Discovered two directories within a share.
- Investigated their contents.
- Located the flag file.

## 6. Post-Exploitation

Retrieved the flag successfully.

## 7. Security Finding

**Finding:** Unauthenticated access to an SMB share containing accessible files.

### Potential Impact

- Unauthorized access to shared resources.
- Sensitive information disclosure.
- Exposure of internal documents.

## 8. Remediation

- Restrict anonymous and guest SMB access.
- Apply proper share permissions.
- Follow least privilege.
- Monitor SMB access logs.
- Restrict TCP port 445 to trusted networks.

## 9. Tools Used

- Kali Linux
- Nmap
- SMBClient
- OpenVPN

## 10. Learning Outcomes

- Nmap scanning
- SMB enumeration
- Share discovery
- Anonymous access
- Directory exploration
- File retrieval

## 11. Personal Reflection

This was my third completed Hack The Box machine.

I learned how exposed SMB shares can provide access to files and directories without individual authentication.

**Next Machine:** Redeemer
