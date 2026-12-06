# Hack The Box - Redeemer

**Platform:** Hack The Box
**Difficulty:** Very Easy
**Tier:** 0
**Status:** Completed

## 1. Objective

Enumerate the exposed Redis database service and retrieve the flag.

## 2. Reconnaissance

- Obtained target IP from HTB.
- Performed Nmap scanning.
- Identified Redis running on TCP port 6379.

## 3. Enumeration

Connected to Redis using:

```bash
redis-cli -h TARGET_IP -p 6379
```

### Commands Used

| Command | Purpose |
|---|---|
| PING | Check Redis connectivity |
| INFO | Retrieve server information |
| DBSIZE | Count keys in selected database |
| KEYS * | List matching keys |
| GET flag | Retrieve flag value |

## 4. Initial Access

Successfully connected to the Redis service without providing authentication credentials.

## 5. Database Enumeration

- Checked Redis connectivity using PING.
- Retrieved server information using INFO.
- Checked the number of keys using DBSIZE.
- Listed keys using KEYS *.
- Identified the flag key.
- Retrieved its value using GET flag.

## 6. Security Finding

**Finding:** Exposed Redis service without authentication.

### Potential Impact

- Unauthorized database access.
- Sensitive information disclosure.
- Unauthorized modification or deletion of records.
- Potential further compromise depending on server configuration.

## 7. Remediation

- Enable Redis authentication and appropriate ACLs.
- Restrict Redis access to trusted hosts.
- Never expose Redis directly to untrusted networks.
- Apply least-privilege permissions.
- Monitor database access.

## 8. Tools Used

- Kali Linux
- Nmap
- Redis CLI
- OpenVPN

## 9. Learning Outcomes

- Redis fundamentals.
- Redis service identification.
- Redis CLI usage.
- Database enumeration.
- Key discovery.
- Retrieving stored values.
- Database security misconfigurations.

## 10. Personal Reflection

This was my fourth completed Hack The Box machine.

I learned how to interact with an exposed Redis database, inspect server information, enumerate keys, and retrieve stored values.

**Next Machine:** Explosion
