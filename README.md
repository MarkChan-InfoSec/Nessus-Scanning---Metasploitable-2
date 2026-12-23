# Nessus-Scanning---Metasploitable-2
This is a lab showcasing vulnerability scanning of Metasploitable 2 virtual machine before and after remediation

Note: No real systems or machines were tested during the execution of this lab.

# Executive Summary

This project demonstrates an end-to-end vulnerability assessment and remediation workflow against an intentionally vulnerable Linux server (Metasploitable 2) in an isolated virtual lab. Using Tenable Nessus Essentials, I conducted baseline network discovery, triaged findings using CVSS v3.0 severity ratings, implemented OS-level remediations, and executed verification scans to confirm risk reduction


# Key Results

• **Initial Baseline Scan**: Identified 67 vulnerabilities across the target host (192.168.56.101), including 5 Critical findings (CVSS v3.0 9.8–10.0) and multiple High-severity service exposures.

• **Targeted Remediation**: Closed two immediate remote root-access vectors—the VNC service using the default password credential (TCP/5900) and the unauthenticated ingreslock bind shell backdoor (TCP/1524)—and mitigated SSLv2/SSLv3 exposure by enforcing TLS without SSLv2/SSLv3 in Postfix and disabling legacy SSL on PostgreSQL 8.3 as a lab workaround.

• **End-of-Life Risk Documentation**: Documented Ubuntu 8.04 LTS (Canonical Ubuntu Linux SEoL, CVSS v3.0 10.0) as an OS-level risk requiring decommissioning and migration to a supported LTS release rather than in-place patching.

• **Verification Scan**: Re-scanned the host with the same unauthenticated Basic Network Scan template and verified closed ports locally (netstat, ss) and active Postfix settings (postconf) to confirm risk reduction.


# Lab Architecture & Scope

• Scanner Host: Windows 11 running Tenable Nessus Essentials
• Target Machine: Metasploitable 2 (192.168.56.101 — Ubuntu 8.04 LTS)
• Network Topology: VirtualBox Host-Only Adapter (Isolated Lab Subnet)
• Scan Template: Basic Network Scan (Unauthenticated)
• State Management: VirtualBox Snapshots taken prior to remediation to preserve a reproducible baseline

# Prerequisites/Requirements for this lab
1. Make sure to install the Metasploitable 2 Virtual Machine by going to the Metasploitable project page on Sourceforge or on Rapid7 Metasploitable documentation page. The Metasploitable 2 will serve as your target machine and the virtual machine that you will scan for vulnerabilities.
https://sourceforge.net/projects/metasploitable/

2. Once everything is installed and your virtual machine is booted successfully go to settings in the network tab and set the network adapter to Host-only adapter. This helps your VM to connect to your host computer while keeping it isolated from external connections or devices.
<img width="981" height="647" alt="image" src="https://github.com/user-attachments/assets/ddc46a73-e7a1-426a-9a1f-8459d6280969" />

3. Once you've entered your credentials and successfully entered inside the Metasploitable 2 VM, enter the command ifconfig to check the new IP address of your target machine. This is the IP address that you will use in Tenable Nessus to scan this virtual machine's vulnerabilities.

Show M2 IP address
```
ifconfig
```

<img width="728" height="397" alt="image" src="https://github.com/user-attachments/assets/3b1c83c9-85ee-4ebd-b971-689159b1c4b6" />

4. Always keep your Metasploitable 2 VM open for the duration of the scanning in Tenable Nessus otherwise the scanning won't be successful.

If no other problems and alll requirements are met then you are ready with the Vulnerability Assessment on Metasploitable 2 VM


## Vulnerability Triage & Remediation Log


### 1. VNC Server 'password' Password
<img width="1677" height="868" alt="image" src="https://github.com/user-attachments/assets/93c58e78-4238-4905-8035-9e7c594b817c" />

• Severity: Critical | CVSS v3.0: 10.0 | Port: 5900/tcp

• Plugin Family: Gain a shell remotely

• Risk Analysis: The VNC service was exposed to the network using the factory default password (password), allowing an attacker to gain immediate graphical root access without brute-force effort.

• Terminate Active VNC Process:
```bash
sudo killall Xtightvnc
```
<img width="572" height="70" alt="image" src="https://github.com/user-attachments/assets/bf1cbeae-ddcf-41b0-a537-29fa23b1fe07" />

• Verify Port 5900 is Closed:
```bash
sudo netstat -tulnp | grep 5900
```
<img width="731" height="75" alt="image" src="https://github.com/user-attachments/assets/0a40b153-b0ed-4839-9b24-0cf29345caa4" />

• Verification Status: Resolved (Port 5900/tcp closed; Critical finding cleared on re-scan).


### 2. Bind Shell Backdoor Detection
<img width="1677" height="880" alt="image" src="https://github.com/user-attachments/assets/6fe62148-b1c4-45f6-b4c6-925a1b0b9e86" />

