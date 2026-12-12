# Security Analyst Intro

| | |
|---|---|
| **Platform** | [TryHackMe](https://tryhackme.com/room/securityanalystintroda) |
| **Path** | SOC Level 1 → Blue Team Introduction |
| **Difficulty** | Easy |
| **Focus** | SOC roles, alert triage, IP reputation, escalation, false positives |

> ⚠️ This write-up documents my methodology and lessons learned. It does **not** contain flags or answers, in line with TryHackMe's rules.

---

## 🎯 Objective

Understand how a Security Operations Centre (SOC) is organised, follow a typical shift of an L1 security analyst, and then work a live alert myself: investigate it, escalate it and contain the threat.

---

## 🧩 Key concepts: who does what in a SOC

| Role | Responsibility |
|---|---|
| **Security Analyst** (L1 → L3) | First line of defence: monitors activity, investigates suspicious events and reports them |
| **SOC Engineer** | Does not work alerts; builds and maintains the security tooling that makes alerts useful |
| **SOC Manager** | Runs the team day to day and reports to senior management |
| **Incident Responder** | Brought in only for major incidents |

**The SOC is defensive only.** When attackers are detected, the job is to detect, contain and report — never to "hack back". Attacking the other side is illegal in most jurisdictions, including Germany.

---

## 🕗 A day in the life of an L1 analyst (journal walkthrough)

### 1. Start of shift: handover and threat intel
The shift begins with a handover from the night analyst, followed by a quick review of security news before touching the queue. Three items stood out:

| Item | Severity | Why it matters today |
|---|---|---|
| AD FS zero-day (admin bypass) | Critical | Actively exploited; internet-facing systems must be checked for patches |
| SharePoint zero-day (auth bypass) | Critical | Same campaign; any related alert jumps to the front of the queue |
| QR-code phishing (+146% this quarter) | News | Fake parking-fine / delivery codes; relevant if a user reports a strange scan |

**Takeaway:** threat intelligence directly changes the analyst's priorities for the day.

### 2. Triage: ordering the queue
Five alerts were sorted **by severity**, not by age or by how quick they are to close:

1. Unusual login location — High
2. New device registered — Medium
3. Password changed — Medium
4. Failed VPN login ×3 — Low
5. Antivirus definition update — Low

**Takeaway:** the most important alerts are reviewed first, so a real attack is looked at as early as possible.

### 3. Investigating a suspicious login (true positive)
A login came from Frankfurt, where the company has no office. An IP reputation lookup on the source address returned:

| Indicator | Result |
|---|---|
| IP address | `185.220.101.47` |
| Verdict | Malicious, threat score 92/100 |
| Network | **Tor exit node** |
| Prior community reports | 4 (brute force, port scanning, credential stuffing) |

Because Tor relays traffic through several nodes, **Frankfurt is only where the traffic left the Tor network**, not where the attacker actually is.

The alert was escalated to a colleague with three concrete pieces of evidence: known Tor exit node, very high threat score, and a malicious classification. **Evidence, not a hunch.**

### 4. A failed-login spike (false positive)
Eight failed logins on `APP-SERVER-04` within three minutes looked like brute force. The analyst checked open IT tickets and found the cause: IT had rotated the password of an automation account the day before, and scheduled scripts were still using the old password.

**Takeaway:** an alert is only closed as a false positive once the cause is **verified**, never guessed.

### 5. End of shift: handover notes
The shift ended with a short written summary for the next analyst: what happened, what was done and what the outcome was, so nobody has to guess.

**Shift result:** 12 alerts triaged · 1 real threat found · 1 false alarm ruled out.

---

## 🛠️ Hands-on: working a live alert

In the practical I worked as the analyst, using a simulated SOC dashboard, an IP reputation tool, team chat and a firewall.

### Step 1: Triage the alert queue
The dashboard showed five open alerts:

| Severity | Alert |
|---|---|
| **Critical** | Successful SSH login from the suspicious IP address `221.181.185.159` |
| **Critical** | Unauthorized login attempts from `221.181.185.159` to port 22 |
| Medium | Multiple failed login attempts from the IT Automation service account |
| Low | User logged in to a laptop after 3 failed attempts |
| Low | Logon error: the password of "IT Automation" has expired |

The two critical alerts belong together and tell one story: **repeated login attempts against SSH (port 22), followed by a successful login from the same address.** Failed attempts alone are common noise; failed attempts followed by a success suggest the attacker may have guessed valid credentials, which makes this a likely compromise.

The medium and low alerts around the IT Automation account match the pattern of an expired service-account password, similar to the false positive in the journal, so they were lower priority.

### Step 2: Investigate the IP
I checked `221.181.185.159` in the IP reputation tool (IP Hunter):

| Attribute | Value |
|---|---|
| Verdict | **Malicious**, involved in 4 cyber attacks |
| ISP | China Mobile Communications Corporation |
| Country | China |
| Categories | Port Scan, **C2 Server**, **PlugX** |

The categories raise the severity further: **C2 (command and control)** means the address has been used to remotely control infected machines, and **PlugX** is a well-known remote access trojan (RAT). In real operations, the same check is done with tools such as **AbuseIPDB, VirusTotal and Cisco Talos**.

### Step 3: Escalate to the right person
The team chat offered four contacts: a Security Architect, a Senior Security Analyst, a Python Developer and a Sales Executive. I escalated to **Will Griffin, Senior Security Analyst**, because investigating a confirmed malicious login is analyst work, and a senior analyst is the natural next level above L1. The other roles design systems, write code or sell products; they do not lead incident investigations.

My escalation message stated the facts: a successful SSH login from `221.181.185.159`, which IP Hunter classified as malicious. Will accepted and took the lead on the investigation.

### Step 4: Contain the threat
While the senior analyst investigated, I was authorised to block the address on the firewall. I added `221.181.185.159` to the firewall block list, which stops further connections from it while the investigation continues.

**Containment does not end the incident.** The attacker already logged in once, so the investigation still has to answer what they did on the server and which account was used.

---

## 🛡️ SOC relevance

- **Triage by severity** is the core skill of an L1 analyst: limited time has to go to the alerts that matter most.
- **IP reputation and threat intel** turn a raw alert into evidence. A Tor exit node with prior abuse reports is a strong indicator of malicious intent.
- **Escalation needs evidence.** The L1 analyst collects facts and passes them to the right person; they do not make every decision alone.
- **False positives must be proven.** Correlating an alert with an IT change ticket is a routine and important part of the job.
- **Clear handover notes** keep a 24/7 SOC working as one team across shifts.
- **Correlating alerts** matters: failed logins followed by a successful login from the same IP is a classic sign of a brute-force attack that worked.
- **Escalating to the right role** saves time. Picking the first name in a list is not good enough.

## 📚 Lessons learned

- Security news is part of the daily routine because it changes what to look for that day.
- A login location can be misleading: anonymisation networks such as Tor hide the real origin.
- "Known issue" does not mean "ignore": every alert still has to be checked against a verified cause.
- Containment (blocking an IP) buys time while the deeper investigation continues, but it does not undo a login that already succeeded.
- Threat categories such as C2 and PlugX turn "suspicious" into "urgent".
