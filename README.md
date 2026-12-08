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

An RDP brute-force attack was simulated using Hydra from Kali Linux against the Windows Server (192.168.56.20), targeting the Administrator account. A custom password list containing 16 candidate passwords, including the correct password, was used to validate the attack scenario.

hydra -l Administrator -P passlist.txt rdp://192.168.56.20 -t 4 -V 

## Attack Simulation

Using **Hydra** on Kali Linux, an RDP brute-force attack was simulated against the Windows Server (`192.168.56.20`), targeting the `Administrator` account. A custom password list containing 16 candidate passwords, including the correct password, was used to validate the attack scenario.

**Execution Command:**

```bash
hydra -l Administrator -P passlist.txt rdp://192.168.56.20 -t 4 -V
```

**Result:** The simulation generated **15 failed login attempts**, followed by **1 successful authentication**, demonstrating a typical RDP brute-force pattern leading to account compromise.

This activity generated authentication events for subsequent log collection, SIEM detection, and security investigation in Splunk.
