# SOC Role in Blue Team

| | |
|---|---|
| **Platform** | [TryHackMe](https://tryhackme.com/room/socroleinblueteam) |
| **Path** | SOC Level 1 → Blue Team Introduction |
| **Focus** | Security hierarchy, Blue Team departments, SOC vs CIRT, internal SOC vs MSSP, SOC career path |

> ⚠️ This write-up documents what I learned and how I approached the room. It does **not** contain flags or challenge answers, in line with TryHackMe's rules.

---

## 🎯 Objective

Understand where the SOC sits inside a company, which other security teams exist around it, and how a career can grow from an L1 analyst position.

---

## 🏛️ 1. The security hierarchy

Security priorities depend on the business. A law firm cares most about the **confidentiality** of legal documents, a factory about the **availability** of its production lines, and a hospital about **patient safety**. That is why every company builds its security team differently.

A typical large company looks like a pyramid:

| Level | Example roles | Focus |
|---|---|---|
| **Executives** | CEO, CFO, company owner | Global business objectives, not technical details |
| **Security leadership** | CTO, CIO, **CISO** (if the role exists) | Lead the company-wide IT or security programme |
| **Security managers** | SOC Manager, Red Team Lead | Manage one team or department |
| **Technical staff** | SOC Analyst, SOC Engineer, GRC Specialist, Penetration Tester | Hands-on work such as log analysis |

Executives focus on the business, so they hire a **Chief Information Security Officer (CISO)**, or a similar role, who understands the business needs and designs the security departments.

### Security teams by company size

| Company size | Who handles security |
|---|---|
| Very small | The IT department |
| Small to medium | One generic "Information Security" team |
| Large | A CISO overseeing several specialised teams |

In large companies, three teams usually report up to the CISO:

| Team | Role |
|---|---|
| 🔴 **Red Team** | Offensive security: penetration testers and ethical hackers who look for weaknesses before real attackers do |
| 📋 **GRC Team** | Governance, Risk & Compliance: writes security policies and ensures compliance with regulations such as **PCI DSS** |
| 🔵 **Blue Team** | Defensive security: SOC analysts, engineers and incident responders |

---

## 🔵 2. Inside the Blue Team

The Blue Team continuously monitors for attacks and responds to them quickly. Depending on the company, it can have anywhere from about 3 to 50 members.

### Security Operations Centre (SOC): the first line of defence

The SOC is the central hub of a company's defence and handles most attacks. It usually operates **24/7**.

| Role | Responsibility |
|---|---|
| **L1 Analyst** | Triages alerts and passes complex cases to L2 |
| **L2 Analyst** | Investigates more advanced attacks |
| **Engineer** | Configures and maintains security tools such as **EDR** and **SIEM** |
| **Manager** | Manages the whole SOC team |

Typical SOC tasks: investigating alerts, collecting and monitoring logs, creating detection rules, working with the IT team and writing summary reports.

### Cyber Incident Response Team (CIRT / CSIRT / CERT): the firefighters

When an incident goes beyond the SOC's capacity or gets out of control, the CIRT is called in.

| | SOC | CIRT |
|---|---|---|
| **When** | Always on, usually 24/7 | Called on demand |
| **Scope** | Most alerts and attacks | Critical incidents and major breaches |
| **Work** | Triage, investigation, monitoring | Deep forensics, finding hidden threats, recovering breached systems |
| **Tool dependency** | Relies on SIEM, EDR and similar tools | Must be able to work **without** those tools, which may themselves be compromised |

Real-world examples: **JPCERT** (Japan's national CERT), **Mandiant** (private global incident response) and **AWS CIRT** (incident response for AWS customers).

### Specialised defensive roles

Large companies, tech startups and government agencies also need narrow, highly specialised roles. These usually require several years of experience in a broader field such as SOC or IT first:

- **Digital Forensics Analyst**: finds hidden threats on disk and in memory
- **Threat Intelligence Analyst**: gathers data about emerging threat groups
- **AppSec Engineer**: keeps the software development lifecycle secure
- **AI Researcher**: studies AI-related threats and defences

---

## 🪜 3. Growing a SOC career

### Getting started
1. Build core SOC skills and practise them; red teaming or general IT skills help too.
2. Be proactive: solve CTFs, follow security news and consider the **SAL1** certification.
3. Prepare for interviews, understand the difference between an internal SOC and an MSSP, and apply.
4. After gaining experience in a junior role, prepare for more senior positions.

### Internal SOC vs MSSP

A **Managed Security Services Provider (MSSP)** delivers outsourced security services, most commonly SOC, to other companies.

| | Internal SOC | MSSP |
|---|---|---|
| **Example** | Protecting one bank's systems | Protecting dozens of customers across Europe |
| **Pace** | Usually calmer shifts | Shifts start with a queue of urgent alerts |
| **Tools** | Few tools, known in depth | Many different tools and platforms |
| **Incident exposure** | A few major incidents per year | Attacks and breaches every week |

An MSSP is higher pressure, but the volume of real incidents makes it a fast way to build experience.

### Next steps after L1

The natural next step is **SOC L2 Analyst**, but the path is flexible: towards **SOC engineering**, **incident response (CIRT)** or management, up to the **CISO** role.

### Four habits of a good SOC analyst
- **Learn from every alert:** understand why a rule fired and use it to sharpen detection skills.
- **Think like an attacker:** ask *why* an attacker would do something before analysing *how*.
- **Verify everything:** never assume; validate alerts and suspicious behaviour in the logs.
- **Get involved in incidents:** real attacks teach lessons no lab can.

---

## 🧩 4. Final challenge: assigning incidents as a CISO

In the final task, I played the CISO of a multinational company facing **seven simultaneous incidents**, and had to assign each one to the right team member.

The incidents covered the whole range of this room: a SIEM alert to triage, a phishing malware case needing deep analysis, a ransomware outbreak, a PCI DSS audit, a vulnerability test of a web application, a SIEM outage and an active threat group targeting the company.

**My approach:** for each incident I identified the **type of work** required (triage, deep investigation, emergency response, compliance, offensive testing, tool maintenance or threat research) and matched it to the role whose responsibility that is, using the hierarchy and team descriptions above. Each role was used exactly once.

---

## 🛡️ SOC relevance

- Knowing **who does what** is essential for escalation: an L1 analyst must send each case to the right person quickly.
- Understanding the line between **SOC and CIRT** tells an analyst when an incident is too big to handle alone.
- **Compliance requirements** such as PCI DSS shape what the SOC must monitor and how long logs are kept.
- Tool health is a security issue: an **unavailable SIEM** means the SOC is blind, so engineering work is as important as analysis.

## 📚 Lessons learned

- Security structure follows business priorities, so no two companies organise security the same way.
- The CISO connects business goals and security teams.
- The SOC handles volume; the CIRT handles depth and crisis.
- An MSSP can be a fast-track start to a SOC career thanks to the volume of real incidents.
- An L1 role is a starting point with several possible directions, not a dead end.
