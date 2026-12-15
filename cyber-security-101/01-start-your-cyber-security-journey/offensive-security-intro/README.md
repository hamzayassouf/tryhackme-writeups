
# Offensive Security Intro

**Platform:** TryHackMe · **Path:** Cyber Security 101 · **Module:** Start Your Cyber Security Journey · **Difficulty:** Easy

> No flags or answers are published, in line with TryHackMe's rules.

---

## 🎯 Objective

Understand what offensive security is, why organisations simulate attacks against their own systems, and get a first hands-on look at how an attacker discovers hidden parts of a web application, all in a safe and legal lab environment.

## 🧠 Key Concepts

| Concept | Meaning |
|---|---|
| **Offensive Security** | Thinking and acting like an attacker to find weaknesses before real criminals do |
| **Defensive Security** | Protecting systems: monitoring, detecting and responding to attacks |
| **Ethical Hacking** | Attacking a system only with the owner's permission, in order to report and fix the issues found |
| **Directory Enumeration** | Brute-forcing a web server with a wordlist to discover pages that are not linked anywhere |

## 🛠️ Methodology

1. **Recon of the target:** Opened the lab web application (a fictional online bank) and reviewed what a normal user can see.
2. **Enumeration:** Used **Gobuster** in directory mode with a wordlist to discover hidden paths on the web server:
   ```bash
   gobuster -u http://fakebank.thm -w wordlist.txt dir
   ```
3. **Analysis:** Reviewed the results and identified a hidden administrative page that was reachable without any authentication.
4. **Exploitation:** Used that unprotected page to perform an action a normal customer should never be able to perform, which confirmed the impact of the weakness.

## 🔍 Key Findings

- "Hidden" is not the same as "protected". A page that is not linked from the website can still be found within seconds by automated tools.
- Sensitive functions must be protected by **authentication and authorization**, not by obscurity.
- A single overlooked page can lead to direct business impact (here: unauthorised money transfers).

## 🛡️ SOC Relevance

From the defender's side, this attack leaves clear traces:

- **Web server logs** show a burst of requests from one IP address, with many `404 Not Found` responses in a very short time. This is a typical pattern of directory brute-forcing.
- The **User-Agent** header often reveals the tool being used (for example Gobuster).
- A SOC analyst can create a detection rule such as *"more than X 404 responses from one source IP within one minute"* and then check whether any of the requests returned `200 OK` on sensitive paths.

Understanding how attackers work makes it much easier to recognise their activity in logs and alerts.

## 💼 Careers Mentioned

- **Penetration Tester:** tests systems, networks and applications for exploitable vulnerabilities
- **Red Teamer:** simulates a real adversary over a longer engagement to test the organisation's detection and response
- **Security Engineer:** designs and builds security controls based on the findings

## ✅ Skills Gained

`Offensive security mindset` · `Web enumeration` · `Gobuster` · `Linux command line` · `Attack-to-detection thinking`

---

[⬅ Back to index](../../../README.md)
