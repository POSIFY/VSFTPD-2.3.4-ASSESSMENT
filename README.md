<div align="center">

<!-- Replace with your academy logo: save it as screenshots/logo.png -->
<img src="screenshots/logo.png" alt="Digital World Tech Academy" width="110">

# Penetration Test Report
### vsftpd 2.3.4 Backdoor (CVE-2011-2523) – Technical & Executive Report

![Severity](https://img.shields.io/badge/Overall%20Risk-CRITICAL%20(CVSS%209.8)-red)
![Type](https://img.shields.io/badge/Type-Lab%20Exercise-blue)
![Methodology](https://img.shields.io/badge/Methodology-PTES-green)
![Status](https://img.shields.io/badge/Status-Remediation%20Verified-brightgreen)

</div>

---

## 1. Cover Page

| | |
|---|---|
| **Prepared by** | [Student Name] · [Student ID] |
| **Prepared for** | Digital World Tech Academy – Instructor / Client |
| **Target** | Metasploitable 2 · `192.168.56.101` (placeholder) · isolated lab network |
| **Test dates** | [DD Mon YYYY] – [DD Mon YYYY] |
| **Report date / version** | [DD Mon YYYY] · v1.0 |
| **Classification** | Confidential – Training Exercise |
| **Overall risk** | **CRITICAL** (CVSS 9.8) |

## Table of Contents

1. [Cover Page](#1-cover-page) · 2. [Executive Summary](#2-executive-summary) · 3. [Assessment Objectives](#3-assessment-objectives) · 4. [Scope and Authorization](#4-scope-and-authorization) · 5. [Testing Methodology](#5-testing-methodology) · 6. [Assessment Environment](#6-assessment-environment) · 7. [Tools Used](#7-tools-used) · 8. [Findings Overview](#8-findings-overview) · 9. [Detailed Findings](#9-detailed-vulnerability-findings--f-01) · 10. [Evidence](#10-evidence-and-screenshots) · 11. [Risk Ratings](#11-risk-ratings) · 12. [Business Impact](#12-business-impact) · 13. [Remediation](#13-remediation-recommendations) · 14. [Conclusion](#14-conclusion)

---

## 2. Executive Summary

A penetration test was performed against a Linux server in an isolated training lab to assess its exposed network services. The FTP service on port 21 was running **vsftpd 2.3.4**, a version distributed with a deliberately planted backdoor (**CVE-2011-2523**). On an affected host, an unauthenticated remote attacker can obtain a command shell running as the superuser (root), giving complete control of the system with no password or prior access.

**Business meaning:** on a production server, an attacker could read or change any data, install further tools, and use the server to attack other systems. The weakness is easy to find, easy to confirm, and fully removed by upgrading the software.

**Top 3 actions**
1. Replace vsftpd 2.3.4 with the current vendor-supported package now.
2. Restrict or retire plain FTP in favour of SFTP/FTPS.
3. Add a software inventory and patch process so outdated services are caught before attackers find them.

## 3. Assessment Objectives

- Identify network services exposed by the target and record their versions.
- Determine whether any identified version carries a publicly known vulnerability.
- Safely confirm the vulnerability and demonstrate real impact without damaging the system or its data.
- Rate the risk, explain the business impact, and recommend practical, prioritised fixes.

## 4. Scope and Authorization

| Item | Detail |
|---|---|
| **In scope** | One host: Metasploitable 2 (`192.168.56.101`), all TCP ports; FTP on port 21 in particular |
| **Out of scope** | Any other host, the lab hypervisor, denial-of-service testing, data destruction, anything outside the host-only lab network |
| **Authorization** | Written approval from [Instructor name], dated [DD Mon YYYY]. Reference: [Rules-of-Engagement ID]. Testing began only after sign-off |
| **Rules of engagement** | Window [time–time]; no persistence left behind; all changes and artifacts logged and removed |

## 5. Testing Methodology

Followed the **Penetration Testing Execution Standard (PTES)**, tailored to a single-service assessment.

| Phase | What was done | Outcome |
|---|---|---|
| 1. Planning & scoping | Agreed scope, rules and test window in writing | Signed authorization |
| 2. Reconnaissance | Discovered live host and open ports; fingerprinted service versions | FTP = vsftpd 2.3.4 |
| 3. Vulnerability analysis | Matched version to NVD, Exploit-DB/searchsploit and Metasploit module search | CVE-2011-2523 identified |
| 4. Exploitation (controlled) | Used the matching Metasploit module once, lab only, to confirm the flaw | Root-level shell confirmed |
| 5. Post-exploitation | Recorded proof of access level only; no data copied, no persistence added | Impact documented |
| 6. Reporting & retest | Rated risk, wrote fixes, rescanned after patching | This report |

## 6. Assessment Environment

- **Attacker:** Kali Linux [version] VM · `192.168.56.[x]`
- **Target:** Metasploitable 2 VM · `192.168.56.101`
- **Network:** VirtualBox/VMware host-only adapter, no route to the internet or any production system
- **Safety:** VM snapshots taken before testing so the target could be restored

## 7. Tools Used

| Tool | Version | Purpose |
|---|---|---|
| Nmap | [x.xx] | Port discovery, service/version detection |
| searchsploit / Exploit-DB | [x.x] | Offline lookup of known exploits for the detected version |
| Metasploit Framework (`msfconsole`) | [6.x] | Module search, vulnerability confirmation, session handling |
| NVD / MITRE CVE | Online | Authoritative CVE, CVSS score and references |

## 8. Findings Overview

| ID | Finding | Service / Port | CVSS | Severity |
|---|---|---|---|---|
| **F-01** | vsftpd 2.3.4 contains a malicious backdoor (CVE-2011-2523) | FTP / 21 | 9.8 | 🔴 **CRITICAL** |
| **F-02** | FTP transmits credentials and data in clear text | FTP / 21 | 5.3 | 🟠 **MEDIUM** |
| **F-03** | Service banner discloses exact software version | FTP / 21 | 3.7 | 🔵 **LOW** |

*Scores are CVSS v3.1 base scores; F-02 and F-03 are assessed by the tester for this environment.*

## 9. Detailed Vulnerability Findings – F-01

| Field | Detail |
|---|---|
| **Title** | vsftpd 2.3.4 backdoor – unauthenticated remote root command shell |
| **Identifier** | CVE-2011-2523 · Metasploit module `exploit/unix/ftp/vsftpd_234_backdoor` · Rank: Excellent |
| **Affected asset** | `192.168.56.101` – TCP/21 – vsftpd 2.3.4 |
| **Description** | In July 2011 the vsftpd 2.3.4 source archive on the project's download site was replaced with a copy containing malicious code. A specially crafted login attempt makes the service open an extra command shell on a high port that accepts commands with no authentication. It is a **supply-chain compromise**, not a coding mistake in normal FTP handling |
| **Root cause** | Outdated, untrusted software build on a host with no patch or integrity-checking process |
| **How it was found** | Nmap version scan showed vsftpd 2.3.4; searchsploit and Metasploit returned a matching module; the module's check/run confirmed the flaw |
| **Result** | Command shell obtained as `uid=0 (root)`. Only identity and host name were recorded as proof; no files were read, changed or copied |

## 10. Evidence and Screenshots

> Good evidence is **relevant, readable and labeled**. Crop to the proof, keep the target IP and a visible timestamp, and add a one-line caption.

**📸 SCREENSHOT 1 – Service & version discovery**
<!-- ![Nmap version scan](screenshots/01-nmap-version-scan.png) -->
*Capture:* Nmap service-version scan showing `21/tcp open` with `vsftpd 2.3.4`. Include the full command line.

**📸 SCREENSHOT 2 – Vulnerability research**
<!-- ![Research](screenshots/02-searchsploit-nvd.png) -->
*Capture:* searchsploit output for `vsftpd 2.3.4` **and** the NVD page for CVE-2011-2523 showing the CVSS score.

**📸 SCREENSHOT 3 – Module selection and options**
<!-- ![Module](screenshots/03-module-options.png) -->
*Capture:* `msfconsole` with the vsftpd_234_backdoor module loaded, `show options` output, and `RHOSTS` set to the target.

**📸 SCREENSHOT 4 – Confirmation of impact**
<!-- ![Impact](screenshots/04-impact-proof.png) -->
*Capture:* Session opened plus `id` / `whoami` / `hostname` output proving root-level access. Capture nothing beyond this proof.

**📸 SCREENSHOT 5 – Post-fix retest**
<!-- ![Retest](screenshots/05-retest.png) -->
*Capture:* Nmap rescan showing the patched vsftpd version, and the module now reporting the target as not vulnerable.

## 11. Risk Ratings

| Factor | Assessment for F-01 |
|---|---|
| **Likelihood** | High – exploit is public, automated, needs no credentials, works over the network |
| **Impact** | High – full loss of confidentiality, integrity and availability of the host (root) |
| **CVSS v3.1** | **9.8 Critical** · `AV:N / AC:L / PR:N / UI:N / S:U / C:H / I:H / A:H` |
| **Scale used** | Critical 9.0–10 · High 7.0–8.9 · Medium 4.0–6.9 · Low 0.1–3.9 · Informational 0 |

## 12. Business Impact

- **Data:** customer, staff or financial data on or reachable from the server could be stolen or altered.
- **Operations:** an attacker with root can stop services, wipe systems or deploy ransomware.
- **Lateral movement:** the server becomes a launch point for attacks on other internal systems.
- **Legal & reputation:** breach of data-protection law (e.g. NDPA 2023 in Nigeria, GDPR in the EU), regulator fines, loss of customer trust.

## 13. Remediation Recommendations

| Priority | Action | Owner | Timeline |
|---|---|---|---|
| **1 – Immediate** | Remove vsftpd 2.3.4. Install the current vendor-supported vsftpd from the OS package repository and verify package signatures/checksums. Rebuild the host if compromise is suspected | System admin | 24 hours |
| **2 – Immediate** | Restrict TCP/21 to required source addresses with a host or network firewall; block unexpected inbound high ports | Network team | 24–48 hours |
| **3 – Short term** | Replace plain FTP with SFTP or FTPS (TLS). Disable anonymous access and hide version banners (F-02, F-03) | System admin | 2 weeks |
| **4 – Short term** | Deploy IDS/IPS and log monitoring to alert on unexpected listeners and shells | Security team | 30 days |
| **5 – Long term** | Maintain a software inventory, automated patching and package integrity checks; scan quarterly | IT management | 90 days |

## 14. Conclusion

The target was fully compromisable because it ran a known-backdoored version of vsftpd. The finding is rated **Critical**, but the fix is simple: upgrade, restrict, and monitor. A retest after remediation (Screenshot 5) should confirm closure. This report shows the reporting chain to reproduce in your portfolio: evidence, a defensible risk rating, plain-language business impact, and specific, prioritised remediation.

**References:** [NIST NVD – CVE-2011-2523](https://nvd.nist.gov/vuln/detail/CVE-2011-2523) · [MITRE CVE](https://www.cve.org) · [Rapid7 Metasploit docs](https://docs.rapid7.com/metasploit/) · [PTES Technical Guidelines](http://www.pentest-standard.org) · [FIRST CVSS v3.1](https://www.first.org/cvss/v3.1/specification-document)

---

<div align="center">

**Digital World Tech Academy** · Confidential – Lab Use Only · Test only systems you own or have written permission to test.

</div>

<!--
SUGGESTED REPO STRUCTURE
.
├── README.md            <- this report
├── screenshots/         <- logo.png, 01-nmap-version-scan.png ... 05-retest.png
├── notes/               <- your raw tool output and command history
└── LICENSE
-->


---
