# Cybersecurity Lab Portfolio

Hands-on security labs focused on SOC analysis, digital forensics and incident response (DFIR), network traffic analysis, Windows security, vulnerability management, secure administration, resilience and security configuration review.

Each numbered folder contains a concise case-study README and supporting PDF report or evidence. All exercises were completed in controlled training environments using fictional systems and accounts.

## Featured Investigation

### [DC10 Audit Tampering and Credential Theft](./06-audit-tampering-investigation/)

A multi-source SOC/DFIR investigation correlating Wazuh alerts, Windows events, RDP activity, phishing evidence, firewall logs and a packet capture. The investigation reconstructed an attack chain from proxy manipulation and plaintext credential interception to privileged domain-controller access and audit-policy tampering.

**Key evidence:** Wazuh Rules `60112` and `92653`, Windows Event IDs `4719` and `4648`, Logon Types `10` and `2`, OPNsense traffic and an HTTP credential-bearing packet capture.


## Start Here — SOC / DFIR Highlights

| Lab | Why it matters |
|---|---|
| 🔥 [DC10 Audit Tampering Investigation](./06-audit-tampering-investigation/) | Multi-source Wazuh investigation, Windows events, RDP, firewall and PCAP correlation |
| 🔥 [SQL Injection Exploitation & Detection](./13-sqli-exploitation-detection/) | Attack reconstruction from Apache logs after database enumeration and credential-hash exposure |
| 🔥 [Digital Forensics Investigation](./07-digital-forensics-investigation/) | Hidden partitions, deleted NTFS recovery and FAT file carving |
| ⭐ [Network Traffic Investigation](./01-network-traffic-investigation/) | Wireshark DNS/HTTP analysis and TCP/HTTP stream reconstruction |
| ⭐ [Credentialed Vulnerability Scanning](./17-vulnerability-scanning/) | Greenbone/GVM authenticated scanning, CVE/CVSS and remediation workflow |

## Lab Index

| # | Lab | Focus | Principal tools | Status |
|---|---|---|---|---|
| 01 | [Network Traffic Investigation](./01-network-traffic-investigation/) | DNS/HTTP analysis and stream reconstruction | Wireshark | Complete |
| 02 | [On-Path Attack with Burp Suite](./02-on-path-attack-burp-suite/) | Proxy manipulation and credential interception | Burp Suite, Apache | Complete |
| 03 | [EFS Data Recovery Agent](./03-efs-data-recovery-agent/) | Encryption recovery and key-loss validation | EFS, `cipher`, Local Security Policy | Complete |
| 04 | [RDP and SSH Remote Access](./04-remote-access-rdp-ssh/) | Secure remote administration | RDP, SSH | Complete |
| 05 | [Windows Container Security](./05-container-security/) | Container lifecycle, identity, networking and persistence | Docker, PowerShell | Complete |
| 06 | [DC10 Audit Tampering Investigation](./06-audit-tampering-investigation/) | Alert triage, correlation and attack reconstruction | Wazuh, Windows logs, Wireshark, OPNsense | Complete - flagship |
| 07 | [Digital Forensics Investigation](./07-digital-forensics-investigation/) | Hidden partitions, deleted files and carving | TestDisk, Sleuth Kit | Complete |
| 08 | [Security Gap Analysis](./08-gap-analysis/) | Windows baseline and credential-policy review | Microsoft Policy Analyzer | Complete |
| 09 | [Joe Sandbox Submission Methods](./09-malware-sandbox-submission/) | Malware-analysis workflow selection | Joe Sandbox Cloud | Complete |
| 10 | [Drive Sanitization](./10-drive-sanitization/) | Deleted-data recovery and secure media sanitization | TestDisk, `shred`, `dd` | Complete |
| 11 | [Hash Verification, File Reputation and Salting](./11-hash-verification-file-reputation/) | Evidence integrity, file triage and password-hash security | `md5sum`, `sha1sum`, MetaDefender, John the Ripper | Complete |
| 12 | [Windows Server Backup and File Recovery](./12-backup-and-recovery/) | Backup resilience and restore validation | Windows Server Backup, DiskPart | Complete |
| 13 | [SQL Injection Exploitation and Detection](./13-sqli-exploitation-detection/) | SQLi exploitation, database enumeration and log detection | DVWA, MariaDB, Apache logs | Complete |
| 14 | [Threat Intelligence and Exploit Research](./14-threat-intelligence/) | IoC enrichment, threat hunting and exploit-informed prioritization | CIS feeds, AlienVault OTX, Exploit DB, GHDB | Complete |
| 15 | [Hyper-V Virtualization and Network Isolation](./15-hyper-v-virtualization-security/) | VM deployment, virtual switching and isolation | Hyper-V, PowerShell | Complete |
| 16 | [Group Policy Configuration and Validation](./16-group-policy-security/) | OU/GPO configuration, scripts and effective-policy validation | Group Policy, `gpresult`, RSOP | Complete - 10/10 lab |
| 17 | [Credentialed Vulnerability Scanning](./17-vulnerability-scanning/) | Authenticated vulnerability assessment and CVE/CVSS analysis | Greenbone/GVM, MITRE, NVD | Complete |


## Skills Demonstrated

- SIEM alert validation, triage and analyst disposition.
- Correlation of endpoint, authentication, firewall and network evidence.
- Windows event-log and remote-access analysis.
- Packet filtering, protocol analysis and HTTP stream reconstruction.
- Incident timeline development, root-cause analysis and remediation planning.
- Disk-image analysis, hidden-volume discovery, deleted-file recovery and file carving.
- Drive sanitization, secure deletion and recovery validation.
- File-integrity hashing, reputation triage and password-hash security analysis.
- SQL injection exploitation and web-server log detection in a controlled environment.
- Credentialed vulnerability scanning, CVE/CVSS interpretation and remediation planning.
- Threat-intelligence enrichment and exploit-informed vulnerability prioritization.
- Windows encryption, recovery-policy, Group Policy and backup/recovery administration.
- Hyper-V and container isolation, networking and security review.
- Clear, evidence-focused technical reporting.

## Repository Structure

```text
CompTiaLabNotes/
├── README.md
├── 01-network-traffic-investigation/
│   ├── README.md
│   └── report.pdf
├── ...
└── 17-vulnerability-scanning/
    ├── README.md
    └── report.pdf
```

## Evidence and Privacy

Reports intentionally redact credentials and exclude unnecessary sensitive information. System names, addresses and user identities belong to controlled training scenarios and are included only where they support the analysis.

The Group Policy folder uses the original Lab on Demand score report as supporting evidence; its README only states tasks that are directly visible in that score report.
