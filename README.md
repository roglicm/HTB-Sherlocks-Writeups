# 🔍 HTB Sherlocks Portfolio

**Digital Forensics & Incident Response · Security Operations**

A collection of Hack The Box Sherlocks I have worked through while learning and practicing cybersecurity. I document my investigative approach, findings, and the techniques I use in each writeup. This repository is both a personal learning log and a resource for anyone exploring similar challenges.

| **11** Sherlocks completed | **2** tracks | **20+** tools explored |
| --- | --- | --- |
| DFIR and SOC | Forensics and security operations | See the tools section below |

## Areas of Focus

`DFIR` · `SOC Analysis` · `Windows Forensics` · `Linux and Container Forensics` · `Network Forensics` · `Email Security` · `Malware Analysis` · `Identity and Cloud Investigation`

## Investigation Highlights

| Sherlock | Investigation highlight |
| --- | --- |
| [Detroit Becomes Human (Hard)](DFIR/Detroit-Becomes-Human-(Hard)/) | Windows artifact analysis tracing a suspicious installer from browser history through execution and file system evidence. |
| [Frosted (Hard)](DFIR/Frosted-(Hard)/) | Container checkpoint forensics, Linux network artifacts, and Kubernetes service account investigation. |
| [Stonks (Insane)](DFIR/Stonks-(Insane)/) | NTFS Data Deduplication analysis and recovery of a deleted financial report from a seized disk image. |
| [Holmes 2025 4: The Tunnel Without Walls (Hard)](DFIR/Holmes-2025-4-The-Tunnel-Without-Walls-(Hard)/) | Linux memory analysis to investigate a covert channel, deleted file, and rootkit activity. |
| [VelvetThrone (Hard)](DFIR/VelvetThrone-(Hard)/) | Identity and endpoint investigation covering MFA push bombing, persistence, RC4-encrypted C2, and DNS-based exfiltration. |

## Tools & Technologies

- **Forensics and triage:** KAPE, EZ Parser, Timeline Explorer, MFTECmd, Registry Explorer, Autopsy, FTK Imager
- **Memory and Linux analysis:** Volatility 3, CRIU, `crit`, Bash, `strings`, HxD, Dedup Explorer
- **Windows and event analysis:** Chainsaw, PowerShell, SQLite, DB Browser for SQLite
- **Network and malware analysis:** Wireshark, CyberChef, `jq`, VirusTotal
- **Email and credential analysis:** Thunderbird, KeePass4Brute

## Sherlocks and Skills Learned

| Sherlock | Skills Learned |
| --- | --- |
| [Detroit Becomes Human (Hard)](DFIR/Detroit-Becomes-Human-(Hard)/) | `DFIR`, `Windows Forensics`, `KAPE`, `Edge History`, `SQLite`, `$MFT`, `Chainsaw`, `MSI Installer` |
| [Frosted (Hard)](DFIR/Frosted-(Hard)/) | `DFIR`, `Container Forensics`, `CRIU`, `Linux`, `Network Connections`, `JWT`, `Kubernetes` |
| [Holmes 2025 4; The Tunnel Without Walls (Hard)](DFIR/Holmes-2025-4-The-Tunnel-Without-Walls-(Hard)/) | `DFIR`, `Linux Memory Forensics`, `Volatility`, `CRIU`, `Rootkit`, `Credential Analysis` |
| [Stonks (Insane)](DFIR/Stonks-(Insane)/) | `DFIR`, `Windows Forensics`, `NTFS`, `Data Deduplication`, `File Recovery`, `Autopsy`, `FTK Imager`, `HxD`, `Dedup Explorer` |
| [SillyEli (Hard)](DFIR/SillyEli-(Hard)/) | `DFIR`, `Windows Artifacts`, `Registry Forensics`, `Browser Forensics`, `Timeline Analysis` |
| [Streamer (Hard)](DFIR/Streamer-(Hard)/) | `DFIR`, `Windows Forensics`, `Event Logs`, `Registry`, `Timeline Analysis` |
| [VelvetThrone (Hard)](DFIR/VelvetThrone-(Hard)/) | `DFIR`, `Okta`, `Sysmon`, `RC4`, `C2 Analysis`, `DNS`, `SharePoint` |
| [Email_Analysis (Medium)](SOC/Email-Analysis-(Medium)/) | `SOC`, `Email Analysis`, `Phishing`, `Thunderbird`, `VirusTotal`, `SHA-256` |
| [Holmes 2025 2-The Watchman's Residue (Medium)](SOC/Holmes-2025-2-The-Watchman-s-Residue-(Medium)/) | `SOC`, `DFIR`, `Wireshark`, `PCAP`, `TeamViewer`, `KAPE`, `USN Journal`, `Persistence` |




