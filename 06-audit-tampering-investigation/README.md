# DC10 Audit Tampering and Credential Theft Investigation

## Executive Summary

This case study documents a SOC/DFIR investigation into Wazuh alerts reporting audit-policy changes on the `DC10` domain controller.

The investigation determined that a privileged user's credentials were intercepted after a phishing-induced proxy change routed plaintext HTTP traffic through an attacker-controlled system. The stolen credentials were used to access DC10 through RDP shortly before its audit policies were disabled.

**Analyst determination:** True positive  
**Severity:** High  
**Incident:** Phishing, proxy manipulation, plaintext credential interception, unauthorized RDP access and anti-forensic audit tampering

> Conducted in an authorized training environment. Credentials and sensitive values are redacted.

## Investigation Objectives

- Validate the Wazuh audit-tampering alerts.
- Identify the account and source system involved.
- Determine how the credentials were obtained.
- Reconstruct the attack timeline.
- Assess impact and recommend response actions.

## Environment and Data Sources

| System or tool | Role |
|---|---|
| Wazuh | Initial alerting and event correlation |
| DC10 | Target domain controller |
| MS10 (`10.1.16.2`) | Proxy, interception point and RDP source |
| PC10 (`10.1.24.101`) | Normal workstation of the compromised user |
| OPNsense | Firewall and network-flow evidence |
| Wireshark | HTTP credential-capture analysis |
| Windows Event Viewer | Authentication and audit-policy evidence |
| Thunderbird and Firefox | Phishing and proxy evidence |
| `auditpol` | Validation of DC10 audit state |

## Key Evidence

| Evidence | Finding | Interpretation |
|---|---|---|
| Wazuh Rule `60112` | 17 audit-policy alerts on DC10 | Possible defense evasion |
| Windows Event ID `4719` | Audit changes began at `17:56:05` | Confirmed policy modification |
| `auditpol` | DC10 showed **No Auditing** | Audit visibility was disabled |
| Wazuh Rule `92653` | RDP to DC10 at `17:55:26` from MS10 | Privileged access from an anomalous host |
| Windows Event ID `4648` | Alternate credentials used on MS10 | Supported credential misuse |
| Phishing email and `proxyset.bat` | Firefox redirected through MS10 | Established the interception path |
| OPNsense logs | MS10 connected to the target over port 80 | Confirmed unencrypted proxied traffic |
| `juiceshop.pcapng` | Login POST contained an email and redacted password | Confirmed plaintext credential interception |

## Reconstructed Timeline

| Time | Event |
|---|---|
| `17:48:14` | Dylan logged on interactively to MS10. |
| Before `17:54:24` | Jaime received the phishing email and executed `proxyset.bat`. |
| Before `17:54:24` | PC10 Firefox traffic was redirected through MS10. |
| `17:54:24` | Jaime's credentials appeared in a plaintext HTTP POST. |
| Approximately `17:54:25` | Firewall logs showed MS10 communicating over port 80. |
| `17:55:26` | Jaime's credentials were used for RDP from MS10 to DC10. |
| `17:56:05` | Audit-policy changes began on DC10. |
| After `17:56:05` | Wazuh generated 17 tampering alerts. |

## Investigation Findings

### 1. DC10 audit logging was disabled

Wazuh Rule `60112`, Event ID `4719` and `auditpol` independently confirmed that DC10 entered a **No Auditing** state. Disabling auditing on a domain controller is high-risk anti-forensic behavior because it reduces visibility into later activity.

### 2. Privileged RDP access originated from an anomalous system

The compromised account normally used PC10, but Wazuh Rule `92653` and Logon Type `10` showed RDP access to DC10 from MS10.

### 3. Another user supplied alternate credentials

Event ID `4648` showed alternate credentials used from MS10. The initiating session was associated with Dylan, supporting unauthorized use of Jaime's account.

### 4. Phishing redirected the victim's browser traffic

A phishing email led to execution of `proxyset.bat`, which configured Firefox to use MS10 as a manual proxy.

### 5. Credentials were exposed over plaintext HTTP

OPNsense logs showed MS10 communicating over port 80. Wireshark analysis of `juiceshop.pcapng` revealed a login POST containing Jaime's email address and password. The password is redacted from the public report.

## Attack Chain

1. Dylan obtained interactive access to MS10.
2. Jaime acted on a phishing message.
3. `proxyset.bat` redirected browser traffic through MS10.
4. Jaime authenticated to a web application over HTTP.
5. Credentials were captured from network traffic.
6. The credentials were used for RDP access to DC10.
7. DC10 audit policies were disabled.
8. Wazuh detected the policy changes.

## Response Recommendations

### Immediate containment

- Reset the compromised password and revoke active sessions.
- Isolate MS10 and PC10 while preserving evidence.
- Restrict RDP access to DC10.
- Re-enable and validate DC10 audit policies.
- Block the phishing infrastructure and related indicators.

### Investigation and prevention

- Preserve Wazuh alerts, Windows logs, firewall logs, scripts and packet captures.
- Review all DC10 activity after `17:56:05`.
- Investigate Dylan's activity across the environment.
- Enforce HTTPS and phishing-resistant MFA.
- Monitor audit-policy and proxy-configuration changes.
- Restrict direct RDP access to domain controllers.
- Apply script control or application allowlisting.

## MITRE ATT&CK Mapping

| Technique | ID | Evidence |
|---|---|---|
| Phishing | [T1566](https://attack.mitre.org/techniques/T1566/) | Email induced execution of a proxy script |
| Proxy | [T1090](https://attack.mitre.org/techniques/T1090/) | Browser traffic was redirected through MS10 |
| Network Sniffing | [T1040](https://attack.mitre.org/techniques/T1040/) | Credentials were recovered from HTTP traffic |
| Remote Services: RDP | [T1021.001](https://attack.mitre.org/techniques/T1021/001/) | Stolen credentials were used for RDP to DC10 |
| Disable Windows Event Logging | [T1562.002](https://attack.mitre.org/techniques/T1562/002/) | DC10 entered a No Auditing state |

## Skills Demonstrated

- SIEM alert triage and true-positive classification.
- Windows authentication-event analysis.
- Cross-source evidence correlation.
- Firewall and packet-capture analysis.
- Attack-timeline reconstruction.
- Root-cause, impact and remediation analysis.

## Full Report

[Download the complete investigation report](./report.pdf)

