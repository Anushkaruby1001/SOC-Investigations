# SSH Suspicious Login Attempt Investigation Using Splunk

## 1. Investigation Overview

### Case Type
SSH suspicious login attempt

### Platform
Splunk

### Dataset
Boss of the SOC (BOTS) v3

### Objective
Investigate a suspicious SSH connection attempt, identify the source IP, understand attacker behavior, and determine whether a successful compromise occurred.

---

# 2. Initial Investigation

## Alert / Suspicious Activity

The investigation started by looking for suspicious SSH-related activity in Linux authentication logs.

Search query:

    "Failed password" OR "Invalid user"

The relevant sourcetype found:

    linux_secure

Important log source:

    /var/log/secure

---

# 3. Identifying the Suspicious IP

A suspicious SSH event was found:

Source IP:

    197.52.75.218

Target Host:

    mars.i-08e52f8b5a034012d


Event:

    Invalid user admin from 197.52.75.218 port 58357


Analysis:

The external IP attempted to authenticate using the username:

    admin

However, the username did not exist on the target system.

---

# 4. SSH Authentication Analysis

Additional event:

    Connection closed by 197.52.75.218 port 58357 [preauth]


Meaning:

The connection was terminated before authentication completed.

No evidence of successful login was found.

---

# 5. Network Traffic Investigation

The same IP was investigated across different sourcetypes.

Search:

    197.52.75.218


A TCP network event was found.

Sourcetype:

    stream:tcp


Important fields:

    src_ip: 197.52.75.218
    dest_ip: 172.31.12.76
    dest_port: 22
    app: ssh
    protocol_stack: ip:tcp:ssh


Analysis:

The network flow confirms that the IP established an SSH connection with the target server.

Communication:

    197.52.75.218  --->  172.31.12.76:22


---

# 6. DNS Investigation

A DNS event was found:

Sourcetype:

    stream:dns


Event:

    query:
    host-197.52.75.218.tedata.net.us-west-1.compute.internal


Response:

    NXDomain


Analysis:

The SSH server performed a reverse DNS lookup to identify the connecting IP.

The lookup failed because no matching DNS record existed.

This supports the SSH warning:

    POSSIBLE BREAK-IN ATTEMPT


---

# 7. Investigation Timeline

## 14:35:49

TCP connection established.

Source:

    197.52.75.218


Destination:

    172.31.12.76:22


---

## 14:35:52

SSH authentication attempt detected.

Action:

    Invalid user admin


---

## 14:35:52

Connection closed:

    preauth


Authentication was not completed.

---

## 14:36:04

Reverse DNS lookup failed:

    NXDomain


---

# 8. Findings

## Confirmed

✓ External IP attempted SSH access

✓ SSH service was targeted

✓ Username "admin" was attempted

✓ Reverse DNS lookup failed

✓ Connection ended before authentication


---

## Not Found

✗ No successful login

✗ No evidence of account compromise

✗ No evidence of command execution

✗ No evidence of persistence


---

# 9. Final Assessment

The activity appears to be a failed SSH authentication attempt from an external IP address.

The attacker attempted to access the SSH service using an invalid username (`admin`). The connection ended before authentication was completed.

Based on available logs, there is no evidence that the system was compromised.

Severity:

Low / Medium

Reason:

Suspicious external SSH activity was observed, but no successful access occurred.


---

# 10. Analyst Lessons Learned

During this investigation I learned:

- How to investigate SSH authentication logs in Splunk
- How to identify suspicious source IP addresses
- How to correlate multiple sourcetypes
- Difference between network logs and authentication logs
- Importance of timeline creation
- How DNS, TCP, and Linux authentication logs provide different evidence


---

# Tools Used

- Splunk
- BOTS v3 Dataset
- Linux Secure Logs
- TCP Network Logs
- DNS Logs