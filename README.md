---

# 📜 Log Monitoring & Forensic Analysis Report

**Intern Name:** *Yuvaraj*
**Date:** February 3, 2026
**Task ID:** Task 12 – Log Monitoring & SIEM Basics
**Environment:** Linux & Windows
**Tools Used:**

* Linux Syslog (`/var/log/auth.log`)
* Windows Event Viewer

---

## 1. Executive Summary

This report presents the results of a log monitoring and forensic analysis exercise conducted to identify unauthorized authentication attempts across Linux and Windows systems. A simulated brute-force attack scenario was created by generating multiple failed login attempts.

Through systematic log review, clear **Indicators of Compromise (IoCs)** were identified, including repeated authentication failures from the same source address. The findings demonstrate how security logs serve as primary forensic evidence and how SIEM-based correlation rules can detect potential attacks early, reducing incident response time and risk exposure.

---

## 2. Technical Concepts

### 2.1 The “5 Ws” of a Log Entry

For logs to be useful in security investigations, they must clearly answer the following five questions:

1. **When** – The exact timestamp of the event (UTC or local time).
2. **Where** – The source of the activity (IP address, hostname, or workstation).
3. **Who** – The user or account involved in the event.
4. **What** – The action performed (e.g., login attempt, file access).
5. **Result** – The outcome of the action (success or failure).

Logs that fail to capture these elements limit visibility and weaken forensic investigations.

---

### 2.2 SIEM (Security Information and Event Management)

A SIEM platform (such as **Splunk**, **Wazuh**, or **QRadar**) centralizes and analyzes log data to improve threat detection.

**Core SIEM Functions:**

* **Log Aggregation:** Collects logs from servers, endpoints, firewalls, and applications into a centralized system.
* **Normalization:** Converts different log formats into a common structure for analysis.
* **Correlation:** Links multiple events together to identify attack patterns (e.g., multiple failed logins followed by a successful one).
* **Alerting:** Generates real-time alerts based on predefined detection rules.

SIEM tools are critical in SOC environments where manual log review is impractical.

---

## 3. Log Analysis Findings

### 3.1 Linux Authentication Log Analysis

**Log Source:**
`/var/log/auth.log`

**Search Pattern:**
`Failed password`

**Observed Log Sample:**

```text
Feb 3 17:30:01 kali sshd[4421]: Failed password for invalid user hacker from 127.0.0.1 port 44202 ssh2
```

**Forensic Breakdown:**

| Field                 | Value                   |
| --------------------- | ----------------------- |
| **Timestamp**         | Feb 3, 17:30:01         |
| **Service**           | `sshd` (SSH Daemon)     |
| **Event Type**        | Authentication Failure  |
| **Target Username**   | `hacker` (Invalid user) |
| **Source IP Address** | `127.0.0.1`             |
| **Protocol**          | SSH (version 2)         |

**Security Significance:**
Repeated “Failed password” entries targeting invalid users are a strong indicator of **brute-force or credential-stuffing attempts**, especially when occurring in rapid succession from the same IP address.

---

### 3.2 Windows Security Log Analysis

**Tool Used:** Windows Event Viewer
**Log Type:** Security

**Relevant Event ID:**
**4625 – An account failed to log on**

**Observed Details:**

| Field                      | Value                                 |
| -------------------------- | ------------------------------------- |
| **Target Account Name**    | `yuvaraj`                             |
| **Failure Reason**         | Unknown user name or bad password     |
| **Logon Type**             | Interactive / Network (as applicable) |
| **Source Network Address** | `127.0.0.1`                           |

**Security Significance:**
Event ID **4625** is a critical indicator of authentication failures in Windows environments. A high volume of this event from a single source can indicate:

* Brute-force attacks
* Password guessing
* Misconfigured services

---

## 4. Detection Logic (SIEM Alert Rule Example)

Below is a conceptual SIEM detection rule that could be used to identify brute-force attempts automatically:

**Alert Name:** Potential Brute Force Attack – SSH

**Detection Condition:**

* Event contains `"Failed password"`
* Same source IP address
* More than **5 failed attempts**
* Within **1 minute**

**Severity Level:** High

**Recommended Response:**

* Generate SOC alert
* Block source IP (temporary)
* Notify system administrator

This type of rule helps detect attacks before a successful compromise occurs.

---

## 5. Artifacts

* **windows_logs.png** – Screenshot of Windows Event Viewer displaying Event ID 4625

---
