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

Windows Server (Security, System, Sysmon logs)
        │  Splunk Universal Forwarder
        ▼
Kali Linux — Splunk Enterprise (receiving on :9997)
        │
        ▼
   Indexed in `windows_logs`
