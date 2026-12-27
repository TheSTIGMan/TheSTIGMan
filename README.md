# TheSTIGMan@GitHub:~$ █

```
+===================================================================+
|  PRE-FLIGHT CHECKLIST :: SYSTEM ID                                |
|                                                                   |
|   ███████ ████████ ██  ██████      ███    ███  █████  ███    ██   |
|   ██         ██    ██ ██           ████  ████ ██   ██ ████   ██   |
|   ███████    ██    ██ ██   ███     ██ ████ ██ ███████ ██ ██  ██   |
|        ██    ██    ██ ██    ██     ██  ██  ██ ██   ██ ██  ██ ██   |
|   ███████    ██    ██  ██████      ██      ██ ██   ██ ██   ████   |
|                                                                   |
|   [ System hardening ]  [ AI security ]  [ Cloud security ]       |
|   "I STIG. You STIG. We all STIG for DISA STIG."                  |
+===================================================================+
```

**[Projects](#featured-projects)** · **[Hardening lab](#hardening-lab)** · **[Experience](#experience)** · **[Certifications](#certifications)** · **[Skills](#skills)** · **[Contact](#contact)**

```plaintext
┌─[root@TheSTIGMan]─[~]
└──╼ $ cat about.me

Callsign ........ TheSTIGMan
Role ............ Security analyst moving into security engineering
Background ...... U.S. Air Force veteran, former F-16 crew chief
Education ....... BS Cybersecurity & Information Assurance, WGU
                  Master's in Aviation Cybersecurity, ERAU (in progress)
Focus ........... DISA STIG hardening, AI security, cloud security
```

## Start here

| If you want to see | Open this |
|---|---|
| My main project | [STIG Man AI v2](https://github.com/TheSTIGMan/stig-man-ai-v2-showcase) |
| Cloud and AI security work on Azure | [Azure RAG Helpdesk Chatbot](https://github.com/TheSTIGMan/azure-rag-helpdesk-chatbot) |
| Hands-on hardening with scan evidence | [RHEL 8 STIG and vulnerability report](RHEL8STIG_VulnerabilityReport/RHEL8%20STIG%20and%20Vulnerability%20Report.md) |

## Featured projects

<table>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/TheSTIGMan/stig-man-ai-v2-showcase"><img src="assets/stig-man-ai-v2.png" alt="STIG Man AI v2 showing the closest Ubuntu rules for the question How do I secure SSH?"></a>

### [STIG Man AI v2](https://github.com/TheSTIGMan/stig-man-ai-v2-showcase)

Ask a security question in plain English and get the matching official DISA rules. The AI explains the rule you pick, with the official text shown below it to check against.

Covers 452 rules across Ubuntu 24.04 and Windows 11. Search was tested on 24 questions with known answers.

<sub>Python, FastAPI, React, sentence embeddings, pytest, Playwright</sub>

</td>
<td width="50%" valign="top">

<a href="https://github.com/TheSTIGMan/azure-rag-helpdesk-chatbot"><img src="assets/azure-rag-chatbot.png" alt="Azure RAG Helpdesk Chatbot answering a password length question and naming the source file"></a>

### [Azure RAG Helpdesk Chatbot](https://github.com/TheSTIGMan/azure-rag-helpdesk-chatbot)

A lab chatbot that answers IT helpdesk questions from ten fictional policy files and names the source file. If the files don't have the answer, it says so.

Uses a managed identity for Azure OpenAI and an IP allow rule. The [report](https://github.com/TheSTIGMan/azure-rag-helpdesk-chatbot/blob/main/docs/report.md) covers test results and known security gaps. Based on a LogN Pacific / Cyber Range community design.

<sub>Python, Flask, Azure AI Search, Azure OpenAI, App Service</sub>

</td>
</tr>
</table>

More tools: [SentinelBrief](https://github.com/TheSTIGMan/sentinelbrief-showcase) (threat-intel briefings), [Barnacles](https://github.com/TheSTIGMan/barnacles) (dependency scanner), [SANS AUP Policy Assistant](https://github.com/TheSTIGMan/SANS_AUP_RAG-showcase) (local policy Q&A) and [Blackbox](https://github.com/TheSTIGMan/blackbox-showcase) (SOC training simulator).

Most project repos are showcases: they hold the write-up, and the source code is private.

## Hardening lab

### [RHEL 8 STIG hardening and vulnerability remediation](RHEL8STIG_VulnerabilityReport/RHEL8%20STIG%20and%20Vulnerability%20Report.md)

Lab project on an Azure VM. I applied DISA STIG settings, ran authenticated Tenable Nessus scans, patched the findings and scanned again.

| Scan stage | Critical | High |
|---|---|---|
| First scan | 3 | 34 |
| Patched, before reboot | Not listed | 6 |
| Patched, after reboot | **0** | **1** |

The report also covers a failed-login investigation using KQL in Microsoft Sentinel.

## Experience

**Log(N) Pacific, cybersecurity**<br>
Tenable vulnerability scanning, PowerShell remediation, DISA STIG audits, system hardening and SIEM analysis.

**SkillBridge, ServiceNow**<br>
Incident workflows and role administration.

**U.S. Air Force, F-16 crew chief**<br>
Maintained mechanical systems, including tires and brakes, with technical-order accountability.

## Certifications

| Certification | Issuer | Proof |
|---|---|---|
| PenTest+ | CompTIA | [Verify PenTest+](https://www.credly.com/badges/d4a28139-7d55-40b1-9057-9b977c25c225/public_url) |
| CySA+ | CompTIA | [Verify CySA+](https://www.credly.com/badges/43292f0c-7ed7-4daa-8ce2-a1f9563540fc/public_url) |
| Security+ | CompTIA | [Verify Security+](https://www.credly.com/badges/b9f117ef-a9a2-44e7-b7b2-4aa325b2343b/public_url) |
| Network+ | CompTIA | [Verify Network+](https://www.credly.com/badges/7be6e919-884d-487c-a29a-614fd6789be2/public_url) |
| A+ | CompTIA | [Verify A+](https://www.credly.com/badges/cfaa55a3-22f0-4055-b61e-1121474c5747/public_url) |
| Azure AI Fundamentals (AI-900) | Microsoft | [Verify AI-900](https://learn.microsoft.com/api/credentials/share/en-us/DanielAvila-3677/910A3B96BB6CE56?sharingId=9D0A6C3B1827A572) |
| Practical Help Desk Associate | TCM Security | [Verify PHDA](https://certified.tcm-sec.com/ffe00ac9-ef0c-4673-af71-0d0780364bff#acc.mGEvp96y) |

## Skills

| Area | What I use |
|---|---|
| Hardening | DISA STIGs, RHEL, Ubuntu, Windows, PowerShell |
| Detection | Microsoft Sentinel, KQL, Microsoft Defender |
| Vulnerability management | Tenable Nessus, authenticated scans |
| AI security | RAG, prompt-injection defense, local models in LM Studio |
| Cloud | Microsoft Azure |

**How I build:** I make these apps with AI coding tools, mainly Claude Code.

## Contact

```bash
root@TheSTIGMan:~$ connect --linkedin
```

[linkedin.com/in/avdaniel](https://www.linkedin.com/in/avdaniel/)
