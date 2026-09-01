# On-Path Attack with Burp Suite

## Summary

This lab simulated an on-path attack in which Burp Suite operated as an unauthorized proxy on Kali Linux. A phishing-delivered batch script changed the victim browser's proxy configuration, redirecting web traffic through the attacker-controlled listener.

When the victim submitted credentials to an HTTP application, Burp Suite captured the login request and exposed the submitted values in plaintext.

**Analyst determination:** True positive - successful simulated credential interception through social engineering, proxy manipulation and insecure HTTP.

> Conducted in an authorized training environment. The captured password is redacted.

## Environment

| Item | Value |
|---|---|
| Proxy host | Kali Linux, `10.1.16.66` |
| Proxy listener | `10.1.16.66:8080` |
| Proxy tool | Burp Suite Community Edition |
| Delivery service | Apache2 |
| Configuration script | `newproxy.bat` |
| Victim system/user | MS10 / Jaime |
| Target application | `http://juiceshop.local` |

## Attack Chain

1. Configured a Burp proxy listener on Kali.
2. Hosted `newproxy.bat` from the Apache web root.
3. Simulated the victim downloading and executing the script.
4. Restarted the browser so the proxy configuration took effect.
5. Submitted credentials to the controlled HTTP application.
6. Reviewed Burp HTTP history and identified the credential-bearing request.

## Key Evidence

| Finding | Evidence | Impact |
|---|---|---|
| Unauthorized proxy established | Burp listener active on `10.1.16.66:8080` | Created visibility into victim web requests |
| Proxy settings changed | Victim executed `newproxy.bat` | Redirected browser traffic through Kali |
| Login request captured | POST to `/rest/user/login` in Burp HTTP history | Exposed authentication data before server response |
| Credentials exposed | Email and redacted password visible in POST body | Could enable account takeover or lateral movement |

## Security Analysis

The failed login response (`401`) did not prevent credential exposure because the submitted values had already traversed the proxy in plaintext. The principal control failures were social engineering, execution of an unapproved script, modifiable proxy settings and use of HTTP for authentication.

## Recommended Controls

- Reset exposed credentials and review authentication logs for reuse.
- Remove unauthorized proxy settings and search endpoints for similar scripts.
- Enforce HTTPS/TLS for all authenticated applications.
- Restrict proxy-setting changes where operationally appropriate.
- Use application allowlisting to prevent unapproved batch scripts.
- Alert on endpoint proxy changes and unusual outbound proxy usage.
- Require MFA and reinforce phishing-reporting procedures.

## MITRE ATT&CK Mapping

| Technique | ID | Evidence |
|---|---|---|
| Phishing | [T1566](https://attack.mitre.org/techniques/T1566/) | User was induced to execute a configuration script |
| Proxy | [T1090](https://attack.mitre.org/techniques/T1090/) | Browser traffic was routed through Kali |
| Network Sniffing | [T1040](https://attack.mitre.org/techniques/T1040/) | Plaintext credentials were observed in intercepted traffic |

## Full Report

[Download the complete report](./report.pdf)

