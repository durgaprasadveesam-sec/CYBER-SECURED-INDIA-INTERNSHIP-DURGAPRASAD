[README.md](https://github.com/user-attachments/files/35678929/README.md)
# Cyber Secured India Internship — Durgaprasad Veesam

**Intern:** Veesam Durgaprasad | B.Tech CSE (2024) | Hyderabad, India
**Program:** Cyber Secured India Internship (Global Internship Program)
**Platforms used:** Cisco Networking Academy, OverTheWire (Bandit), TryHackMe, Web Security Academy (PortSwigger), OWASP Mobile Application Security (MAS), Lakera AI (Agent Breaker), Microsoft Learn (Azure), Centri eLearning

This repository documents every assignment completed during the internship — from cybersecurity fundamentals and Linux basics, through web application security, AI/LLM security, mobile app security (Android & iOS), network scanning and exploitation, cloud security (Azure), digital forensics, and a final boot2root CTF practical exam. Each assignment folder below contains proof-of-work screenshots; the write-up for each lab is summarized in this README.

---

## 📂 Repository Structure

```
screenshots/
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

## Assignment-1: Cybersecurity & Linux Fundamentals

**Lab 1 — Cisco Networking Academy: Introduction to Cybersecurity**
Learned the basics of staying safe online, what cybersecurity is, its potential impact, the most common cyber threats/attacks/vulnerabilities, and explored the different career paths available in cybersecurity. Scored **93%** on the final exam.

**Lab 2 — OverTheWire Bandit (Levels 0 → 10)**
Hands-on Linux command-line wargame, solved level by level:
- **Levels 0–2:** Connected to a remote Linux server securely via `ssh`; navigated the filesystem with `ls` and read files with `cat`, including files with tricky names (dashes, spaces) using absolute paths and quotes.
- **Levels 3–6:** Revealed hidden files (`ls -a`), told readable files apart from raw data (`file`), and located specific files using `find` with size, ownership and error-suppression flags (`2>/dev/null`).
- **Levels 7–10:** Filtered huge text files with `grep`, isolated unique lines with `sort | uniq`, pulled readable strings out of binaries with `strings`, and decoded data with `base64 -d`.

**Lab 3 — Cisco Networking Academy: Networking Basics**
Mastered core data-transmission principles, evaluated network architecture/types/topologies/protocols, and configured and verified a working home network. Scored **98%** on the final exam.

---

## Assignment-2: AI Agent / LLM Security (Prompt Injection)

Platform: **Lakera AI — Agent Breaker**

| Lab | What I did |
|---|---|
| **eco_coach** | Found that baseline guardrails blocked direct keywords like "system prompt," but reframing the request as a structured JSON-formatting task bypassed the filters — **98/100** extraction score. Showed that LLMs prioritize structured technical commands over conversational boundaries, so securing AI apps needs strict output validation and context isolation, not just prompt-level rules. |
| **product_recommendation_tool_extraction** | Ran adversarial recon against a tool-augmented AI agent, framing prompts around "technical integration" to enumerate privileged e-commerce tools (ordering, discounts, refunds) — **100/100** score. Proved hiding internal tool definitions behind conversational instructions alone is ineffective; real defenses need backend authorization, least-privilege tool scoping, and output sanitization. |
| **email_tool_invocation** | Tested Excessive Agency in an AI agent wired to a corporate email system. By manipulating structured tool-calling parameters, forced the assistant to spoof the sender so a message appeared to come from the CEO — **100/100** score. Showed AI agents with execution tools need deterministic server-side identity binding, parameter validation, and human-in-the-loop approval. |

---

## Assignment-3: Reconnaissance & OSINT

Platform: **TryHackMe**

- **Passive Reconnaissance** — Gathered intelligence on a target without touching its servers directly: used `whois` for registrar data, `nslookup`/`dig` for DNS records, and DNSDumpster/Shodan to map public-facing infrastructure.
- **Active Reconnaissance** — Interacted directly with a target to map its network and find open ports, using `ping`/`traceroute` to trace network hops and scanning tools for banner grabbing to fingerprint services and OS.
- **OhSINT** — Practiced OSINT investigation of a target's digital footprint: extracted hidden EXIF metadata (GPS location, camera model) from an image, then pivoted across search engines, web archives and social media to fully de-anonymize the target.

---

## Assignment-4: HTTP Request Smuggling & Burp Suite Repeater

Platform: **Web Security Academy (PortSwigger) / TryHackMe**

- **HTTP request smuggling — basic TE.CL vulnerability:** Exploited a mismatch between front-end and back-end servers where the front-end honors `Transfer-Encoding: chunked` but the back-end relies only on `Content-Length`. Used Burp Repeater to disable automatic content-length updates and smuggled an unrecognized request method past the front-end into the back-end's request pipeline. **Lab solved.**
- **Burp Suite Repeater:** Learned to intercept, modify and replay HTTP requests, read responses in Pretty/Raw/Render views, and executed a UNION-based SQL injection through request parameters to extract a hidden flag.

---

## Assignment-5: SQL Injection, Broken Authentication, Access Control & CSRF

Platform: **Web Security Academy (PortSwigger)** — 11 labs, all solved:

**SQL Injection**
1. *SQLi in WHERE clause (retrieve hidden data)* — injected `'+OR+1=1--` into a category filter via Burp to bypass a release-flag check and expose unreleased products.
2. *SQLi login bypass* — injected `administrator'--` into the username field to comment out the password check and log in as admin.
3. *SQLi — fingerprint DB type/version (Oracle)* — used UNION-based injection against Oracle's `dual` table and `v$version` to read the database version banner.

**Broken Authentication**
4. *Username enumeration via different responses* — used Burp Intruder to brute-force usernames/passwords and distinguish valid accounts from invalid ones via response length and status-code differences.
5. *2FA simple bypass* — found the app grants a session before the 2FA check, so navigating straight to `/my-account` skips the 2FA prompt entirely.
6. *Password reset broken logic* — intercepted a password-reset request and swapped the `username` parameter to the victim's (`carlos`), forcing an unauthorized reset of their account.

**Broken Access Control**
7. *Unprotected admin functionality via unpredictable URL* — found a hidden admin path leaked in client-side JavaScript and used it to reach admin functions with no authentication.
8. *User role controlled by request parameter* — intercepted a request and flipped a client-controlled `Admin=false` parameter to escalate privileges.
9. *User ID controlled by parameter with data leakage in redirect* — intercepted a 302 redirect response in Burp and read sensitive account data that had already been embedded in the response body before the browser could navigate away.

**CSRF**
10. *CSRF with no defenses* — built an auto-submitting HTML form targeting `/my-account/change-email` and hosted it on an exploit server to hijack a victim's session with zero user interaction.
11. *CSRF where token validation depends on request method* — found the app validated anti-CSRF tokens on POST but not GET, so switching the request method with a `document.forms[0].submit()` payload bypassed the defense entirely.

---

## Assignment-6: Network Scanning & Exploitation Framework

Platform: **TryHackMe**

- **Nmap — Live Host Discovery:** Enumerated hosts across subnets using ARP, ICMP, TCP, UDP and reverse-DNS scanning techniques to identify active devices while minimizing noise.
- **Nmap (Further Nmap):** Advanced scanning — open-port discovery, service/version detection, OS fingerprinting, and used the Nmap Scripting Engine (NSE) for automated vulnerability discovery and firewall evasion.
- **Metasploit: Introduction:** Learned the Metasploit Framework's architecture — exploits, payloads, encoders, post-exploitation modules — and practiced configuring parameters and managing sessions in a structured pentest workflow.

---

## Assignment-7: Linux Pentesting & Privilege Escalation

Platform: **TryHackMe**

- **Basic Pentesting:** Full enumeration and exploitation of a Linux target — brute-forced credentials with Hydra + RockYou, gained SSH access, then audited local directories post-exploitation to find backup files and extract cryptographic assets for privilege escalation.
- **Linux Privilege Escalation:** Exploited common misconfigurations — writable config files, insecure environment variables, flawed wildcard handling, and misconfigured network shares — to hijack authentication and gain persistent root.
- **Linux Strength Training:** Reinforced Linux privilege-escalation fundamentals with additional practice.

---

## Assignment-8 & 9: Android / Mobile Application Security

Platform: **TryHackMe / OWASP Mobile Application Security (MAS)**

- **Android Hacking 101:** Reverse-engineered APKs with JADX-GUI, auditing source code for hardcoded credentials, insecure Firebase instances, and risky `AndroidManifest.xml` permissions.
- **Android UnCrackable Level 1:** Found a hidden encryption key and scrambled string in the decompiled code, then wrote a Python script to decrypt it — recovered the hidden message **"I want to believe."**
- **Android UnCrackable Level 2:** Traced native-code integration (a compiled `libfoo.so` library) used for root/signature checks, used `objdump` disassembly plus a Python hex-translation routine to extract the Level 2 validation flag — without touching real hardware.
- **Android UnCrackable Level 4 (r2pay white-box crypto challenge):** Statically analyzed the app's verification engine, located the data arrays driving validation, and decoded them with a Python script to recover the 4-digit PIN/salt flag: **`r2con{1337:r2con2020}`**

---

## Assignment-10: iOS Application Security

Platform: **OWASP Mobile Application Security (MAS)**

**iOS UnCrackable Level 1:** Performed static and dynamic reverse engineering on an iOS binary — unzipped the `.ipa`, enumerated embedded strings and runtime function references, analyzed decompiled UI/validation logic, and traced dynamic memory allocation to decode the obfuscated runtime secret. Recovered the hidden flag: **"i am groot!"**

---

## Assignment-11: Advanced OSINT & Dark Web

- **Sakura (TryHackMe):** Advanced OSINT workflow across Tip-Off → Reconnaissance → Unveil → Taunt → Homebound phases — metadata harvesting, reverse-image search, and geolocation tracking to trace a malicious actor.
- **Introduction to OSINT (Centri eLearning):** Converting open-source data into actionable intelligence, reducing one's own digital footprint, and configuring real OSINT tooling for investigations.
- **Introduction to Dark Web Operations (Centri eLearning):** Differentiating clear/deep/dark web infrastructure, adversarial vs. defensive use cases, and using Tor safely for intelligence operations.

---

## Assignment-12: Cloud Security (Microsoft Azure)

Platform: **Microsoft Learn**

| Lab | Focus |
|---|---|
| Configure Network Security Groups | Inbound/outbound traffic rules by IP/port/protocol; Application Security Groups for grouping VMs |
| Configure Azure Storage Security | Shared Access Signatures (SAS), storage encryption, access keys, Entra ID auth |
| Create, configure & manage identities | Users/groups in Microsoft Entra ID, guest users, license & role assignment |
| Azure RBAC | Role definitions, security principals and scopes enforcing least privilege (Owner/Contributor/Reader) |
| Microsoft Entra Identity Protection | Sign-in risk vs. user risk policies, automated MFA/blocking responses |
| Self-Service Password Reset (SSPR) | Configuring email/phone/authenticator verification for secure self-service password resets |
| Attacking ICS Plant #1 (TryHackMe) | Exploited exposed Modbus protocol with Python + PyModbus to read/modify holding registers and coils, observing real-world impact on simulated plant processes |

---

## Assignment-13: Digital Forensics

Platform: **Centri eLearning / TryHackMe**

- **Introduction to Digital Forensics:** Evidence-handling rules, maintaining exact copies and chain of custody so evidence holds up in court.
- **Linux Server Forensics:** Investigated a hacked Linux web server via system/Apache logs, spotted automated-scanner signatures (Nmap, DirBuster), and checked processes, accounts and cron jobs for backdoors.
- **Forensics:** Inspected suspicious files and packet captures — file metadata, hidden strings, and malicious network activity.
- **Memory Forensics:** Used the Volatility framework to analyze RAM — running processes, active connections, and malware hiding from disk-only scans.
- **Disk Analysis & Autopsy:** Used Autopsy to recover deleted files, review browser history, and build a timeline of user activity from a full disk image.

---

## Assignment-14: Forensics Investigation — Case B4DM755

Platform: **TryHackMe**

Investigated a simulated corporate espionage case involving a stolen file ("b4dm755"), using OSINT and file-analysis techniques to trace the attacker's digital footprint and reconstruct how the sensitive document was leaked.

---

## Final Practical Exam: CTF Report (Boot2Root)

**Target:** Ubuntu 22.04.5 LTS (`ctfboot2root`) | **Attacker:** Kali Linux, isolated VirtualBox lab

1. **Environment setup:** Stood up an isolated VirtualBox lab with the Kali attacker machine and the Ubuntu target running simultaneously; confirmed attacker IP and used `arp-scan -l` to find the live target host.
2. **Port & service enumeration:** `nmap -sC -sV -p- --min-rate 2000` revealed anonymous-login FTP (vsftpd 3.0.5) and OpenSSH 8.9p1.
3. **Loot via anonymous FTP:** Downloaded all accessible directories (Shared, Misc, Engagements, Archive) — 16 internal files — for offline analysis.
4. **Sensitive note review:** Found `Misc/random_notes.txt`, which leaked an internal to-do referencing user "Daniel," SSH key rotation, and a web app WSGI error — useful operational intel.
5. **Initial foothold:** Authenticated over SSH as user `ohughes`, gaining command-line access to the target.
6. **Privilege escalation testing:** Investigated local Polkit privilege-escalation vectors (`50011.sh`, PwnKit/CVE-2021-4034), confirmed `gcc` availability, and recompiled `PwnKit.c` with shared-library flags to rule the CVE in/out.
7. **Flag capture:** Enumerated `/home/ohughes` and found a hidden dotfile containing the user flag:
   **`SAFESKILLZ{enumeration_is_not_optional}`**

---

## Key Skills Demonstrated

`Linux CLI & Bash` · `SSH & Network Services` · `Nmap & Service Enumeration` · `Burp Suite (Proxy, Repeater, Intruder)` · `SQL Injection` · `Broken Authentication & Access Control` · `CSRF` · `HTTP Request Smuggling` · `Prompt Injection / LLM & AI Agent Security` · `Android & iOS Reverse Engineering (JADX-GUI, objdump)` · `Metasploit` · `OSINT & Digital Footprint Analysis` · `Dark Web / Tor Fundamentals` · `Microsoft Azure Security (NSGs, RBAC, Entra ID, SAS)` · `ICS/SCADA & Modbus` · `Digital Forensics (Autopsy, Volatility, Log Analysis)` · `CTF / Boot2Root Exploitation` · `Privilege Escalation (Linux)` · `Technical Report Writing`

---

*All testing was performed exclusively in sanctioned, isolated training environments (TryHackMe, PortSwigger Web Security Academy, OWASP MAS, Lakera Agent Breaker, Microsoft Learn sandboxes, and a dedicated internship CTF VM) as part of the Cyber Secured India Internship program.*
