<div align="center">
  <h1>Shantanu <code>@j0ey</code></h1>
  <p><em>Pentester · Security Researcher · Tool Builder · Scripting Enthusiast · Content Creator</em></p>
  <p>「七転び八起き」 — fall seven times, rise eight.</p>
</div>

---

## 自己紹介 · about

I'm a web application penetration tester and security researcher who likes turning manual testing pain points into repeatable, auditable tools.

> **profile** · `j0ey`  
> **focus** · Salesforce Experience Cloud · Burp Suite tooling · Android & API security  
> **currently** · learning AWS cloud security, shipping small useful tools, and sharing the journey on [Medium](https://j0ey.medium.com/) and [YouTube](https://www.youtube.com/@TnT-with-j0ey).

This past year my work has centered on:

* **Salesforce Experience Cloud security** — Aura & LWR/WebRuntime guest-user exposure, Apex/GraphQL/UI-API testing and report automation.
* **Burp Suite extensibility** — Java 21 + Montoya API extensions for authorization bypass testing, parameter fuzzing and HTTP history triage.
* **Android & API security** — static APK analysis, hardcoded-secret discovery and API/request reconstruction.
* **Scripting & automation** — Python, Bash and Java tooling that turns repetitive testing into clean, repeatable workflows.

> [!IMPORTANT]
> **CVE-2025-46047: Username Enumeration Vulnerability**
>
> I identified a username enumeration vulnerability in Silverpeas Core <= 6.4.2. This discovery helps protect systems by allowing for mitigation against potential unauthorized information disclosure. *(Responsible disclosure coordinated with the Silverpeas team.)*

## 現在のアーク · current arc

A small but fun pile of tooling shipped this year:

| Project | What it does | Status |
|---|---|---|
| **[SFHarness](https://github.com/J0ey17/SFHarness)** | Salesforce (SFDC) Experience Cloud security audit harness for **Aura and LWR** sites: guest-surface recon, GraphQL/UI-API/Apex checks, read-only probes, redaction-by-default reporting and a standalone `reportmaker`. | Public · `v2.5.0` |
| **[APKHarness](https://github.com/J0ey17/APKHarness)** | Static APK decompilation, exhaustive hardcoded-secret combing, and API/request reconstruction — with HTML/Markdown reports, OpenAPI output and coverage accounting. | Public |
| **[401/403 Bypass Extension](https://github.com/J0ey17/401-403-bypasser)** | Java 21 + Montoya API Burp extension for baseline-first **401/403 authorization bypass** testing: catalog-driven repertoire (94 techniques, 331 rules), Fast/Balanced/In-Depth scan levels, persistent runs and full request/response evidence. | Public · `v2.6.2` · BApp Store submission |
| **Bambda Host Deduper** | Burp Suite (Montoya API) extension that generates Bambdas to deduplicate Proxy HTTP history by host, path, method or full URL. | In development |
| **Param Error Fuzzer** | Burp Suite (Montoya API) extension that fuzzes parameters across query/body/cookies/headers/path with baseline-first error-signature detection. | In development |

> **Credits:** 401/403 Bypass Extension stands on the shoulders of many open-source techniques, tools and researchers — full attribution lives in [CREDITS.md](https://github.com/J0ey17/401-403-bypasser/blob/main/CREDITS.md).

Plus private client engagements and internal tooling I can't link here. More details, release artifacts and docs live in each repository.

## 装備 · tech arsenal

<p align="left">
  <img src="https://img.shields.io/badge/Bash-%234EAA25.svg?style=flat-square&logo=GNU%20Bash&logoColor=white" alt="Bash"/>
  <img src="https://img.shields.io/badge/Python-%233776AB.svg?style=flat-square&logo=Python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/Java-ED8B00.svg?style=flat-square&logo=openjdk&logoColor=white" alt="Java"/>
  <img src="https://img.shields.io/badge/Burp%20Suite-FF6633.svg?style=flat-square&logo=burpsuite&logoColor=white" alt="Burp Suite"/>
  <img src="https://img.shields.io/badge/Salesforce-00A1E0.svg?style=flat-square&logo=salesforce&logoColor=white" alt="Salesforce"/>
  <img src="https://img.shields.io/badge/Android-3DDC84.svg?style=flat-square&logo=android&logoColor=white" alt="Android"/>
  <img src="https://img.shields.io/badge/AWS-%23FF9900.svg?style=flat-square&logo=amazon-aws&logoColor=white" alt="AWS"/>
  <img src="https://img.shields.io/badge/API%20Security-B8A1E3.svg?style=flat-square&logoColor=2d2a32" alt="API Security"/>
  <img src="https://img.shields.io/badge/Networking-9AD1D4.svg?style=flat-square&logo=cisco&logoColor=2d2a32" alt="Networking"/>
  <img src="https://img.shields.io/badge/Penetration%20Testing-F4A7B9.svg?style=flat-square&logo=kalilinux&logoColor=2d2a32" alt="Penetration Testing"/>
</p>

## 資格 · certifications & milestones

* eWPTX (eLearnSecurity Web Penetration Tester eXtreme)
* eWPT (eLearnSecurity Web Penetration Tester)
* eJPT (eLearnSecurity Junior Penetration Tester)
* Dante Pro Labs (Hack The Box)
* Throwback Network (TryHackMe)

## 接続 · connect

<div align="center">
<p>
  <a href="https://www.linkedin.com/in/shantanusaxena-infosec/" target="_blank">
    <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
  <a href="https://twitter.com/J0ey1997" target="_blank">
    <img src="https://img.shields.io/badge/Twitter-1DA1F2?style=for-the-badge&logo=twitter&logoColor=white" alt="Twitter"/>
  </a>
  <a href="https://j0ey.medium.com/" target="_blank">
    <img src="https://img.shields.io/badge/Medium-000000?style=for-the-badge&logo=medium&logoColor=white" alt="Medium"/>
  </a>
  <a href="https://www.youtube.com/@TnT-with-j0ey" target="_blank">
    <img src="https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="YouTube"/>
  </a>
  <a href="https://tryhackme.com/p/Shantanu.7S" target="_blank">
    <img src="https://img.shields.io/badge/TryHackMe-212020?style=for-the-badge&logo=tryhackme&logoColor=52e552" alt="TryHackMe"/>
  </a>
  <a href="https://www.hackthebox.eu/home/users/profile/403011" target="_blank">
    <img src="https://img.shields.io/badge/HackTheBox-101F2B?style=for-the-badge&logo=hackthebox&logoColor=9FEF00" alt="HackTheBox"/>
  </a>
  <a href="https://discordapp.com/users/376890661343068171" target="_blank">
    <img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord"/>
  </a>
</p>
</div>

---

<div align="center">
  <p><sub>旅は続く — always exploring, forever learning. Coding my way towards a view of rural Japan. ⛰️</sub></p>
</div>
