<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:161b22,100:0d1117&height=190&section=header&text=Shantanu%20%40j0ey&fontColor=e6edf3&fontSize=44&fontAlignY=38&desc=Pentester%20%C2%B7%20Security%20Researcher%20%C2%B7%20Tool%20Builder&descAlignY=60&descSize=16" alt="Shantanu @j0ey"/>
</div>

---

## About

I'm a web application penetration tester and security researcher who likes turning manual testing pain points into repeatable tools. I share my work and journey on [Medium](https://j0ey.medium.com/) and [YouTube](https://www.youtube.com/@TnT-with-j0ey).

This past year my focus has been on:

* **Salesforce Experience Cloud security** — Aura & LWR/WebRuntime guest-user exposure, Apex/GraphQL/UI-API testing and report automation.
* **Burp Suite extensibility** — building Java 21 + Montoya API extensions for authorization bypass testing, parameter fuzzing and HTTP history triage.
* **Android & API security** — static APK analysis, hardcoded-secret discovery and API/request reconstruction.
* **Scripting & automation** — Python, Bash and Java tooling that turns repetitive testing into clean, auditable workflows.

I'm also continuing to learn **AWS Cloud Security**.

> [!IMPORTANT]
> **CVE-2025-46047: Username Enumeration Vulnerability**
>
> I identified a username enumeration vulnerability in Silverpeas Core <= 6.4.2. This discovery helps protect systems by allowing for mitigation against potential unauthorized information disclosure. *(Responsible disclosure coordinated with the Silverpeas team.)*

## Current Work

A small but fun pile of tooling shipped this year:

| Project | What it does | Status |
|---|---|---|
| **[SFHarness](https://github.com/J0ey17/SFHarness)** | Salesforce (SFDC) Experience Cloud security audit harness for **Aura and LWR** sites: guest-surface recon, GraphQL/UI-API/Apex checks, read-only probes, redaction-by-default reporting and a standalone `reportmaker`. | Public · `v2.5.0` |
| **[APKHarness](https://github.com/J0ey17/APKHarness)** | Static APK decompilation, exhaustive hardcoded-secret combing, and API/request reconstruction — with HTML/Markdown reports, OpenAPI output and coverage accounting. | Public |
| **[401/403 Bypass Extension](https://github.com/J0ey17/401-403-bypasser)** | Java 21 + Montoya API Burp Suite extension for baseline-first **401/403 authorization bypass** testing: catalog-driven repertoire (94 techniques, 331 rules), Fast/Balanced/In-Depth scan levels, persistent runs and full request/response evidence. | Public · `v2.6.2` · BApp Store submission |
| **Bambda Host Deduper** | Burp Suite (Montoya API) extension that generates Bambdas to deduplicate Proxy HTTP history by host, path, method or full URL. | In development |
| **Param Error Fuzzer** | Burp Suite (Montoya API) extension that fuzzes parameters across query/body/cookies/headers/path with baseline-first error-signature detection. | In development |

> **Credits:** 401/403 Bypass Extension stands on the shoulders of open-source techniques, tools and researchers — full attribution lives in [CREDITS.md](https://github.com/J0ey17/401-403-bypasser/blob/main/CREDITS.md).

Plus private client engagements and internal tooling I can't link here. More details, release artifacts and docs live in each repository.

## Tech Stack

<p align="left">
  <img src="https://img.shields.io/badge/Bash-161b22?style=for-the-badge&logo=gnubash&logoColor=white" alt="Bash"/>
  <img src="https://img.shields.io/badge/Python-161b22?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/Java-161b22?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java"/>
  <img src="https://img.shields.io/badge/Burp%20Suite-161b22?style=for-the-badge&logo=burpsuite&logoColor=white" alt="Burp Suite"/>
  <img src="https://img.shields.io/badge/Salesforce-161b22?style=for-the-badge&logo=salesforce&logoColor=white" alt="Salesforce"/>
  <img src="https://img.shields.io/badge/Android-161b22?style=for-the-badge&logo=android&logoColor=white" alt="Android"/>
  <img src="https://img.shields.io/badge/AWS-161b22?style=for-the-badge&logo=amazon-aws&logoColor=white" alt="AWS"/>
  <img src="https://img.shields.io/badge/API%20Security-161b22?style=for-the-badge&logoColor=white" alt="API Security"/>
  <img src="https://img.shields.io/badge/Networking-161b22?style=for-the-badge&logo=cisco&logoColor=white" alt="Networking"/>
  <img src="https://img.shields.io/badge/Penetration%20Testing-161b22?style=for-the-badge&logo=kalilinux&logoColor=white" alt="Penetration Testing"/>
</p>

## Certifications & Milestones

* eWPTX (eLearnSecurity Web Penetration Tester eXtreme)
* eWPT (eLearnSecurity Web Penetration Tester)
* eJPT (eLearnSecurity Junior Penetration Tester)
* Dante Pro Labs (Hack The Box)
* Throwback Network (TryHackMe)

## Connect

<div align="center">
<p>
  <a href="https://www.linkedin.com/in/shantanusaxena-infosec/" target="_blank">
    <img src="https://img.shields.io/badge/LinkedIn-161b22?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
  <a href="https://twitter.com/J0ey1997" target="_blank">
    <img src="https://img.shields.io/badge/Twitter-161b22?style=for-the-badge&logo=twitter&logoColor=white" alt="Twitter"/>
  </a>
  <a href="https://j0ey.medium.com/" target="_blank">
    <img src="https://img.shields.io/badge/Medium-161b22?style=for-the-badge&logo=medium&logoColor=white" alt="Medium"/>
  </a>
  <a href="https://www.youtube.com/@TnT-with-j0ey" target="_blank">
    <img src="https://img.shields.io/badge/YouTube-161b22?style=for-the-badge&logo=youtube&logoColor=white" alt="YouTube"/>
  </a>
  <a href="https://tryhackme.com/p/Shantanu.7S" target="_blank">
    <img src="https://img.shields.io/badge/TryHackMe-161b22?style=for-the-badge&logo=tryhackme&logoColor=white" alt="TryHackMe"/>
  </a>
  <a href="https://www.hackthebox.eu/home/users/profile/403011" target="_blank">
    <img src="https://img.shields.io/badge/HackTheBox-161b22?style=for-the-badge&logo=hackthebox&logoColor=white" alt="HackTheBox"/>
  </a>
  <a href="https://discordapp.com/users/376890661343068171" target="_blank">
    <img src="https://img.shields.io/badge/Discord-161b22?style=for-the-badge&logo=discord&logoColor=white" alt="Discord"/>
  </a>
</p>
</div>

---

<div align="center">
  <p><sub>Always exploring, forever learning. Coding my way towards a view of rural Japan.</sub></p>
</div>
