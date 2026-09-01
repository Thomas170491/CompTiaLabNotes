# Cybersecurity Lab Portfolio

Hands-on security labs focused on SOC analysis, digital forensics and incident response (DFIR), network traffic analysis, Windows security, secure administration and security configuration review.

Each folder contains a concise case-study README and a full PDF report. All exercises were completed in controlled training environments using fictional systems and accounts.

## Featured Investigation

### [DC10 Audit Tampering and Credential Theft](./06-audit-tampering-investigation/)

A multi-source SOC/DFIR investigation correlating Wazuh alerts, Windows events, RDP activity, phishing evidence, firewall logs and a packet capture. The investigation reconstructed an attack chain from proxy manipulation and plaintext credential interception to privileged domain-controller access and audit-policy tampering.

**Key evidence:** Wazuh Rules `60112` and `92653`, Windows Event IDs `4719` and `4648`, Logon Types `10` and `2`, OPNsense traffic and an HTTP credential-bearing packet capture.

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

## Skills Demonstrated

- SIEM alert validation, triage and analyst disposition.
- Correlation of endpoint, authentication, firewall and network evidence.
- Windows event-log and remote-access analysis.
- Packet filtering, protocol analysis and HTTP stream reconstruction.
- Incident timeline development, root-cause analysis and remediation planning.
- Disk-image analysis, metadata recovery and file carving.
- Windows encryption, recovery-policy and key-custody concepts.
- Security-baseline comparison and risk-prioritized gap analysis.
- Clear, evidence-focused technical reporting.

## Repository Structure

```text
CompTiaLabNotes/
├── README.md
├── 01-network-traffic-investigation/
│   ├── README.md
│   └── report.pdf
├── ...
└── 09-malware-sandbox-submission/
    ├── README.md
    └── report.pdf
```

## Evidence and Privacy

Reports intentionally redact credentials and exclude unnecessary sensitive information. System names, addresses and user identities belong to controlled training scenarios and are included only where they support the analysis.

