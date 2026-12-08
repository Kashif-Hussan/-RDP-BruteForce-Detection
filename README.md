# RDP Brute Force Detection — SOC Home Lab Project

## Overview

This project demonstrates an end-to-end Security Operations Center (SOC) lab environment designed to simulate, monitor, detect, and investigate RDP brute-force attacks using VirtualBox, Kali Linux, Windows 10, Sysmon, and Splunk Enterprise. It showcases practical SOC Analyst skills, including attack simulation, endpoint monitoring, log collection, SIEM integration, threat detection, and security event investigation within a controlled lab environment.


## Lab Architecture

| Component | Role | Details |
|---|---|---|
| Kali Linux | Attacker / SIEM | Splunk Enterprise (Indexer + Search Head) and Hydra for RDP brute-force simulation. |
| Windows 10 | Victim | Sysmon for endpoint monitoring and Splunk Universal Forwarder for log collection and forwarding. |
| Network | Isolated Environment | VirtualBox Host-Only Network (`192.168.56.0/24`) for secure communication between virtual machines. |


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


## Attack Simulation

An RDP brute-force attack was simulated using Hydra from Kali Linux against the Windows Server (192.168.56.10), targeting the Administrator account. A custom password list containing 16 candidate passwords, including the correct password, was used to validate the attack scenario.
**Execution Command:**

```bash
hydra -l windows -P passwdlst.txt rdp://192.168.56.10 -t 4 -V
```

**Result:** The simulation generated **15 failed login attempts**, followed by **1 successful authentication**, demonstrating a typical RDP brute-force pattern leading to account compromise.

This activity generated authentication events for subsequent log collection, SIEM detection, and security investigation in Splunk.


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


## Dashboard

A **Splunk Enterprise Dashboard** named `RDP Brute Force Detection` was developed to monitor authentication activity, identify suspicious login patterns, and visualize potential account compromise through four panels:

1. **Total Failed Login Attempts** — Single-value visualization displaying the total number of failed authentication attempts.
2. **Failed Logons Over Time** — Timeline chart highlighting login failure trends and potential brute-force activity.
3. **Successful Logon (Compromise Confirmed)** — Identifies successful authentication following repeated failed login attempts.
4. **Failed RDP Logon Attempts** — Detailed event table displaying failed authentication records for investigation.

*(Insert Splunk dashboard screenshot here)*

---

## MITRE ATT&CK Mapping

The simulated attack scenario maps to the following MITRE ATT&CK techniques:

| Tactic | Technique | Technique ID |
|:---|:---|:---|
| Credential Access | Brute Force | [T1110](https://attack.mitre.org/techniques/T1110/) |
| Initial Access | Valid Accounts | [T1078](https://attack.mitre.org/techniques/T1078/) |

---


## Key Findings & Investigation Notes

- **Source IP Analysis:** The failed RDP logon events (Event ID `4625`) recorded the source IP address as `192.168.56.101`, corresponding to the Kali Linux machine used during the attack simulation. This helped identify the source of the authentication attempts within the isolated lab network.

- **Brute-Force Activity:** Multiple failed login attempts (Event ID `4625`) against the `Administrator` account, followed by a successful login (Event ID `4624`), confirmed the simulated brute-force attack and subsequent account compromise.

- **SIEM Detection:** The collected Windows Security logs were successfully forwarded to Splunk and used to identify failed authentication attempts, monitor login activity, and investigate the successful login. These events also provide a foundation for creating correlation searches, threshold-based alerts, and security monitoring dashboards.
- **Brute-Force Detection Pattern:** A high volume of Event ID `4625` (failed logons) against a single account within a short time window, followed by Event ID `4624` (successful logon), provides a strong indicator of a potential brute-force attack followed by successful authentication.

- **SIEM Detection Opportunity:** This pattern can be used as a foundation for Splunk correlation searches, threshold-based alerts, and security monitoring dashboards.


## Skills Demonstrated

- **SOC Lab Development:** Built and configured a virtual SOC environment using VirtualBox and isolated networking.
- **Windows Endpoint Monitoring:** Configured Sysmon with SwiftOnSecurity configuration and Splunk Universal Forwarder for event collection.
- **Splunk SIEM Administration:** Managed indexes, receiving configurations, and troubleshooting permissions and connectivity issues.
- **Detection Engineering:** Developed SPL queries to identify and investigate suspicious authentication activity.
- **MITRE ATT&CK Framework:** Mapped simulated attack activity to relevant tactics and techniques.
- **Security Dashboard Development:** Created Splunk dashboards to visualize authentication events and monitor potential brute-force activity.
- **Incident Documentation:** Documented attack simulation, detection logic, investigation findings, and results.


## Next Steps

- **Implement Alerting:** Configure scheduled searches and alert actions to notify analysts of suspicious authentication activity.
- **Expand Attack Scenarios:** Extend the lab to simulate a broader attack chain, including reconnaissance, brute force, privilege escalation, and persistence.
- **Add Linux Attack Detection:** Introduce a Linux victim machine and implement SSH brute-force detection to expand monitoring capabilities.
