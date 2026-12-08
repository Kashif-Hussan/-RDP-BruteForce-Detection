# RDP Brute Force Detection — SOC Home Lab Project

## Overview

This project demonstrates an end-to-end Security Operations Center (SOC) lab environment designed to simulate, monitor, detect, and investigate RDP brute-force attacks using VirtualBox, Kali Linux, Windows 10, Sysmon, and Splunk Enterprise. It showcases practical SOC Analyst skills, including attack simulation, endpoint monitoring, log collection, SIEM integration, threat detection, and security event investigation within a controlled lab environment.

## Lab Architecture

| Component | Role | Details |
|---|---|---|
| Kali Linux | Attacker / SIEM | Splunk Enterprise (Indexer + Search Head) and Hydra for RDP brute-force simulation. |
| Windows 10 | Victim | Sysmon for endpoint monitoring and Splunk Universal Forwarder for log collection and forwarding. |
| Network | Isolated Environment | VirtualBox Host-Only Network (`192.168.56.0/24`) for secure communication between virtual machines. |

## Data pipeline:

Windows (Security, System & Sysmon Event Logs)
           │
           │  Splunk Universal Forwarder
           │  (Log Collection & Forwarding)
           ▼
Kali Linux — Splunk Enterprise
           │  (Receiving Port: 9997)
           ▼
Splunk Index: `windows_logs`
        (Centralized Log Storage & Analysis)

## Attack Simulation

An RDP brute-force attack was simulated using Hydra from Kali Linux against the Windows Server (192.168.56.10), targeting the Administrator account. A custom password list containing 16 candidate passwords, including the correct password, was used to validate the attack scenario.
**Execution Command:**

```bash
hydra -l windows -P passwdlst.txt rdp://192.168.56.10 -t 4 -V
```

**Result:** The simulation generated **15 failed login attempts**, followed by **1 successful authentication**, demonstrating a typical RDP brute-force pattern leading to account compromise.

This activity generated authentication events for subsequent log collection, SIEM detection, and security investigation in Splunk.

**Data Pipeline:**

```text
Windows 11(Security, System & Sysmon Event Logs)
        │
        │  Splunk Universal Forwarder
        │  (Log Collection & Forwarding)
        ▼
Kali Linux — Splunk Enterprise
        │  (Receiving Port: 9997)
        ▼
Splunk Index: `windows_logs`
        (Centralized Log Storage & Analysis)
```

## Detection Logic (Splunk SPL)

**1. Failed Logon Attempts (Event ID: 4625)**

Identifies failed Windows authentication attempts and extracts key fields for investigation.

```spl
index=windows_logs sourcetype="WinEventLog:Security" EventCode=4625
| table _time, Failure_Reason, Account_Name, Source_Network_Address, Logon_Type
| sort -_time
```

**2. Successful Logon Following Failed Attempts (Event ID: 4624)**

Identifies successful authentication events for the `Administrator` account.

```spl
index=windows_logs sourcetype="WinEventLog:Security" EventCode=4624 Account_Name=Administrator
| table _time, Account_Name, Source_Network_Address, Logon_Type
```

**3. Failed Logon Volume Over Time (Alerting / Dashboard)**

Tracks failed authentication attempts over time to identify unusual login activity and potential brute-force patterns.

```spl
index=windows_logs sourcetype="WinEventLog:Security" EventCode=4625
| timechart span=1m count AS failed_logons
```
