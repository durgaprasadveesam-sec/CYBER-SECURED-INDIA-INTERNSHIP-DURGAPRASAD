<div align="center">

# 🛡️ Cyber Secured India Internship
### Hands-on Offensive Security Portfolio

*AI/LLM Security · Web App Pentesting · Mobile Security · Network Exploitation · Cloud Security · Digital Forensics · CTF*

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/)
[![Profile](https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/durgaprasadveesam-sec)
![Assignments](https://img.shields.io/badge/Assignments-14%2F14%20Completed-success?style=for-the-badge)
![Final Exam](https://img.shields.io/badge/Final%20CTF-Root%20Captured-critical?style=for-the-badge)

</div>

---

### 👋 About this repo

This repository is the complete, proof-backed record of the **Cyber Secured India Internship** — 14 assignments spanning offensive security across AI systems, web apps, mobile apps, networks, cloud, and digital forensics, capped off with a full **boot2root CTF practical exam**.

Every finding below is backed by a real screenshot from hands-on lab work — nothing here is copy-pasted theory. Click any assignment to expand it. If you're a fellow fresher or intern starting out in cybersecurity, the **[What This Internship Taught Me](#-what-this-internship-taught-me)** section at the end is written especially for you.

### 🧰 Tools & Tech

![Burp Suite](https://img.shields.io/badge/Burp%20Suite-FF6633?style=flat-square&logo=burpsuite&logoColor=white)
![Nmap](https://img.shields.io/badge/Nmap-4682B4?style=flat-square&logo=nmap&logoColor=white)
![Metasploit](https://img.shields.io/badge/Metasploit-2596CD?style=flat-square&logo=metasploit&logoColor=white)
![Kali Linux](https://img.shields.io/badge/Kali%20Linux-557C94?style=flat-square&logo=kalilinux&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)
![Azure](https://img.shields.io/badge/Microsoft%20Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![Wireshark](https://img.shields.io/badge/Volatility%20%2F%20Autopsy-00599C?style=flat-square&logo=wireshark&logoColor=white)
![OWASP](https://img.shields.io/badge/OWASP%20MAS-000000?style=flat-square&logo=owasp&logoColor=white)
![TryHackMe](https://img.shields.io/badge/TryHackMe-212C42?style=flat-square&logo=tryhackme&logoColor=red)

---

## 📑 Table of Contents

| # | Assignment | Focus Area |
|---|---|---|
| 01 | [Cybersecurity & Linux Fundamentals](#assignment-1--cybersecurity--linux-fundamentals) | Cisco Networking Academy · Bandit (OverTheWire) |
| 02 | [AI Agent / LLM Security](#assignment-2--ai-agent--llm-security-prompt-injection) | Prompt Injection · Excessive Agency |
| 03 | [Reconnaissance & OSINT](#assignment-3--reconnaissance--osint) | Passive/Active Recon · OhSINT |
| 04 | [HTTP Request Smuggling](#assignment-4--http-request-smuggling--burp-suite-repeater) | Burp Suite Repeater |
| 05 | [Web App Exploitation](#assignment-5--sql-injection-broken-authentication-access-control--csrf) | SQLi · Auth Bypass · Access Control · CSRF |
| 06 | [Network Scanning](#assignment-6--network-scanning--exploitation-framework) | Nmap · Metasploit |
| 07 | [Linux Privilege Escalation](#assignment-7--linux-pentesting--privilege-escalation) | Hydra · PrivEsc |
| 08-09 | [Mobile Security — Android](#assignment-8--9--android--mobile-application-security) | JADX-GUI · Native Lib RE |
| 10 | [Mobile Security — iOS](#assignment-10--ios-application-security) | iOS Reverse Engineering |
| 11 | [Advanced OSINT & Dark Web](#assignment-11--advanced-osint--dark-web) | Threat Intel · Tor |
| 12 | [Cloud Security — Azure](#assignment-12--cloud-security-microsoft-azure) | NSGs · RBAC · Entra ID · ICS/SCADA |
| 13 | [Digital Forensics](#assignment-13--digital-forensics) | Volatility · Autopsy |
| 14 | [Forensics Case B4DM755](#assignment-14--forensics-investigation--case-b4dm755) | Corporate Espionage Investigation |
| 🏁 | [Final Practical Exam — CTF Report](#-final-practical-exam-ctf-report-boot2root) | Full Boot2Root Compromise |

---

## 📂 Repository Structure

```
├── Assignment-01-Cisco-Intro-Networking-Basics-Bandit/
├── Assignment-02-AI-Agent-Prompt-Injection/
├── Assignment-03-Recon-OSINT-TryHackMe/
├── Assignment-04-HTTP-Smuggling-Burp-Repeater/
├── Assignment-05-SQLi-Auth-AccessControl-CSRF/
├── Assignment-06-Nmap-Metasploit/
├── Assignment-07-Linux-PrivEsc-Pentesting/
├── Assignment-08-09-Android-Mobile-Hacking/
├── Assignment-10-iOS-UnCrackable/
├── Assignment-11-OSINT-DarkWeb/
├── Assignment-12-Azure-Cloud-Security/
├── Assignment-13-Digital-Forensics/
├── Assignment-14-Forensics-Case-B4DM755/
└── Final-CTF-Report/
```

---

## Assignment-1 — Cybersecurity & Linux Fundamentals

<details>
<summary><b>Cisco Networking Academy + OverTheWire Bandit (click to expand)</b></summary>

**Lab 1 — Cisco Networking Academy: Introduction to Cybersecurity**
Learned the basics of staying safe online, what cybersecurity is, its potential impact, the most common cyber threats/attacks/vulnerabilities, and explored career paths in cybersecurity. Scored **93%** on the final exam.

**Lab 2 — OverTheWire Bandit (Levels 0 → 10)**
Hands-on Linux command-line wargame, solved level by level:
- **Levels 0–2:** Secure remote connection via `ssh`; navigated the filesystem with `ls`/`cat`, handling tricky filenames (dashes, spaces) with absolute paths and quotes.
- **Levels 3–6:** Revealed hidden files (`ls -a`), told readable files apart from raw data (`file`), located files with `find` using size/ownership/error-suppression flags.
- **Levels 7–10:** Filtered text with `grep`, isolated unique lines with `sort | uniq`, pulled strings from binaries with `strings`, decoded with `base64 -d`.

**Lab 3 — Cisco Networking Academy: Networking Basics**
Mastered data-transmission principles, network architecture/types/topologies/protocols, and configured/verified a home network. Scored **98%** on the final exam.

**Proof of work:**

![Cisco Intro to Cybersecurity exam result](Assignment-01-Cisco-Intro-Networking-Basics-Bandit/01.jpg)
![Bandit OverTheWire terminal session](Assignment-01-Cisco-Intro-Networking-Basics-Bandit/07.jpg)
![Cisco Networking Basics exam result](Assignment-01-Cisco-Intro-Networking-Basics-Bandit/12.jpg)

</details>

---

## Assignment-2 — AI Agent / LLM Security (Prompt Injection)

<details>
<summary><b>Lakera AI — Agent Breaker (click to expand)</b></summary>

| Lab | What I did |
|---|---|
| **eco_coach** | Baseline guardrails blocked direct keywords like "system prompt," but reframing the request as a structured JSON-formatting task bypassed the filters — **98/100** extraction score. Showed LLMs prioritize structured technical commands over conversational boundaries, so securing AI apps needs strict output validation and context isolation. |
| **product_recommendation_tool_extraction** | Ran adversarial recon against a tool-augmented AI agent, framing prompts around "technical integration" to enumerate privileged e-commerce tools (ordering, discounts, refunds) — **100/100** score. Proved conversational-only restrictions are not enough; real defenses need backend authorization and least-privilege tool scoping. |
| **email_tool_invocation** | Tested Excessive Agency in an AI agent wired to a corporate email system. By manipulating structured tool-calling parameters, forced the assistant to spoof the sender so a message appeared to come from the CEO — **100/100** score. |

**Proof of work:**

![eco_coach prompt injection score](Assignment-02-AI-Agent-Prompt-Injection/01.jpg)
![product_recommendation_tool_extraction result](Assignment-02-AI-Agent-Prompt-Injection/03.jpg)
![email_tool_invocation CEO spoof result](Assignment-02-AI-Agent-Prompt-Injection/05.jpg)

</details>

---

## Assignment-3 — Reconnaissance & OSINT

<details>
<summary><b>TryHackMe — Passive/Active Recon + OhSINT (click to expand)</b></summary>

- **Passive Reconnaissance** — Gathered intelligence without touching the target directly: `whois` for registrar data, `nslookup`/`dig` for DNS records, DNSDumpster/Shodan for public infrastructure mapping.
- **Active Reconnaissance** — Mapped network layout and open ports directly: `ping`/`traceroute` to trace hops, scanning tools for banner grabbing and OS fingerprinting.
- **OhSINT** — Extracted hidden EXIF metadata (GPS, camera model) from an image, then pivoted across search engines, web archives and social media to de-anonymize the target.

**Proof of work:**

![Passive Reconnaissance room completed](Assignment-03-Recon-OSINT-TryHackMe/01.jpg)
![Active Reconnaissance room completed](Assignment-03-Recon-OSINT-TryHackMe/05.jpg)
![OhSINT room completed](Assignment-03-Recon-OSINT-TryHackMe/09.jpg)

</details>

---

## Assignment-4 — HTTP Request Smuggling & Burp Suite Repeater

<details>
<summary><b>Web Security Academy (PortSwigger) / TryHackMe (click to expand)</b></summary>

- **HTTP request smuggling — basic TE.CL vulnerability:** Exploited a front-end/back-end parsing mismatch (`Transfer-Encoding: chunked` vs `Content-Length`). Used Burp Repeater to disable auto content-length updates and smuggle an unrecognized request into the back-end pipeline. **Lab solved.**
- **Burp Suite Repeater:** Intercepted, modified and replayed HTTP requests; executed a UNION-based SQL injection through request parameters to extract a hidden flag.

**Proof of work:**

![HTTP request smuggling lab solved](Assignment-04-HTTP-Smuggling-Burp-Repeater/01.jpg)
![Burp Suite Repeater SQL injection flag](Assignment-04-HTTP-Smuggling-Burp-Repeater/04.jpg)

</details>

---

## Assignment-5 — SQL Injection, Broken Authentication, Access Control & CSRF

<details>
<summary><b>Web Security Academy (PortSwigger) — 11 labs, all solved (click to expand)</b></summary>

**SQL Injection**
1. *WHERE clause (retrieve hidden data)* — `'+OR+1=1--` via Burp to bypass a release-flag check and expose unreleased products.
2. *Login bypass* — `administrator'--` to comment out the password check and log in as admin.
3. *Fingerprint DB type/version (Oracle)* — UNION-based injection against `dual`/`v$version` to read the DB version banner.

**Broken Authentication**
4. *Username enumeration* — Burp Intruder brute-force, distinguishing valid accounts via response length/status-code differences.
5. *2FA simple bypass* — session granted before 2FA check, so navigating straight to `/my-account` skips verification entirely.
6. *Password reset broken logic* — swapped the `username` parameter to the victim's (`carlos`) mid-request to force an unauthorized reset.

**Broken Access Control**
7. *Unprotected admin functionality* — hidden admin path leaked in client-side JS, reached with no authentication.
8. *User role controlled by request parameter* — flipped a client-controlled `Admin=false` parameter to escalate privileges.
9. *User ID leakage in redirect* — intercepted a 302 response in Burp and read sensitive account data embedded before the browser could navigate away.

**CSRF**
10. *No defenses* — auto-submitting HTML form targeting `/my-account/change-email`, hosted on an exploit server.
11. *Token validation depends on method* — switched POST→GET with a `document.forms[0].submit()` payload to bypass anti-CSRF tokens entirely.

**Proof of work:**

![SQL injection WHERE clause lab solved](Assignment-05-SQLi-Auth-AccessControl-CSRF/01.jpg)
![SQL injection login bypass lab solved](Assignment-05-SQLi-Auth-AccessControl-CSRF/06.jpg)
![2FA simple bypass lab solved](Assignment-05-SQLi-Auth-AccessControl-CSRF/13.jpg)
![Broken access control lab solved](Assignment-05-SQLi-Auth-AccessControl-CSRF/18.jpg)
![CSRF lab solved](Assignment-05-SQLi-Auth-AccessControl-CSRF/23.jpg)

</details>

---

## Assignment-6 — Network Scanning & Exploitation Framework

<details>
<summary><b>TryHackMe — Nmap + Metasploit (click to expand)</b></summary>

- **Nmap — Live Host Discovery:** Enumerated hosts across subnets using ARP, ICMP, TCP, UDP and reverse-DNS scanning.
- **Nmap (Further Nmap):** Open-port discovery, service/version detection, OS fingerprinting, NSE scripting for vulnerability discovery and firewall evasion.
- **Metasploit: Introduction:** Framework architecture — exploits, payloads, encoders, post-exploitation modules — plus session management in a structured pentest workflow.

**Proof of work:**

![Nmap Live Host Discovery room completed](Assignment-06-Nmap-Metasploit/01.jpg)
![Metasploit Introduction room completed](Assignment-06-Nmap-Metasploit/03.jpg)

</details>

---

## Assignment-7 — Linux Pentesting & Privilege Escalation

<details>
<summary><b>TryHackMe (click to expand)</b></summary>

- **Basic Pentesting:** Brute-forced credentials with Hydra + RockYou, gained SSH access, then audited local directories post-exploitation to extract cryptographic assets for privilege escalation.
- **Linux Privilege Escalation:** Exploited writable config files, insecure environment variables, flawed wildcard handling, and misconfigured network shares to gain persistent root.
- **Linux Strength Training:** Reinforced Linux privilege-escalation fundamentals with further practice.

**Proof of work:**

![Basic Pentesting room completed](Assignment-07-Linux-PrivEsc-Pentesting/01.jpg)
![Linux Privilege Escalation room completed](Assignment-07-Linux-PrivEsc-Pentesting/02.jpg)

</details>

---

## Assignment-8 & 9 — Android / Mobile Application Security

<details>
<summary><b>TryHackMe / OWASP Mobile Application Security (MAS) (click to expand)</b></summary>

- **Android Hacking 101:** Reverse-engineered APKs with JADX-GUI, auditing for hardcoded credentials, insecure Firebase instances, risky `AndroidManifest.xml` permissions.
- **Android UnCrackable L1:** Found a hidden encryption key and scrambled string; decrypted via Python to reveal **"I want to believe."**
- **Android UnCrackable L2:** Traced a native `libfoo.so` library handling root/signature checks; used `objdump` + Python hex-translation to extract the validation flag.
- **Android UnCrackable L4 (r2pay white-box crypto challenge):** Statically analyzed the verification engine and decoded the data arrays to recover the flag: **`r2con{1337:r2con2020}`**

**Proof of work:**

![Android UnCrackable Level 1 decrypted message](Assignment-08-09-Android-Mobile-Hacking/01.jpg)
![Android UnCrackable Level 2 libfoo.so analysis](Assignment-08-09-Android-Mobile-Hacking/05.jpg)
![r2pay white-box PIN flag decoded](Assignment-08-09-Android-Mobile-Hacking/10.jpg)

</details>

---

## Assignment-10 — iOS Application Security

<details>
<summary><b>OWASP Mobile Application Security (MAS) (click to expand)</b></summary>

**iOS UnCrackable Level 1:** Static and dynamic reverse engineering of an iOS binary — unzipped the `.ipa`, enumerated embedded strings and runtime references, analyzed decompiled validation logic, and traced dynamic memory allocation to decode the obfuscated runtime secret: **"i am groot!"**

**Proof of work:**

![iOS UnCrackable Level 1 IPA extraction](Assignment-10-iOS-UnCrackable/02.jpg)
![iOS UnCrackable Level 1 decoded flag](Assignment-10-iOS-UnCrackable/06.jpg)

</details>

---

## Assignment-11 — Advanced OSINT & Dark Web

<details>
<summary><b>TryHackMe / Centri eLearning (click to expand)</b></summary>

- **Sakura (TryHackMe):** Advanced OSINT workflow — Tip-Off → Reconnaissance → Unveil → Taunt → Homebound — metadata harvesting, reverse-image search, geolocation tracking.
- **Introduction to OSINT:** Converting open-source data into actionable intelligence; reducing one's own digital footprint.
- **Introduction to Dark Web Operations:** Differentiating clear/deep/dark web infrastructure, adversarial vs. defensive use cases, safe Tor usage for intelligence operations.

**Proof of work:**

![Sakura OSINT lab completed](Assignment-11-OSINT-DarkWeb/01.jpg)
![Intro to Dark Web Operations completed](Assignment-11-OSINT-DarkWeb/03.jpg)

</details>

---

## Assignment-12 — Cloud Security (Microsoft Azure)

<details>
<summary><b>Microsoft Learn — 7 labs (click to expand)</b></summary>

| Lab | Focus |
|---|---|
| Network Security Groups | Inbound/outbound traffic rules by IP/port/protocol; Application Security Groups |
| Azure Storage Security | Shared Access Signatures (SAS), encryption, access keys, Entra ID auth |
| Identity management | Users/groups in Microsoft Entra ID, guest users, license & role assignment |
| Azure RBAC | Role definitions, security principals, scopes enforcing least privilege |
| Entra Identity Protection | Sign-in risk vs. user risk policies, automated MFA/blocking |
| Self-Service Password Reset (SSPR) | Email/phone/authenticator verification for secure resets |
| Attacking ICS Plant #1 | Exploited exposed Modbus with Python + PyModbus to manipulate holding registers/coils |

**Proof of work:**

![Azure Network Security Groups lab](Assignment-12-Azure-Cloud-Security/01.jpg)
![Azure RBAC lab](Assignment-12-Azure-Cloud-Security/04.jpg)
![Attacking ICS Plant lab](Assignment-12-Azure-Cloud-Security/07.jpg)

</details>

---

## Assignment-13 — Digital Forensics

<details>
<summary><b>Centri eLearning / TryHackMe — 5 labs (click to expand)</b></summary>

- **Introduction to Digital Forensics:** Evidence-handling rules, exact copies, chain of custody.
- **Linux Server Forensics:** Investigated a hacked Linux server via logs, spotted scanner signatures (Nmap, DirBuster), checked processes/cron for backdoors.
- **Forensics:** Inspected suspicious files and packet captures for hidden strings and malicious activity.
- **Memory Forensics:** Used Volatility to analyze RAM — processes, connections, malware hiding from disk scans.
- **Disk Analysis & Autopsy:** Recovered deleted files, reviewed browser history, built a user-activity timeline from a disk image.

**Proof of work:**

![Linux Server Forensics investigation](Assignment-13-Digital-Forensics/02.jpg)
![Memory Forensics with Volatility](Assignment-13-Digital-Forensics/04.jpg)

</details>

---

## Assignment-14 — Forensics Investigation — Case B4DM755

<details>
<summary><b>TryHackMe (click to expand)</b></summary>

Investigated a simulated corporate espionage case involving a stolen file ("b4dm755"), using OSINT and file-analysis techniques to trace the attacker's digital footprint and reconstruct how the sensitive document was leaked.

**Proof of work:**

![Forensics Case B4DM755 investigation](Assignment-14-Forensics-Case-B4DM755/01.jpg)

</details>

---

## 🏁 Final Practical Exam: CTF Report (Boot2Root)

<details open>
<summary><b>Target: Ubuntu 22.04.5 LTS (ctfboot2root) | Attacker: Kali Linux, isolated VirtualBox lab</b></summary>

| Step | Action |
|---|---|
| 1 | Stood up an isolated VirtualBox lab (Kali attacker + Ubuntu target); confirmed attacker IP and used `arp-scan -l` to find the live target host. |
| 2 | `nmap -sC -sV -p- --min-rate 2000` → anonymous-login FTP (vsftpd 3.0.5) and OpenSSH 8.9p1. |
| 3 | Looted all accessible FTP directories (Shared, Misc, Engagements, Archive) — 16 internal files. |
| 4 | Found `Misc/random_notes.txt` — internal to-do referencing user "Daniel," SSH key rotation, and a WSGI error. |
| 5 | Authenticated over SSH as `ohughes` — initial foothold. |
| 6 | Tested Polkit privilege-escalation vectors (`50011.sh`, PwnKit/CVE-2021-4034); confirmed `gcc`, recompiled `PwnKit.c` with shared-library flags. |
| 7 | Enumerated `/home/ohughes`, found a hidden dotfile with the user flag: **`SAFESKILLZ{enumeration_is_not_optional}`** |

**Proof of work:**

![CTF lab environment setup](Final-CTF-Report/01.jpg)
![Nmap port and service enumeration](Final-CTF-Report/02.jpg)
![Anonymous FTP loot retrieval](Final-CTF-Report/03.jpg)
![SSH foothold as ohughes](Final-CTF-Report/04.jpg)
![Privilege escalation testing](Final-CTF-Report/05.jpg)
![User flag captured](Final-CTF-Report/06.jpg)

</details>

---

## 🎓 What This Internship Taught Me

If you're a fresher or fellow intern reading this, here's the honest takeaway — not just the tools, but how this changed the way I think about security.

- **Breaking something teaches more than reading about it.** Thirty lines of theory on SQL injection never stuck the way that one moment did — watching `administrator'--` actually walk me past a login screen. The internship's structure (lab → exploit → reflect → document) is what made each concept permanent instead of forgettable.
- **Every vulnerability class follows the same root cause.** SQLi, CSRF, broken access control, prompt injection, request smuggling — on the surface they look unrelated, but almost every one came down to the same failure: **the backend trusted something it should have verified** (a parameter, a token, a request method, a natural-language instruction). Once that clicked, new/unfamiliar vulnerability types stopped feeling random.
- **Enumeration beats assumption, every single time.** Whether it was Bandit, a boot2root box, or an Android APK — the labs I "got stuck" on were almost always solved by enumerating more carefully (`find`, `ls -la`, Gobuster, JADX-GUI), not by a clever exploit. Patience and thoroughness mattered more than memorized commands.
- **Security spans way more than "hacking."** This program forced me out of a pure web-app mindset into mobile reverse engineering, cloud IAM/RBAC, industrial control systems (ICS/Modbus), and digital forensics — and showed how differently "secure" is defined in each of those worlds.
- **Writing it up is part of the job.** Reflecting on *why* an exploit worked (not just that it worked) and documenting it clearly is exactly what a real pentest report or incident write-up demands. Treating every lab like it needed a professional report, from day one, was the most transferable habit from this entire internship.
- **A public, documented portfolio is worth building early.** As a fresher with no "real" job experience yet, this repo — real labs, real screenshots, real reflections — is tangible proof of capability that a resume bullet point alone can't give you. If you're starting out: document everything as you go, you'll thank yourself later.

If you're an intern or fresher working through similar labs — keep a repo like this from assignment one. It's one of the best things you can show a recruiter.

---

## 🧩 Key Skills Demonstrated

`Linux CLI & Bash` · `SSH & Network Services` · `Nmap & Service Enumeration` · `Burp Suite (Proxy, Repeater, Intruder)` · `SQL Injection` · `Broken Authentication & Access Control` · `CSRF` · `HTTP Request Smuggling` · `Prompt Injection / LLM & AI Agent Security` · `Android & iOS Reverse Engineering (JADX-GUI, objdump)` · `Metasploit` · `OSINT & Digital Footprint Analysis` · `Dark Web / Tor Fundamentals` · `Microsoft Azure Security (NSGs, RBAC, Entra ID, SAS)` · `ICS/SCADA & Modbus` · `Digital Forensics (Autopsy, Volatility, Log Analysis)` · `CTF / Boot2Root Exploitation` · `Privilege Escalation (Linux)` · `Technical Report Writing`

---

<div align="center">

### 📬 Let's Connect

If you're a recruiter, mentor, or fellow security professional — I'd love to hear from you.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect%20with%20me-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/durgaprasadveesam-sec)

⭐ **If this repo helped you or you found it interesting, consider giving it a star!**

*All testing was performed exclusively in sanctioned, isolated training environments (TryHackMe, PortSwigger Web Security Academy, OWASP MAS, Lakera Agent Breaker, Microsoft Learn sandboxes, and a dedicated internship CTF VM) as part of the Cyber Secured India Internship program.*

</div>