• Severity: Critical | CVSS v3.0: 9.8 | Port: 1524/tcp

• Plugin Family: Backdoors

• Risk Analysis: An active root shell (ingreslock) was bound to TCP port 1524 via inetd, granting immediate unauthenticated remote command execution to any host on the subnet.

• Disable ingreslock & Restart openbsd-inetd:
```bash
sudo sed -i 's/^ingreslock/#ingreslock/' /etc/inetd.conf
sudo /etc/init.d/openbsd-inetd restart
```
<img width="731" height="77" alt="image" src="https://github.com/user-attachments/assets/be30004b-9c7c-4e20-89ab-340e16ac5dff" />

• Verify Port 1524 is Closed:
```bash
sudo ss -ltnp | grep 1524
```
<img width="556" height="45" alt="image" src="https://github.com/user-attachments/assets/a581bb8e-fc8c-49ab-95ab-85797dc91bc3" />

• Verification Status: Resolved (Service disabled persistently in /etc/inetd.conf; Critical finding cleared on re-scan).

### 3. SSL Version 2 and 3 Protocol Detect
<img width="1912" height="935" alt="image" src="https://github.com/user-attachments/assets/3765ed57-2efd-4482-946e-4b29cc09eb8d" />
<img width="1887" height="926" alt="image" src="https://github.com/user-attachments/assets/a9791749-2ebb-4fb7-a70a-f71a442ebcdb" />

• Severity: Critical | CVSS 9.8

Go to root user 
```
sudo -i
```
Do the postfix
```
postconf -e smtpd_tls_security_level=encrypt 'smtpd_tls_mandatory_protocols=!SSLv2,!SSLv3'
/etc/init.d/postfix restart
```
<img width="727" height="98" alt="image" src="https://github.com/user-attachments/assets/90186ddb-fc8d-4100-b62d-6d529dcf504e" />

Check to verify postfix has the correct settings.
```
postconf smtpd_tls_security_level smtpd_tls_mandatory_protocols
```
<img width="730" height="146" alt="image" src="https://github.com/user-attachments/assets/84b7a000-a840-4e48-ad33-225bb05c92cb" />


Then PostgreSQL
```
sed -i '76s/.*/ssl = off/' /etc/postgresql/8.3/main/postgresql.conf
/etc/init.d/postgresql-8.3 restart
```
<img width="731" height="92" alt="image" src="https://github.com/user-attachments/assets/756dc3ee-111c-480c-8f45-8eed57f6dc6b" />


### 4. Canonical Ubuntu Linux SEoL (8.04.x)
<img width="1655" height="881" alt="image" src="https://github.com/user-attachments/assets/ca861c2e-d3d4-49c4-a982-ff030fe8bb7f" />

• Severity: Critical | CVSS v3.0: 10.0

• Plugin Family: General

• Risk Analysis: Ubuntu 8.04 reached End-of-Life (EoL) and no longer receives vendor security updates, leaving core system libraries vulnerable to unpatched exploits.

• Enterprise Recommendation: Because EoL operating systems cannot be remediated through standard package updates, this asset should be decommissioned and its workloads migrated to a supported LTS release (e.g., Ubuntu 24.04 LTS).

# Verification Evidence (Before & After)

### Baseline Scan results (Before Remediation)

<img width="1917" height="932" alt="image" src="https://github.com/user-attachments/assets/29a7fe03-c09e-44c3-adae-dbf19795d51a" />


### Verification Scan (After Remediation)
<img width="1896" height="931" alt="image" src="https://github.com/user-attachments/assets/635b9f2f-8d56-4dc6-ae23-ae32cd124cc6" />

After applying OS- and service-level fixes, I re-ran the unauthenticated Basic Network Scan against 192.168.56.101 using the same Nessus template to confirm the changes took effect over the network:

----------------------------------------------------------------------------------------------------------------------------------------------------------------

**VNC Server 'password' Password (Plugin 61708 | TCP/5900)**: Cleared after stopping Xtightvnc and confirming port 5900 was no longer listening with netstat. (Note: Stopping the process closes it for the current session; disabling the startup service keeps it closed after a reboot.)

**Bind Shell Backdoor Detection (Plugin 51988 | TCP/1524)**: Cleared persistently after commenting out ingreslock in /etc/inetd.conf, restarting openbsd-inetd, and verifying port 1524 was closed with ss.

**SSL Version 2 and 3 Protocol Detection (Plugin 20007)**: Updated Postfix with smtpd_tls_security_level=encrypt and smtpd_tls_mandatory_protocols=!SSLv2, !SSLv3, restarted Postfix, and checked active settings via postconf. If Plugin 20007 still appears on another port, it indicates another legacy service on Metasploitable 2 is still offering SSLv2/SSLv3.

**Remaining Findings**: Lower-priority issues and end-of-life OS findings (Ubuntu 8.04 LTS) remain documented as accepted lab risk because Metasploitable 2 is intentionally vulnerable and cannot be upgraded like a production host.








