# 🛡️ Endpoint-Trojan-Malware-Detection-and-Incident-Response

---

## 📌 Project Overview

This repository documents a real-world endpoint security incident involving a Trojan infection detected by **Windows Security**.

The project demonstrates practical SOC Analyst responsibilities including alert triage, artifact analysis, persistence detection, remediation, and root cause analysis.

---

## 🎯 Objective

* Perform endpoint alert triage
* Investigate malicious file location
* Identify persistence mechanisms
* Remove malicious artifacts
* Validate remediation
* Document Indicators of Compromise (IOCs)

## Tools Used
* Virustotal and AnyRun
---

## 🚨 Detection Summary

| Category              | Details                 |
| --------------------- | ----------------------- |
| Alert Severity        | High                    |
| Threat Type           | Trojan                  |
| Detection Method      | Behavioral detection    |
| Affected Directory    | `AppData\Roaming`       |
| Persistence Mechanism | Startup Folder Shortcut |

The threat was automatically quarantined by Windows Defender before escalation.

---

## 🔍 Investigation Workflow

### 1️⃣ Alert Triage

* Reviewed Protection History in Windows Security
* Identified quarantined Trojan alert
* Extracted original file path

---

### 2️⃣ File System Analysis

Navigated to:

```
%appdata%
```

Identified suspicious executable:

```
remcmdstub.exe
```
## screenshot:1 ![Image Alt](https://github.com/nileshmethri/Endpoint-Trojan-Malware-Detection-and-Incident-Response/blob/2175c4d82e5f9fd0553f7fabf9ecf384d0c04552/anyrun.png)
## screenshot:2 ![Image Alt](https://github.com/nileshmethri/Endpoint-Trojan-Malware-Detection-and-Incident-Response/blob/bac5b899fd1a6fc0c9c34a653f106f54e2dcf0ee/virustotal.png)

Indicators:

* Recently created file
* Located in user-level roaming directory
* Not associated with legitimate software
* Randomized naming convention

---

### 3️⃣ Persistence Analysis

Checked Startup directory:

```
shell:startup
```

Discovered malicious shortcut:

```
client32
```
## screenshot:![Image Alt](https://github.com/nileshmethri/Endpoint-Trojan-Malware-Detection-and-Incident-Response/blob/605a1fb4fe58a8f057546d31552c748f33dcc9c0/client32.png)

The shortcut target referenced:

```
AppData\Roaming
```

This confirmed persistence via Startup Folder autorun.

![Image Alt](https://github.com/nileshmethri/Endpoint-Trojan-Malware-Detection-and-Incident-Response/blob/d74135001ab6abe3ab1b4fe9dfa511b860333b01/client32(p1).png)
---

## 🛠️ Incident Response Actions

* Deleted malicious executable (`remcmdstub.exe`)
* Removed malicious startup shortcut
* Cleared temporary directories
* Conducted Full System Scan
* Performed Microsoft Defender Offline Scan
* Reboot validation performed to ensure no reappearance

---

## 🔎 Root Cause Analysis

The infection originated from a malicious installer downloaded via a social media advertisement redirect.

The installer:

* Did not install the advertised software
* Dropped a Trojan payload in `AppData\Roaming`
* Established persistence through Startup shortcut
* Executed silently in the background

---

## 📊 Indicators of Compromise (IOCs)

* File Name: `remcmdstub.exe`
* Startup Entry: `client32`
* Execution Path: `AppData\Roaming`
* Persistence: Startup Folder autorun

---

## 🧠 SOC Analyst Skills Demonstrated

* Endpoint detection & response
* Alert triage and analysis
* Persistence mechanism identification
* Manual malware remediation
* Root cause investigation
* Documentation & reporting

---

## ✅ Outcome

* Trojan infection successfully contained
* Persistence mechanism removed
* Endpoint restored to secure state
* User awareness improved
* Incident documented for future reference

---

## 📚 Lessons Learned

* User directories are common malware drop locations
* Startup folder inspection is critical during investigations
* Social engineering via advertisement redirects is an effective infection vector
* Behavioral detection plays a key role in endpoint protection

---



<!--
**nileshmethri/nileshmethri** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->
