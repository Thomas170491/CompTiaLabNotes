# Windows Security Gap Analysis

## Summary

This lab compared the effective configuration of a Windows 10 system with the Microsoft Security Baseline for Windows 10 version 1809. The review identified two credential-policy gaps: account lockout was disabled and the minimum password length was below the baseline.

**Outcome:** Two material authentication risks identified, assessed and prioritized for remediation.

## Environment

| Item | Value |
|---|---|
| Operating system | Windows 10 version 1809 |
| Build | `17763.4377` |
| Baseline | Microsoft Security Baseline for Windows 10 1809 |
| Tool | Microsoft Policy Analyzer |

## Method

1. Confirmed the OS version and build with `winver`.
2. Selected the matching Microsoft Security Baseline.
3. Loaded the baseline into Policy Analyzer.
4. Compared recommended settings against the effective local configuration.
5. Assessed each deviation by likelihood, impact and remediation priority.

## Findings

| Finding | Baseline | Effective state | Risk | Security impact |
|---|---:|---:|---|---|
| No account lockout | 10 failed attempts | `0` / disabled | High | Permits unlimited authentication attempts and increases brute-force and password-spraying exposure |
| Weak minimum password length | 14 characters | 7 characters | Medium-High | Reduces entropy and increases dictionary, stuffing and offline-cracking risk |

## Security Analysis

The disabled lockout policy permits automated login attempts without an automatic delay or lockout. The seven-character minimum increases the chance that weak or reused passwords can be guessed or cracked. Together, these deviations create a practical path to credential compromise and possible lateral movement.

## Recommended Remediation

- Set the account-lockout threshold to 10 failed attempts.
- Configure a 15-minute lockout duration.
- Increase minimum password length to at least 14 characters.
- Apply settings centrally through Group Policy.
- Filter known weak and commonly used passwords.
- Require MFA where supported.
- Alert on repeated failures, lockouts and password-spraying patterns.

## Skills Demonstrated

- Security-baseline selection and comparison.
- Windows policy analysis.
- Authentication-risk assessment.
- Risk prioritization.
- Group Policy remediation planning.
- Translation of configuration gaps into monitoring use cases.

## Full Report

[Download the complete report](./report.pdf)

