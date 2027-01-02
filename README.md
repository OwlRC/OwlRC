<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg">
  <img alt="Felipe Melo, OwlRC. IT Support, Networking and Security Monitoring." src="./assets/banner-dark.svg" width="100%">
</picture>

<p align="center">
  <a href="https://www.linkedin.com/in/fssmelo"><img src="https://img.shields.io/badge/LinkedIn-fssmelo-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://tryhackme.com/p/OwlRC"><img src="https://img.shields.io/badge/TryHackMe-Top_1%25-C11111?style=for-the-badge&logo=tryhackme&logoColor=white" alt="TryHackMe"></a>
  <a href="https://www.credly.com/users/felipe-melo.bc1ccc6f/badges"><img src="https://img.shields.io/badge/Credly-9_badges-FF6B00?style=for-the-badge&logo=credly&logoColor=white" alt="Credly"></a>
</p>

<p align="center"><em>Most owls hunt at night. This one keeps watch.</em><br>
<sub>Felipe Melo by name · <code>OwlRC</code> on TryHackMe, Hack The Box and GitHub</sub></p>

---

## 📟 Open ticket

```yaml
ticket:    OWL-0001
subject:   "Looking for an IT pro who already speaks 'user'"
status:    🟢 OPEN TO WORK
priority:  high
location:  Southwest Florida  ·  remote
roles:     [IT Support, Help Desk (I/II), Service Desk, Desktop/Tech Support, Network Support, NOC, Data Center, Field IT, 
IT Infrastructure Tech, Jr. SysAdmin, Jr. Network Admin, Jr. SOC Analyst, Cyber Intern]
languages: [English, Português, Español]

description: >
  Started on an enterprise service desk at BRF S.A., resolving Tier 1/Tier 2
  incidents for users across several countries: SAP ERP errors, Active Directory
  access, Citrix remote sessions, Outlook, hardware. Spent the next years leading
  field operations in construction, where every day is triage, escalation and
  follow-through. Now back in IT full time, with fresh CompTIA certs, a WGU
  cybersecurity degree underway, and a home lab I break on purpose.

resolution: "Hire OwlRC 🦉"
```

---

## 🧾 Case history

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/career-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/career-light.svg">
  <img alt="Career path: BRF service desk 2011-2012, construction operations 2022-present, back to IT in 2026, B.S. Cybersecurity at WGU in 2027" src="./assets/career-dark.svg" width="100%">
</picture>

---

## 🔭 Night watch: projects

Every lab is written up like a real ticket: **symptom → diagnosis → fix → lesson learned**, with screenshots.

### 🗺️ Featured: [PentesterBR – Cybersecurity Career Map](https://pentesterbr.com)

<p>
  <a href="https://pentesterbr.com"><img src="https://img.shields.io/badge/Status-Live_in_production-2EA043?style=for-the-badge" alt="Status: live in production"></a>
  <a href="https://pentesterbr.com/#fit"><img src="https://img.shields.io/badge/Try_it-Sample_r%C3%A9sum%C3%A9-1F6FEB?style=for-the-badge" alt="Try the sample résumé demo"></a>
  <a href="https://pentesterbr.com/security"><img src="https://img.shields.io/badge/Security_%26_privacy-Read_more-6E40C9?style=for-the-badge" alt="Security and privacy information"></a>
</p>

**Status:** 🟢 Live in Production

A free web app I built and run that maps the cybersecurity field and shows where a résumé already fits.

- 🧭 **Interactive map** of 252 cybersecurity roles across 22 domains
- 📄 **Browser-based résumé matching** with PDF, DOCX, TXT and pasted text
- 🔍 **Explainable skill matching** and personalized career paths, with the résumé excerpt behind each match
- 🔒 **Résumé processing happens locally**, so files are never uploaded
- 🙈 **No account required**, and no tracking or analytics
- 🛡️ **Strict Content Security Policy**, Trusted Types and security headers
- ✅ **116 automated tests passed** in the verified production release

**Stack:** JavaScript · Web Workers · PDF.js · Cloudflare Workers · GitHub Actions · Python-generated test fixtures

