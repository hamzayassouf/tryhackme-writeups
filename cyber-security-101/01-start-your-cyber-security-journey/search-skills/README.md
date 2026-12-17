# Search Skills

**Platform:** [TryHackMe](https://tryhackme.com/room/searchskillscS) · **Path:** Cyber Security 101 · **Module:** Start Your Cyber Security Journey

> No flags or answers are published, in line with TryHackMe's rules.

---

## 🎯 Objective

Learn which online resources security professionals use to gather information, both for offensive and defensive work, and practise using each one in a simulated environment. The key idea of the room: **knowing where to search is just as important as knowing what to search for.**

## 🧠 Key Concepts

| Concept | Meaning |
|---|---|
| **Shodan** | A search engine for internet-connected devices rather than web pages |
| **VirusTotal** | A service that checks files, URLs, domains and file hashes against 70+ antivirus engines and scanners |
| **CVE** | Common Vulnerabilities and Exposures: a unique ID for every confirmed vulnerability (`CVE-YEAR-NUMBER`) |
| **CVSS** | Common Vulnerability Scoring System: a 0–10 score that rates how severe a vulnerability is |
| **PoC** | Proof of Concept: a script that demonstrates a vulnerability is real |
| **Man pages** | Built-in Linux documentation for commands, opened with `man <command>` |
| **File hash** | A unique fingerprint of a file's content; changing a single byte changes the hash |

---

## 🔍 1. Shodan: what the internet can see

Shodan continuously scans the internet and records what is running on every publicly reachable device: servers, routers, industrial control systems, cameras and more.

Searching for a software version (for example, a specific Apache release) returns every server that advertises that version in its HTTP headers, broken down by country, organisation and port. Combined with a known CVE for that version, this shows how widely exposed a vulnerability is.

**Useful filters:**

| Filter | Purpose | Example |
|---|---|---|
| `country` | Limit results to a country code | `country:IE` |
| `port` | Limit results to a port or range | `port:22` |
| `org` | Limit results to an organisation or ASN | `AS7224` (Amazon Web Services) |
| `hostname` | Match a hostname or domain | `hostname:fakebank.thm` |

Filters can be combined, e.g. `apache country:DE port:443`.

**Practical:** in the TryScanMe simulation I searched for Apache servers and used the details of a result to link an IP address to its domain.

## 🧪 2. VirusTotal: a second (and seventieth) opinion

VirusTotal collects verdicts from over 70 antivirus engines and website scanners in one place. It accepts a file, a URL, a domain or a file hash.

- It gives a **general consensus**, not a final verdict: brand-new malware may not be detected yet, and a single engine may raise a false positive.
- Files uploaded to VirusTotal can become available to other researchers. **Sensitive company files should not be uploaded**; checking the **hash** is the safer option.

**Practical:** in the TryDetectMe simulation I looked up a suspicious file named like a payment invoice but ending in `.exe`, and counted how many security vendors flagged it as malicious. The file name alone is a classic phishing red flag: a real invoice is a document, not an executable.

## 📖 3. Vulnerability databases: CVE and CVSS

Every confirmed vulnerability gets a CVE ID, which acts as a shared reference between vendors, researchers, tools and documentation. High-impact vulnerabilities may also get a name, such as **Heartbleed** or **Log4Shell**.

CVSS turns a vulnerability's characteristics (impact, exploit complexity, likelihood of exploitation) into a score, and the score into a rating:

| Score | Rating |
|---|---|
| 0.0 | None |
| 0.1 – 3.9 | Low |
| 4.0 – 6.9 | Medium |
| 7.0 – 8.9 | High |
| 9.0 – 10.0 | Critical |

Organisations fix the highest-rated issues first, the same prioritisation logic as alert triage in a SOC. Sites such as **ExploitDB** pair vulnerability details with PoC code.

**Practical:** I looked up a fictional CVE in TryHackMe's vulnerability database and read its CVSS rating.

## 📚 4. Technical documentation and man pages

Official documentation is more reliable and up to date than third-party tutorials, and should be the **first stop, not the last**, when a tool behaves unexpectedly.

On Linux, `man <command>` opens the manual for a command. Every man page follows the same structure:

| Section | Contents |
|---|---|
| **NAME** | The command and a one-line description |
| **SYNOPSIS** | The syntax; options in `[ ]` are optional |
| **DESCRIPTION** | Detailed explanation |
| **OPTIONS** | Each option explained |
| **EXAMPLES** | Ready-to-use examples, usually at the end |

Navigation: `Space` for the next page, `/word` to search, `q` to quit.

**Practical:** I searched the simulated man pages for `nc` (netcat), a tool for opening and listening on arbitrary TCP and UDP connections, and found the example for connecting to a host on a given port by reading the SYNOPSIS and EXAMPLES sections.

## 🐙 5. GitHub as a threat intelligence source

Researchers often publish PoC code, scanners and technical analyses on GitHub, frequently faster than official channels. Searching for a CVE ID on GitHub quickly reveals related repositories.

**But not every PoC can be trusted.** Some are incomplete, some are deliberately broken, and some are **malicious themselves**, built to compromise the researchers who run them. Before running any PoC:

- Read and understand the code first
- Run it only in an isolated virtual machine, never on a personal or work machine
- Check the author's history, the account age and the repository's reputation
- Watch for hidden downloads, encoded commands or bundled binaries

**Practical:** I reviewed a repository for a fictional CVE and used its README to identify the script that demonstrates the vulnerability.

---

## 🛡️ SOC Relevance

- **IP, file and URL reputation checks** (VirusTotal and similar tools) are part of almost every alert investigation.
- **Shodan** shows the organisation's attack surface from the outside: what an attacker can see before the first attack.
- **CVE and CVSS** let the SOC judge how urgent a new vulnerability is for the systems it protects.
- **Documentation and man pages** help an analyst understand an unfamiliar command found in logs, such as a suspicious `nc` connection.
- **GitHub PoCs** help defenders understand new attacks and write detections, as long as they are handled safely.

## 📚 Lessons Learned

- Knowing *where* to look saves as much time as knowing *what* to look for.
- No single source is the truth: combine several and verify.
- Never upload sensitive files to public scanning services; use the hash.
- A CVE ID is a shared language between everyone in security.
- Official documentation first, tutorials second.
- Treat every downloaded PoC as potentially hostile until proven otherwise.
