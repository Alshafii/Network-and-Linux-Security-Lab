
# 🔐 Network & Linux Security Project

> **Final Project** — Packet Tracer Network Security + Linux System Hardening

---

## 📋 Table of Contents

1. [Project Overview](#project-overview)
2. [Part 1 — Packet Tracer (Network Security)](#part-1--packet-tracer-network-security)
   - [Topology Design](#topology-design)
   - [VLAN Configuration](#vlan-configuration)
   - [Router-on-a-Stick](#router-on-a-stick)
   - [ACL Configuration](#acl-configuration)
   - [Port Security](#port-security)
   - [Testing & Verification](#testing--verification)
3. [Part 2 — Linux Security (Kali Linux)](#part-2--linux-security-kali-linux)
   - [User & Privilege Audit](#user--privilege-audit)
   - [Least Privilege Principle](#least-privilege-principle)
   - [Firewall Configuration (UFW)](#firewall-configuration-ufw)
   - [SSH Hardening](#ssh-hardening)
   - [Log Monitoring](#log-monitoring)
4. [Results Summary](#results-summary)

---

## Project Overview

This project covers two main security scenarios:

| Scenario | Description |
|----------|-------------|
| **Packet Tracer** | Small company network divided into 3 departments using VLANs, secured with ACLs and Port Security |
| **Linux Security** | Kali Linux server hardened using Least Privilege, UFW Firewall, SSH hardening, and log monitoring |

---

## Part 1 — Packet Tracer (Network Security)

### Topology Design

**Devices Used:**
- 1x Cisco Router (1941)
- 1x Cisco Switch (2960-24TT)
- 3x PCs (one per department)

**Physical Connections:**

| From | Interface | To | Interface |
|------|-----------|----|-----------|
| PC-HR | NIC | Switch | Fa0/1 |
| PC-IT | NIC | Switch | Fa0/2 |
| PC-Finance | NIC | Switch | Fa0/3 |
| Switch | Gig0/1 | Router | Gig0/0 |

> All connections use **Copper Straight-Through** cables.

---

### VLAN Configuration

**IP Addressing Plan:**

| Department | VLAN | Subnet | PC IP | Gateway |
|-----------|------|--------|-------|---------|
| HR | 10 | 192.168.10.0/24 | 192.168.10.10 | 192.168.10.1 |
| IT | 20 | 192.168.20.0/24 | 192.168.20.10 | 192.168.20.1 |
| Finance | 30 | 192.168.30.0/24 | 192.168.30.10 | 192.168.30.1 |

**Switch CLI Commands:**

```bash
enable
configure terminal

# Create VLANs
vlan 10
name HR
exit

vlan 20
name IT
exit

vlan 30
name Finance
exit

# Assign ports to VLANs
interface fastEthernet 0/1
switchport mode access
switchport access vlan 10
exit

interface fastEthernet 0/2
switchport mode access
switchport access vlan 20
exit

interface fastEthernet 0/3
switchport mode access
switchport access vlan 30
exit

# Trunk port toward Router
interface gigabitEthernet 0/1
switchport mode trunk
exit

end
write memory
```

**Verification:**

```bash
show vlan brief
```

**Expected Output:**

```
VLAN  Name       Status    Ports
----  ---------  --------  --------
10    HR         active    Fa0/1
20    IT         active    Fa0/2
30    Finance    active    Fa0/3
```

---

### Router-on-a-Stick

Using sub-interfaces on the router to route between VLANs (Router-on-a-Stick method).

**Router CLI Commands:**

```bash
enable
configure terminal

interface gigabitEthernet 0/0.10
encapsulation dot1Q 10
ip address 192.168.10.1 255.255.255.0
exit

interface gigabitEthernet 0/0.20
encapsulation dot1Q 20
ip address 192.168.20.1 255.255.255.0
exit

interface gigabitEthernet 0/0.30
encapsulation dot1Q 30
ip address 192.168.30.1 255.255.255.0
exit

interface gigabitEthernet 0/0
no shutdown
exit

end
write memory
```

**Verification — ping from PC-HR to PC-IT:**

```
ping 192.168.20.10
```

Expected: 3/4 packets succeed (first timeout is normal — ARP resolution).

---

### ACL Configuration

**Security Rule:** HR department **cannot** access Finance department. IT has full access.

**Router CLI Commands:**

```bash
enable
configure terminal

ip access-list extended BLOCK_HR_FINANCE
deny ip 192.168.10.0 0.0.0.255 192.168.30.0 0.0.0.255
permit ip any any
exit

interface gigabitEthernet 0/0.10
ip access-group BLOCK_HR_FINANCE in
exit

end
write memory
```

**Testing:**

| Test | Source | Destination | Expected Result |
|------|--------|-------------|-----------------|
| HR → Finance | PC-HR (192.168.10.10) | PC-Finance (192.168.30.10) | ❌ Request Timed Out |
| IT → Finance | PC-IT (192.168.20.10) | PC-Finance (192.168.30.10) | ✅ Reply |
| HR → IT | PC-HR (192.168.10.10) | PC-IT (192.168.20.10) | ✅ Reply |

---

### Port Security

Prevents unauthorized devices from connecting to switch ports. Uses **Sticky MAC** learning.

**Switch CLI Commands:**

```bash
enable
configure terminal

interface fastEthernet 0/1
switchport mode access
switchport port-security
switchport port-security maximum 1
switchport port-security mac-address sticky
switchport port-security violation shutdown
exit

interface fastEthernet 0/2
switchport mode access
switchport port-security
switchport port-security maximum 1
switchport port-security mac-address sticky
switchport port-security violation shutdown
exit

interface fastEthernet 0/3
switchport mode access
switchport port-security
switchport port-security maximum 1
switchport port-security mac-address sticky
switchport port-security violation shutdown
exit

end
write memory
```

**Verification:**

```bash
show port-security interface fastEthernet 0/1
```

**Expected Output:**

```
Port Security              : Enabled
Port Status                : Secure-up
Violation Mode             : Shutdown
Maximum MAC Addresses      : 1
Sticky MAC Addresses       : 1
Security Violation Count   : 0
```

> After the first ping from each PC, the switch learns the MAC address automatically (sticky). Any different device plugged in will cause the port to **shutdown** immediately.

---

### Testing & Verification

**Full Test Results:**

| Test | Command | Result |
|------|---------|--------|
| VLANs created | `show vlan brief` | ✅ VLAN 10, 20, 30 visible |
| Inter-VLAN routing | `ping 192.168.20.10` from HR | ✅ Replies received |
| ACL blocking HR→Finance | `ping 192.168.30.10` from HR | ✅ Timed out |
| ACL allowing IT→Finance | `ping 192.168.30.10` from IT | ✅ Replies received |
| Port Security active | `show port-security int fa0/1` | ✅ Sticky MAC learned |

---

## Part 2 — Linux Security (Kali Linux)

**Environment:** Kali Linux on VirtualBox

---

### User & Privilege Audit

**Commands used to audit existing users:**

```bash
# View all users with a real shell
grep -E "/bin/bash|/bin/sh|/bin/zsh" /etc/passwd

# Check sudo group members
getent group sudo
```

**Audit Findings:**

| User | Shell | Issue |
|------|-------|-------|
| `root` | /usr/bin/zsh | ✅ Normal system user |
| `kali` | /usr/bin/zsh | ✅ Main user |
| `postgres` | /bin/bash | ⚠️ Service account — should not have a shell |

**Sudo Access:** Only `kali` had sudo — ✅ correct.

---

### Least Privilege Principle

Created two test users to simulate over-privileged accounts, then remediated them.

**Step 1 — Create test users with excess privileges:**

```bash
sudo useradd -m -s /bin/bash testuser1
sudo useradd -m -s /bin/bash testuser2
sudo usermod -aG sudo testuser1    # testuser1 given sudo (excess privilege)
```

**Step 2 — Remediation:**

```bash
# Remove sudo from testuser1
sudo deluser testuser1 sudo

# Remove shell from testuser2 and postgres
sudo usermod -s /usr/sbin/nologin testuser2
sudo usermod -s /usr/sbin/nologin postgres

# Remove shell from testuser1
sudo usermod -s /usr/sbin/nologin testuser1
```

**Verification:**

```bash
getent group sudo
grep -E "/bin/bash|/bin/sh|/bin/zsh" /etc/passwd
```

**Final State:**

| User | Shell | Sudo |
|------|-------|------|
| `root` | /usr/bin/zsh | — |
| `kali` | /usr/bin/zsh | ✅ Only sudo user |
| `testuser1` | /usr/sbin/nologin | ❌ Removed |
| `testuser2` | /usr/sbin/nologin | ❌ Never granted |
| `postgres` | /usr/sbin/nologin | ❌ Fixed |

---

### Firewall Configuration (UFW)

**Commands:**

```bash
# Install and enable UFW
sudo apt install ufw -y
sudo ufw enable

# Allow only SSH
sudo ufw allow ssh

# Default policies
sudo ufw default deny incoming
sudo ufw default allow outgoing
```

**Verification:**

```bash
sudo ufw status verbose
```

**Output:**

```
Status: active
Default: deny (incoming), allow (outgoing)

To          Action      From
--          ------      ----
22/tcp      ALLOW IN    Anywhere
22/tcp(v6)  ALLOW IN    Anywhere (v6)
```

**Result:** All incoming traffic is blocked except SSH (port 22). ✅

---

### SSH Hardening

**Edit SSH configuration:**

```bash
sudo nano /etc/ssh/sshd_config
```

**Settings applied:**

```
PermitRootLogin no        # Prevent root from logging in via SSH
PasswordAuthentication yes
MaxAuthTries 3            # Limit brute-force attempts
```

**Restart and verify:**

```bash
sudo systemctl restart ssh
sudo systemctl status ssh
```

**Expected output:**

```
● ssh.service - OpenBSD Secure Shell server
   Active: active (running)
   Main PID: XXXX (sshd)
   Server listening on 0.0.0.0 port 22.
```

**Why `PermitRootLogin no`?**
The `last` command showed root logged in via `pts/1` in January — a security risk. Direct root SSH access is disabled; privileged tasks must go through `sudo`.

---

### Log Monitoring

**Commands used to monitor for suspicious activity:**

```bash
# Check SSH service logs
sudo journalctl -u ssh --no-pager | tail -20

# Check SSH daemon logs
sudo journalctl _COMM=sshd | tail -20

# Check login history
last
```

**Findings from `last` command:**

| User | Event | Notes |
|------|-------|-------|
| `kali` | Regular logins | ✅ Normal |
| `root` | Logged in Jan 29 via pts/1 | ⚠️ Mitigated by PermitRootLogin no |
| `postgres` | Login recorded May 29 | ⚠️ Mitigated by nologin shell |

> No active SSH brute-force attempts or failed logins detected in journals.

---

## Results Summary

### Part 1 — Packet Tracer

| Task | Status |
|------|--------|
| VLAN setup (HR / IT / Finance) | ✅ Done |
| Router-on-a-Stick inter-VLAN routing | ✅ Done |
| ACL: HR blocked from Finance | ✅ Done |
| ACL: IT has full access | ✅ Done |
| Port Security with Sticky MAC | ✅ Done |
| All tests passed | ✅ Done |

### Part 2 — Linux Security

| Task | Status |
|------|--------|
| User and privilege audit | ✅ Done |
| Least Privilege applied | ✅ Done |
| UFW Firewall configured | ✅ Done |
| SSH hardening (no root login) | ✅ Done |
| Log monitoring reviewed | ✅ Done |

---

*Project completed on Kali Linux (VirtualBox) + Cisco Packet Tracer*

# 🔐 Network & Linux Security Project

> **Final Project** — Packet Tracer Network Security + Linux System Hardening

---

## 📋 Table of Contents

1. [Project Overview](#project-overview)
2. [Part 1 — Packet Tracer (Network Security)](#part-1--packet-tracer-network-security)
   - [Topology Design](#topology-design)
   - [VLAN Configuration](#vlan-configuration)
   - [Router-on-a-Stick](#router-on-a-stick)
   - [ACL Configuration](#acl-configuration)
   - [Port Security](#port-security)
   - [Testing & Verification](#testing--verification)
3. [Part 2 — Linux Security (Kali Linux)](#part-2--linux-security-kali-linux)
   - [User & Privilege Audit](#user--privilege-audit)
   - [Least Privilege Principle](#least-privilege-principle)
   - [Firewall Configuration (UFW)](#firewall-configuration-ufw)
   - [SSH Hardening](#ssh-hardening)
   - [Log Monitoring](#log-monitoring)
4. [Results Summary](#results-summary)

---

## Project Overview

This project covers two main security scenarios:

| Scenario | Description |
|----------|-------------|
| **Packet Tracer** | Small company network divided into 3 departments using VLANs, secured with ACLs and Port Security |
| **Linux Security** | Kali Linux server hardened using Least Privilege, UFW Firewall, SSH hardening, and log monitoring |

---

## Part 1 — Packet Tracer (Network Security)

### Topology Design

**Devices Used:**
- 1x Cisco Router (1941)
- 1x Cisco Switch (2960-24TT)
- 3x PCs (one per department)

**Physical Connections:**

| From | Interface | To | Interface |
|------|-----------|----|-----------|
| PC-HR | NIC | Switch | Fa0/1 |
| PC-IT | NIC | Switch | Fa0/2 |
| PC-Finance | NIC | Switch | Fa0/3 |
| Switch | Gig0/1 | Router | Gig0/0 |

> All connections use **Copper Straight-Through** cables.

---

### VLAN Configuration

**IP Addressing Plan:**

| Department | VLAN | Subnet | PC IP | Gateway |
|-----------|------|--------|-------|---------|
| HR | 10 | 192.168.10.0/24 | 192.168.10.10 | 192.168.10.1 |
| IT | 20 | 192.168.20.0/24 | 192.168.20.10 | 192.168.20.1 |
| Finance | 30 | 192.168.30.0/24 | 192.168.30.10 | 192.168.30.1 |

**Switch CLI Commands:**

```bash
enable
configure terminal

# Create VLANs
vlan 10
name HR
exit

vlan 20
name IT
exit

vlan 30
name Finance
exit

# Assign ports to VLANs
interface fastEthernet 0/1
switchport mode access
switchport access vlan 10
exit

interface fastEthernet 0/2
switchport mode access
switchport access vlan 20
exit

interface fastEthernet 0/3
switchport mode access
switchport access vlan 30
exit

# Trunk port toward Router
interface gigabitEthernet 0/1
switchport mode trunk
exit

end
write memory
```

**Verification:**

```bash
show vlan brief
```

**Expected Output:**

```
VLAN  Name       Status    Ports
----  ---------  --------  --------
10    HR         active    Fa0/1
20    IT         active    Fa0/2
30    Finance    active    Fa0/3
```

---

### Router-on-a-Stick

Using sub-interfaces on the router to route between VLANs (Router-on-a-Stick method).

**Router CLI Commands:**

```bash
enable
configure terminal

interface gigabitEthernet 0/0.10
encapsulation dot1Q 10
ip address 192.168.10.1 255.255.255.0
exit

interface gigabitEthernet 0/0.20
encapsulation dot1Q 20
ip address 192.168.20.1 255.255.255.0
exit

interface gigabitEthernet 0/0.30
encapsulation dot1Q 30
ip address 192.168.30.1 255.255.255.0
exit

interface gigabitEthernet 0/0
no shutdown
exit

end
write memory
```

**Verification — ping from PC-HR to PC-IT:**

```
ping 192.168.20.10
```

Expected: 3/4 packets succeed (first timeout is normal — ARP resolution).

---

### ACL Configuration

**Security Rule:** HR department **cannot** access Finance department. IT has full access.

**Router CLI Commands:**

```bash
enable
configure terminal

ip access-list extended BLOCK_HR_FINANCE
deny ip 192.168.10.0 0.0.0.255 192.168.30.0 0.0.0.255
permit ip any any
exit

interface gigabitEthernet 0/0.10
ip access-group BLOCK_HR_FINANCE in
exit

end
write memory
```

**Testing:**

| Test | Source | Destination | Expected Result |
|------|--------|-------------|-----------------|
| HR → Finance | PC-HR (192.168.10.10) | PC-Finance (192.168.30.10) | ❌ Request Timed Out |
| IT → Finance | PC-IT (192.168.20.10) | PC-Finance (192.168.30.10) | ✅ Reply |
| HR → IT | PC-HR (192.168.10.10) | PC-IT (192.168.20.10) | ✅ Reply |

---

### Port Security

Prevents unauthorized devices from connecting to switch ports. Uses **Sticky MAC** learning.

**Switch CLI Commands:**

```bash
enable
configure terminal

interface fastEthernet 0/1
switchport mode access
switchport port-security
switchport port-security maximum 1
switchport port-security mac-address sticky
switchport port-security violation shutdown
exit

interface fastEthernet 0/2
switchport mode access
switchport port-security
switchport port-security maximum 1
switchport port-security mac-address sticky
switchport port-security violation shutdown
exit

interface fastEthernet 0/3
switchport mode access
switchport port-security
switchport port-security maximum 1
switchport port-security mac-address sticky
switchport port-security violation shutdown
exit

end
write memory
```

**Verification:**

```bash
show port-security interface fastEthernet 0/1
```

**Expected Output:**

```
Port Security              : Enabled
Port Status                : Secure-up
Violation Mode             : Shutdown
Maximum MAC Addresses      : 1
Sticky MAC Addresses       : 1
Security Violation Count   : 0
```

> After the first ping from each PC, the switch learns the MAC address automatically (sticky). Any different device plugged in will cause the port to **shutdown** immediately.

---

### Testing & Verification

**Full Test Results:**

| Test | Command | Result |
|------|---------|--------|
| VLANs created | `show vlan brief` | ✅ VLAN 10, 20, 30 visible |
| Inter-VLAN routing | `ping 192.168.20.10` from HR | ✅ Replies received |
| ACL blocking HR→Finance | `ping 192.168.30.10` from HR | ✅ Timed out |
| ACL allowing IT→Finance | `ping 192.168.30.10` from IT | ✅ Replies received |
| Port Security active | `show port-security int fa0/1` | ✅ Sticky MAC learned |

---

## Part 2 — Linux Security (Kali Linux)

**Environment:** Kali Linux on VirtualBox

---

### User & Privilege Audit

**Commands used to audit existing users:**

```bash
# View all users with a real shell
grep -E "/bin/bash|/bin/sh|/bin/zsh" /etc/passwd

# Check sudo group members
getent group sudo
```

**Audit Findings:**

| User | Shell | Issue |
|------|-------|-------|
| `root` | /usr/bin/zsh | ✅ Normal system user |
| `kali` | /usr/bin/zsh | ✅ Main user |
| `postgres` | /bin/bash | ⚠️ Service account — should not have a shell |

**Sudo Access:** Only `kali` had sudo — ✅ correct.

---

### Least Privilege Principle

Created two test users to simulate over-privileged accounts, then remediated them.

**Step 1 — Create test users with excess privileges:**

```bash
sudo useradd -m -s /bin/bash testuser1
sudo useradd -m -s /bin/bash testuser2
sudo usermod -aG sudo testuser1    # testuser1 given sudo (excess privilege)
```

**Step 2 — Remediation:**

```bash
# Remove sudo from testuser1
sudo deluser testuser1 sudo

# Remove shell from testuser2 and postgres
sudo usermod -s /usr/sbin/nologin testuser2
sudo usermod -s /usr/sbin/nologin postgres

# Remove shell from testuser1
sudo usermod -s /usr/sbin/nologin testuser1
```

**Verification:**

```bash
getent group sudo
grep -E "/bin/bash|/bin/sh|/bin/zsh" /etc/passwd
```

**Final State:**

| User | Shell | Sudo |
|------|-------|------|
| `root` | /usr/bin/zsh | — |
| `kali` | /usr/bin/zsh | ✅ Only sudo user |
| `testuser1` | /usr/sbin/nologin | ❌ Removed |
| `testuser2` | /usr/sbin/nologin | ❌ Never granted |
| `postgres` | /usr/sbin/nologin | ❌ Fixed |

---

### Firewall Configuration (UFW)

**Commands:**

```bash
# Install and enable UFW
sudo apt install ufw -y
sudo ufw enable

# Allow only SSH
sudo ufw allow ssh

# Default policies
sudo ufw default deny incoming
sudo ufw default allow outgoing
```

**Verification:**

```bash
sudo ufw status verbose
```

**Output:**

```
Status: active
Default: deny (incoming), allow (outgoing)

To          Action      From
--          ------      ----
22/tcp      ALLOW IN    Anywhere
22/tcp(v6)  ALLOW IN    Anywhere (v6)
```

**Result:** All incoming traffic is blocked except SSH (port 22). ✅

---

### SSH Hardening

**Edit SSH configuration:**

```bash
sudo nano /etc/ssh/sshd_config
```

**Settings applied:**

```
PermitRootLogin no        # Prevent root from logging in via SSH
PasswordAuthentication yes
MaxAuthTries 3            # Limit brute-force attempts
```

**Restart and verify:**

```bash
sudo systemctl restart ssh
sudo systemctl status ssh
```

**Expected output:**

```
● ssh.service - OpenBSD Secure Shell server
   Active: active (running)
   Main PID: XXXX (sshd)
   Server listening on 0.0.0.0 port 22.
```

**Why `PermitRootLogin no`?**
The `last` command showed root logged in via `pts/1` in January — a security risk. Direct root SSH access is disabled; privileged tasks must go through `sudo`.

---

### Log Monitoring

**Commands used to monitor for suspicious activity:**

```bash
# Check SSH service logs
sudo journalctl -u ssh --no-pager | tail -20

# Check SSH daemon logs
sudo journalctl _COMM=sshd | tail -20

# Check login history
last
```

**Findings from `last` command:**

| User | Event | Notes |
|------|-------|-------|
| `kali` | Regular logins | ✅ Normal |
| `root` | Logged in Jan 29 via pts/1 | ⚠️ Mitigated by PermitRootLogin no |
| `postgres` | Login recorded May 29 | ⚠️ Mitigated by nologin shell |

> No active SSH brute-force attempts or failed logins detected in journals.

---

## Results Summary

### Part 1 — Packet Tracer

| Task | Status |
|------|--------|
| VLAN setup (HR / IT / Finance) | ✅ Done |
| Router-on-a-Stick inter-VLAN routing | ✅ Done |
| ACL: HR blocked from Finance | ✅ Done |
| ACL: IT has full access | ✅ Done |
| Port Security with Sticky MAC | ✅ Done |
| All tests passed | ✅ Done |

### Part 2 — Linux Security

| Task | Status |
|------|--------|
| User and privilege audit | ✅ Done |
| Least Privilege applied | ✅ Done |
| UFW Firewall configured | ✅ Done |
| SSH hardening (no root login) | ✅ Done |
| Log monitoring reviewed | ✅ Done |

---

*Project completed on Kali Linux (VirtualBox) + Cisco Packet Tracer*