🔗 [Live website](https://pentesterbr.com) · [Sample résumé demo](https://pentesterbr.com/#fit) · [Security and privacy](https://pentesterbr.com/security)

<details>
<summary><b>🎫 Case study: ticket OWL-0002, résumé excerpts left behind in the page</b></summary>
<br>

```yaml
ticket:    OWL-0002
subject:   "Closed role panel still held résumé excerpts in the DOM"
status:    ✅ RESOLVED
priority:  high (privacy)
component: résumé matching, in the browser
```

**🩺 Symptom.** After a résumé was matched, a visitor could open a role, close its panel and press **Clear my results**. The page looked empty, but the closed panel's résumé excerpts were still sitting in the DOM, hidden from view and readable by anyone with the browser's developer tools.

**🔎 Diagnosis.** Closing a panel only hid it, so the text it held stayed in the page. Clear reset the visible results, but not the hidden ones, the pasted draft or the file picker. A file that was still being read when Clear was pressed could also finish afterwards and put the old results back.

**🔧 Fix.**
- Closing a role panel now removes its résumé evidence instead of hiding it.
- **Clear** empties every result area, including fit details, path notes and summaries, and resets the paste box and the file picker.
- Clear invalidates any file read still in progress, so a result that finishes late is discarded instead of restoring old excerpts.
- The site's pages now explain exactly what Clear removes.

**🧪 Verification.** Three regression tests reproduce the issue on the previous build and pass on the fix. Each input method was then checked in Chromium with synthetic résumés:

| Input method | Excerpts before Clear | Excerpts after Clear |
|---|:---:|:---:|
| Pasted text | 4 | 0 |
| TXT | 4 | 0 |
| PDF | 4 | 0 |
| DOCX | 4 | 0 |

The full suite of 116 automated tests passed in the production release.

**📚 Lesson learned.** Hidden is not deleted. Privacy work means checking what the page still holds, not only what the user can see, and treating late async results as stale until proven otherwise.

</details>

### 🧪 All projects and labs

| | Project | What it proves | Stack | Status |
|---|---|---|---|---|
| 🗺️ | **[PentesterBR – Cybersecurity Career Map](https://pentesterbr.com)** | I can ship and secure a production web app, then troubleshoot and fix a real privacy bug | JavaScript · Web Workers · PDF.js · Cloudflare Workers · GitHub Actions | 🟢 Live in Production |
| 🦉 | **[Owl-Stealth](https://github.com/OwlRC/Owl-Stealth)** | I can enforce anonymity at the network layer: transparent VPN→Tor routing with an nftables kill switch, DNS forced through Tor, IPv6 off, and a leak test that proves it | Bash · Tor · nftables · Linux | 🟢 Live |
| 🛡️ | **Wazuh SIEM + Sysmon** | I can collect endpoint logs, write detection rules and investigate alerts | Wazuh · Sysmon · Windows · Linux | 📝 Writing up |
| 🖥️ | **Active Directory help desk** | I can run the tickets a service desk sees every day: lockouts, resets, access, GPOs | Windows Server · AD DS · GPO · NTFS | 🔜 Planned |
| 🌐 | **Network break/fix** | I can find why "the internet is down" with a method, not guesses | DNS · DHCP · TCP/IP · Wireshark | 🔜 Planned |
| 💾 | **Backup & recovery** | I can prove a backup works by restoring it | Windows Server Backup · Linux | 🔜 Planned |
| 🧠 | **[TryHackMe learning notes](https://github.com/OwlRC/tryhackme-learning-notes)** | 232 rooms · 7 learning paths · 35 badges · top 1%, turned into concept notes | Linux · Windows · AD · web · AI security | ✅ Ongoing |


---

## 🏠 The nest: home lab

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/homelab-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/homelab-light.svg">
  <img alt="Home lab: Windows endpoints with Sysmon, Linux endpoints and a Windows Server send logs to a Wazuh SIEM that raises alerts" src="./assets/homelab-dark.svg" width="100%">
</picture>

<sub>Dashed = being built.</sub>

---

## 🧰 Toolbox

<details>
<summary><b>Support & ITSM</b>: Tier 1/Tier 2, triage, SLAs, root-cause analysis, knowledge base</summary>
<br>
Ticket triage and escalation · SLA management · incident management · root-cause analysis · knowledge base writing · remote support · trilingual user support
</details>

<details>
<summary><b>Enterprise apps & identity</b>: SAP ERP, Active Directory, Citrix, Exchange</summary>
<br>
SAP ERP functional support and user permissions · Active Directory accounts, groups, unlocks and resets · Citrix remote access and virtualization · Exchange/Outlook
</details>

<details>
<summary><b>Systems & networking</b>: Windows, Windows Server, Linux, TCP/IP, DNS, DHCP</summary>
<br>
Windows 10/11 · Windows Server · Linux · VMware · imaging and deployment · TCP/IP · DNS · DHCP · VPN · LAN/WAN · Wireshark · Nmap
</details>

<details>
<summary><b>Security</b>: Wazuh, Sysmon, log analysis, hands-on labs</summary>
<br>
Wazuh SIEM · Sysmon · custom detection rules · log review · penetration testing (TryHackMe PT1 certified) · 232 TryHackMe rooms and 7 learning paths (including Jr Penetration Tester, Web Fundamentals and AI Security) plus Hack The Box labs
</details>

---

## 🎖️ Certifications

Linked certifications are verifiable on [Credly](https://www.credly.com/users/felipe-melo.bc1ccc6f/badges).

| Certification | Issuer | Earned |
|---|---|---|
| [Junior Penetration Tester (PT1)](https://www.credly.com/badges/c4cfd776-36da-4574-8e13-170d385cc4ed/public_url) | TryHackMe | Jan 2027 |
| [CompTIA Network+ ce](https://www.credly.com/badges/d6c215c6-cf62-4ff2-a768-ec684d3b9e40/public_url) | CompTIA | Dec 2026 |
| [CompTIA IT Operations Specialist (CIOS)](https://www.credly.com/badges/395e75d0-35cd-4fe1-aa17-ad0d115f9a5d/public_url) | CompTIA | Dec 2026 |
| [CompTIA A+ ce](https://www.credly.com/badges/aeb46328-1ee4-46bd-a2f3-d1562fb7b43f/public_url) | CompTIA | Oct 2026 |
| [AI Security Level 1 (AI1)](https://www.credly.com/badges/d479f359-d98c-4d18-9bf3-717a473c4e21/public_url) | TryHackMe | Jul 2026 |
| [Google IT Support Professional Certificate](https://www.credly.com/badges/c14af056-34b8-4f08-86c4-d3b9e2ae5cf7/public_url) | Google / Coursera | Jun 2026 |
| [Introduction to IT](https://www.credly.com/badges/f24124bd-b01b-4749-84c2-bc95ee1ea876/public_url) | WGU | Jun 2026 |
| [Cyber Security 101 (SEC1)](https://www.credly.com/badges/9e90bbcb-4a0b-4cb9-84f9-e8b73bb88d9a/public_url) | TryHackMe | May 2026 |
| [Pre Security (SEC0)](https://www.credly.com/badges/b979a552-0467-4ffe-ae24-d7df92576b42/public_url) | TryHackMe | Apr 2026 |
| arcX Foundation Threat Intelligence Analyst | arcX | ✅ |
| CompTIA Security+ (SY0-701) | CompTIA | 🔄 In progress |
| B.S. Cybersecurity & Information Assurance | WGU | 🔄 Expected Aug 2027 |

<sub>Also: TCM Security (Practical Help Desk, Linux 100) · NYUx (Information Security, Authentication & Access Control, Penetration Testing)</sub>

---

## 🌙 On shift right now

- [ ] CompTIA Security+
- [ ] Publishing the Wazuh lab write-up
- [ ] TryHackMe SOC Level 1 path
- [x] TryHackMe Junior Penetration Tester (PT1)
- [x] CompTIA A+ · Network+ · CIOS

---

<p align="center">
  <sub>🦉 If it's broken, I'm probably already reading its logs.<br>
  All security practice happens in my own lab or on authorized training platforms.</sub>
</p>
