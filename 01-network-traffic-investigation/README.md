# Network Traffic Investigation

## Summary

This lab used Wireshark on Kali Linux to capture and analyze traffic generated during controlled web browsing. The investigation validated DNS resolution, identified HTTP requests, reviewed TCP session termination and reconstructed an HTTP stream containing plaintext DVWA content.

**Outcome:** Successful capture and reconstruction of client-server traffic, demonstrating both the evidentiary value of packet analysis and the confidentiality risk of unencrypted HTTP.

## Environment

| Item | Value |
|---|---|
| Analyst system | Kali Linux VM |
| Interface | `eth0` |
| Analyst IP | `10.1.16.66` |
| Server IP | `172.16.0.201` |
| Target domains | `www.structureality.com`, `dvwa.structureality.com` |
| Tool | Wireshark |

## Key Evidence

| Evidence | Finding |
|---|---|
| DNS queries and responses | Both target domains resolved to `172.16.0.201` |
| First HTTP GET | Observed in frame `12` |
| TCP FIN analysis | First FIN originated from `10.1.16.66` in frame `29` |
| TCP stream | Stream index `1` reconstructed successfully |
| Recovered content | `<h1>Welcome to Damn Vulnerable Web Application!</h1>` |
| Stream direction | Server to client |

## Investigation Method

1. Captured traffic on `eth0` while browsing the controlled target domains.
2. Used `dns` and `http` display filters to validate name resolution and web communication.
3. Applied IP, TTL and ARP filters to test protocol-aware filtering logic.
4. Used `tcp.flags.fin == 1` to identify session-closure behavior.
5. Used **Follow TCP Stream** and **Follow HTTP Stream** to reconstruct the conversation.

## SOC/DFIR Relevance

The same techniques can support investigations into suspicious outbound connections, malware downloads, command-and-control traffic, DNS indicators, data exfiltration and plaintext data exposure. The lab also showed why incorrect filter logic can hide relevant evidence.

## Security Lessons

- Plaintext HTTP can expose credentials, form data, internal paths and application content.
- DNS, firewall, endpoint and SIEM evidence should be correlated when TLS prevents payload inspection.
- Frame numbers and stream indexes are capture-specific and must be documented carefully.
- Packet filters should be validated to avoid accidentally excluding relevant traffic.

## Skills Demonstrated

- Wireshark capture and display filtering.
- DNS and HTTP protocol analysis.
- TCP flag interpretation.
- Stream reconstruction.
- Evidence selection and SOC-style reporting.

## Full Report

[Download the complete report](./report.pdf)

