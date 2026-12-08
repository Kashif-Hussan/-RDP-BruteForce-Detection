# RDP Brute Force Detection — SOC Home Lab Project

## Overview

This project demonstrates an end-to-end Security Operations Center (SOC) lab environment designed to simulate, monitor, detect, and investigate RDP brute-force attacks using VirtualBox, Kali Linux, Windows Server 2022, Sysmon, and Splunk Enterprise. It showcases practical SOC Analyst skills, including attack simulation, endpoint monitoring, log collection, SIEM integration, threat detection, and security event investigation within a controlled lab environment.

## Lab Architecture

Component	Role	Configuration & Responsibilities
Kali Linux	Attacker / SIEM	Hosts Splunk Enterprise (Indexer + Search Head) and Hydra for attack simulation and security event analysis.
Windows Server 2022	Target / Victim	Configured with Sysmon for endpoint monitoring and Splunk Universal Forwarder for log collection and forwarding.
Network	Isolated Lab Environment	VirtualBox Host-Only Network (192.168.56.0/24) for secure, controlled communication between virtual machines.
