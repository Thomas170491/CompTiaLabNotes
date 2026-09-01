# Threat Intelligence and Exploit Research

## Summary

This lab examined how external threat intelligence can enrich SOC investigations and vulnerability management. It reviewed CIS indicator feeds, AlienVault OTX Pulses related to Mirai, Exploit Database and the Google Hacking Database.

**Outcome:** The lab connected IoC enrichment, threat hunting and exploit availability to practical detection and remediation decisions.

## Sources and Concepts

| Source | Purpose in the lab |
|---|---|
| CIS Real-Time Indicator Feeds | Review real-time IoC feed use |
| AlienVault OTX | Search Mirai Pulses and related indicators |
| Exploit Database | Review public exploit availability and filtering |
| Google Hacking Database | Review exposure-discovery search patterns |

## Key Findings

- OTX Pulses group indicators around malware, infrastructure and campaigns.
- Useful indicator types include hashes, domains, URLs, IPv4/IPv6 addresses and hostnames.
- Shared indicators across related Pulses can reveal reused infrastructure or campaign overlap.
- Exploit Database metadata and public proof-of-concept availability can help vulnerability teams assess practical risk.
- GHDB-style searches can identify exposed files or pages when used within an authorized scope.

## Defensive Use Cases

| Use case | Application |
|---|---|
| Alert enrichment | Add reputation and context to internal telemetry |
| Threat hunting | Search historical logs for known IoCs |
| Vulnerability prioritization | Escalate weaknesses with known public exploit code |
| Incident response | Identify related infrastructure and campaign overlap |
| DNS/proxy/firewall monitoring | Detect communication with known suspicious infrastructure |
| Exposure management | Identify accidental public exposure in authorized scopes |

## Security Analysis

Threat intelligence has the most value when it is validated and correlated with internal evidence. An IoC alone is not proof of compromise, and stale or low-confidence indicators can create false positives. Exploit availability should influence vulnerability priority, but asset criticality, exposure and compensating controls still matter.

## Recommended Controls

- Integrate trusted intelligence into SIEM, EDR, DNS, proxy and firewall workflows.
- Track source, confidence, age and expiration of IoCs.
- Validate indicators before blocking business-critical traffic.
- Use threat feeds for retrospective searches during investigations.
- Monitor exploit availability alongside vendor advisories.
- Perform exposure research only within authorized scope and from appropriate isolated systems.

## Skills Demonstrated

- Threat-intelligence source review.
- IoC filtering and enrichment.
- Threat-hunting workflow design.
- Exploit-informed vulnerability prioritization.
- Security research scope and safety considerations.

## Full Report

[Download the complete report](./report.pdf)
