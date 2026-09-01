# RDP and SSH Remote Access

## Summary

This lab configured and validated two common remote-administration protocols: Windows Remote Desktop for graphical administration and SSH for encrypted command-line access from Windows to Kali Linux.

**Outcome:** Successful cross-platform remote-access validation with a security review of authentication, encryption, host verification and network exposure.

## Protocol Comparison

| Protocol | Port | Use case | Primary security concern |
|---|---:|---|---|
| RDP | TCP `3389` | Graphical Windows administration | Brute force, stolen credentials and broad network exposure |
| SSH | TCP `22` | Encrypted command-line administration | Weak passwords, unmanaged keys and ignored host-key warnings |

## Method

1. Enabled Remote Desktop on the Windows target.
2. Verified addressing with `ipconfig`.
3. Connected with `mstsc` and authenticated using Windows credentials.
4. Verified and started the SSH service on Kali Linux.
5. Identified the Kali address with `ip a`.
6. Connected from Windows using `ssh username@IP-address`.
7. Confirmed command-line administration without a graphical dependency.

## Security Analysis

RDP and SSH are legitimate administrative services but become high-value attack surfaces when exposed too broadly. RDP is frequently targeted through credential attacks. SSH encrypts the session, but users must validate host keys to reduce spoofing and on-path risks.

## Recommended Controls

- Restrict access with firewall rules, VPNs and network segmentation.
- Never expose RDP directly to untrusted networks.
- Require MFA or privileged-access controls where supported.
- Prefer SSH keys over reusable passwords.
- Disable password-based SSH authentication when operationally feasible.
- Monitor failed logons, unusual access times and new source systems.
- Apply least privilege to remote-administration accounts.

## Skills Demonstrated

- Windows RDP configuration and use.
- Linux SSH service validation.
- Cross-platform remote administration.
- Remote-access risk assessment.
- Network-exposure and authentication-control review.

## Full Report

[Download the complete report](./report.pdf)

