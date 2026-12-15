# Defensive Security Intro

**Platform:** TryHackMe · **Path:** Cyber Security 101 · **Module:** Start Your Cyber Security Journey · **Difficulty:** Easy

> No flags or answers are published, in line with TryHackMe's rules.

---

## 🎯 Objective

Understand what defensive security (Blue Team) is, get to know its main areas, and work through a first hands-on alert investigation in a simulated SIEM: from the alert, to checking the source IP, to escalation and containment.

## 🧠 Key Concepts

| Concept | Meaning |
|---|---|
| **Defensive Security** | Preventing intrusions and detecting and responding to them when they happen |
| **Blue Team** | The team responsible for protecting the organisation's systems and data |
| **SOC** | Security Operations Center: a team that monitors networks and systems to detect malicious activity |
| **SIEM** | A system that collects logs from many sources and raises alerts on suspicious patterns |
| **Threat Intelligence** | Collecting information about attackers and their methods to defend better |
| **DFIR** | Digital Forensics and Incident Response |
| **Malware Analysis** | Understanding what a malicious program does, statically (without running it) or dynamically (in a controlled environment) |

## 🧱 Core Defensive Tasks

- User cyber security awareness training
- Knowing and documenting the assets that need protection
- Keeping systems updated and patched
- Preventive controls such as firewalls and IPS
- Logging and monitoring to detect attacks early

## 🛠️ Methodology (Practical Task)

1. **Alert review:** Opened the simulated SIEM dashboard and reviewed the list of alerts.
2. **Triage:** Identified the alert that pointed to suspicious activity from an external IP address.
3. **Enrichment:** Checked the IP address against an IP reputation service to see whether it was known to be malicious.
4. **Escalation:** After confirming the IP was malicious, escalated the incident to the responsible SOC team lead.
5. **Containment:** Blocked the malicious IP address once the escalation was approved.

## 🔍 Key Findings

- An alert on its own is not proof of an attack. It needs **context** (IP reputation, asset, time, user) before a decision is made.
- A Level 1 analyst does not handle everything alone: knowing **when and to whom to escalate** is part of the job.
- Defensive security combines **prevention** (patching, firewalls, awareness) with **detection and response** (monitoring, SOC, incident response).

## 🛡️ SOC Relevance

The practical task is a small version of what a SOC analyst does every shift:

**Alert → Triage → Enrichment → Decision → Escalation → Containment**

The same flow applies to real tools such as Splunk, Elastic or Microsoft Sentinel. Being fast and consistent in these steps is the core skill of an L1 analyst.

## ✅ Skills Gained

`Blue Team fundamentals` · `SIEM basics` · `Alert triage` · `IP reputation checks` · `Escalation` · `Incident containment`

---

[⬅ Back to index](../../../README.md)
