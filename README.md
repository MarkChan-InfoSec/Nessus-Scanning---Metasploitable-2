# Nessus-Scanning---Metasploitable-2
This is a lab showcasing vulnerability scanning of Metasploitable 2 virtual machine before and after remediation

Note: No real systems or machines were tested during the execution of this lab.

# Executive Summary

This project demonstrates an end-to-end vulnerability assessment and remediation workflow against an intentionally vulnerable Linux server (Metasploitable 2) in an isolated virtual lab. Using Tenable Nessus Essentials, I conducted baseline network discovery, triaged findings using CVSS v3.0 severity ratings, implemented OS-level remediations, and executed verification scans to confirm risk reduction


# Key Results

• Initial Baseline Scan: Identified 60+ vulnerabilities across the target host, including 5 Critical findings (CVSS 9.8–10.0) and multiple High-severity service exposures.
• Targeted Remediation: Eliminated two immediate remote root-access vectors—an unauthenticated port 1524 bind shell backdoor and a VNC service configured with default credentials.
• Verification Scan: Re-scanned the host post-remediation to confirm both Critical remote access paths were closed and no longer reachable over the network.


# Lab Architecture & Scope

• Scanner Host: Windows 11 running Tenable Nessus Essentials
• Target Machine: Metasploitable 2 (192.168.56.101 — Ubuntu 8.04 LTS)
• Network Topology: VirtualBox Host-Only Adapter (Isolated Lab Subnet)
• Scan Template: Basic Network Scan (Unauthenticated)
• State Management: VirtualBox Snapshots taken prior to remediation to preserve a reproducible baseline


Vulnerability Triage & Remediation Log


# 1. VNC Server 'password' Password

• Severity: Critical | CVSS v3.0: 10.0 | Port: 5900/tcp

• Plugin Family: Gain a shell remotely

• Risk Analysis: The VNC service was exposed to the network using the factory default password (password), allowing an attacker to gain immediate graphical root access without brute-force effort.

• Terminate Active VNC Process:
```bash
sudo killall Xrealvnc
```
Use code with caution.
• Verify Port 5900 is Closed:
```bash
sudo netstat -tulnp | grep 5900
```
• Verification Status: Resolved (Port 5900/tcp closed; Critical finding cleared on re-scan).

# 2. Bind Shell Backdoor Detection

• Severity: Critical | CVSS v3.0: 9.8 | Port: 1524/tcp

• Plugin Family: Backdoors

• Risk Analysis: An active root shell (ingreslock) was bound to TCP port 1524 via inetd, granting immediate unauthenticated remote command execution to any host on the subnet.

• Disable ingreslock & Restart openbsd-inetd:
```bash
sudo sed -i 's/^ingreslock/#ingreslock/' /etc/inetd.conf
sudo /etc/init.d/openbsd-inetd restart
```
• Verify Port 1524 is Closed:
```bash
sudo netstat -tulnp | grep 1524
```
• Verification Status: Resolved (Service disabled persistently in /etc/inetd.conf; Critical finding cleared on re-scan).


# 3. Canonical Ubuntu Linux SEoL (8.04.x)

• Severity: Critical | CVSS v3.0: 10.0

• Plugin Family: General

• Risk Analysis: Ubuntu 8.04 reached End-of-Life (EoL) and no longer receives vendor security updates, leaving core system libraries vulnerable to unpatched exploits.

• Enterprise Recommendation: Because EoL operating systems cannot be remediated through standard package updates, this asset should be decommissioned and its workloads migrated to a supported LTS release (e.g., Ubuntu 24.04 LTS).

# Verification Evidence (Before & After)

Baseline Scan results (Before Remediation)

<img width="1920" height="1080" alt="Beforer remediation screenshot 1" src="https://github.com/user-attachments/assets/7bb6135b-dde4-42a1-9ce6-cd3b9d9c3e14" />


Verification Scan (After Remediation)




