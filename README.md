🔍 01 — Home SOC Lab 🟡 In Progress — 4/7

A working SIEM environment: a Windows 11 endpoint running Sysmon, an Ubuntu Splunk Enterprise server, log forwarding over an isolated VirtualBox NAT network, and a 7-panel security dashboard built on real endpoint data. Custom SPL detections for brute-force authentication and obfuscated PowerShell execution are next.

Stack: VirtualBox · Splunk Enterprise 10 · Universal Forwarder · Sysmon · SPL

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

🛡️ 02 — Vulnerability Assessment Report ⚪ Not Started — 0/6
