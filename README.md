# Security Operations Lab

Hands-on SOC analyst portfolio — three self-built projects covering detection engineering, vulnerability assessment, and adversary emulation, built end-to-end in a home lab environment.

Built alongside the [TryHackMe SOC Level 1](https://tryhackme.com/path/outline/soclevel1) learning path. Pairs with my capstone project, [AU-Cyber-Threat-Intelligence](https://github.com/Popsy96/AU-Cyber-Threat-Intelligence) — that project maps real-world OSINT threat intel to MITRE ATT&CK; this lab proves I can take that same intelligence and operationalize it: detect it, validate it, and report on it.

---

## Projects

### 🔍 [01 — Home SOC Lab](./home-soc-lab/) `🟡 In Progress — 4/7`
A working SIEM environment: a Windows 11 endpoint running Sysmon, an Ubuntu Splunk Enterprise server, log forwarding over an isolated VirtualBox NAT network, and a 7-panel security dashboard built on real endpoint data. Custom SPL detections for brute-force authentication and obfuscated PowerShell execution are next.

**Stack:** VirtualBox · Splunk Enterprise 10 · Universal Forwarder · Sysmon · SPL

- [x] VirtualBox + Windows VM + Sysmon installed and logging
- [x] Splunk server VM running, accessible via web UI
- [x] Universal Forwarder shipping logs successfully (Security + Sysmon)
- [ ] 2+ working detections (brute force, PowerShell) with saved alerts
- [x] Dashboard with 3+ panels (7 panels, driven by a shared time picker)
- [ ] Screenshots captured for every key step
- [ ] README.md written and pushed

**Highlights so far**
- Fixed forwarder access errors for the Sysmon channel (errorCode=5) by running the Universal Forwarder as LocalSystem
- Diagnosed a sourcetype change (`XmlWinEventLog`) after installing the Sysmon add-on
- Baselined normal activity: most logons are Type 5 (services), not interactive users
- Flagged a 7-day spike in EventCode 4907 (audit policy changes) for investigation

### 🛡️ [02 — Vulnerability Assessment Report](./vulnerability-assessment/) `⚪ Not Started — 0/6`
A pentest-style assessment of a deliberately vulnerable host — Nmap recon, OpenVAS scanning, manual CVSS v3.1 scoring, and a client-style remediation report.

**Stack:** Kali Linux · OpenVAS/Greenbone · Metasploitable 2 · CVSS v3.1

- [ ] Metasploitable 2 + Kali running in isolated network
- [ ] OpenVAS installed and scan completed
- [ ] Nmap recon results documented
- [ ] 5–8 findings manually CVSS-scored
- [ ] Full report written (exec summary → findings → remediation)
- [ ] Report PDF + README pushed

### 🎯 [03 — MITRE ATT&CK Threat Emulation](./mitre-attack-emulation/) `⚪ Not Started — 0/6`
Closing the loop: simulating real adversary techniques (T1110, T1059.001, T1053.005, T1003.001) inside the Home SOC Lab using Atomic Red Team, then validating whether the detections built in Project 1 actually catch them — including an honest coverage gap.

**Stack:** Atomic Red Team · Splunk · MITRE ATT&CK Navigator

- [ ] Invoke-AtomicRedTeam installed on lab Windows VM
- [ ] 3–4 ATT&CK techniques selected and emulated
- [ ] Corresponding Splunk detections written and validated
- [ ] Full kill chain documented for at least one technique
- [ ] Coverage table built (including at least one honest gap)
- [ ] README ties back to capstone CTI Dashboard work

---

## Overall Progress

`Home SOC Lab` 🟩🟩🟩🟩⬜⬜⬜ **4/7**
`Vulnerability Assessment` ⬜⬜⬜⬜⬜⬜ **0/6**
`MITRE ATT&CK Emulation` ⬜⬜⬜⬜⬜⬜ **0/6**

*Last updated: 22 December 2026*

---

## Why this lab exists

Most graduate portfolios show isolated exercises. This one shows a full lifecycle: **build the infrastructure → engineer detections → assess vulnerabilities → emulate real techniques → validate (or find gaps in) coverage** — the same intelligence-to-detection loop covered conceptually in my capstone, now running live.

---

## About

Built by **Poojit "Popsy" Kasina** — Master of Cybersecurity graduate (AAHE Melbourne), currently completing TryHackMe SOC Level 1 and pursuing SOC Analyst roles.
