# Hash Verification, File Reputation and Salting Analysis

## Summary

This lab applied cryptographic hashing to three defensive-security tasks: verifying a forensic image, triaging a suspicious binary and testing the effect of password salting on cracking effort.

**Outcome:** The local forensic image MD5 matched the trusted expected value, `nc.exe` produced mixed MetaDefender detections that required analyst context, and the password exercise demonstrated the weakness of unsalted hashes and the additional cracking work created by unique salt input.

## Environment and Tools

| Item | Value |
|---|---|
| Analyst system | Kali Linux |
| Integrity tools | `md5sum`, `sha1sum` |
| Reputation service | OPSWAT MetaDefender Cloud |
| Password tools | `openssl passwd`, John the Ripper |
| Forensic image | `ext3-img-kw-1.dd` |
| Suspicious file | `nc.exe` |

## Key Evidence

| Evidence | Result |
|---|---|
| Expected MD5 | `30e7f792cc853e34e17335b243605d3a` |
| Local MD5 | `30e7f792cc853e34e17335b243605d3a` |
| Integrity determination | Exact match |
| `nc.exe` SHA-1 | `57F0839433234285CC9DF96198A6CA58248A4707` |
| Reputation result | Associated with `nc.exe`; mixed engine detections |
| Linux password storage | Salted hashes observed; yescrypt format identified |
| Unsalted cracking test | Cracked quickly |
| Unknown-salt test | Estimated workload increased substantially |

## Analysis

Hash comparison is useful only when the expected hash is trusted. The matching MD5 values confirmed that the local forensic image was unchanged relative to the supplied reference, although MD5 is deprecated for modern collision-resistant security use.

The `nc.exe` lookup also showed why a reputation verdict is not enough by itself. Netcat is a dual-use tool: its presence can be legitimate or suspicious depending on file path, execution history, user context and network behavior.

The password exercise demonstrated why modern password storage uses unique salts and computationally expensive password-hashing functions. Salting does not make a weak password safe by itself, but it prevents identical passwords from producing identical stored hashes and defeats precomputed-table reuse.

## Recommended Controls

- Prefer SHA-256 or SHA-512 for modern file-integrity verification where available.
- Record expected and observed evidence hashes in investigation notes.
- Correlate file reputation with execution, path, user and network telemetry.
- Use multiple reputation sources before classifying dual-use tools.
- Store passwords with salted, stretched password-hashing algorithms such as yescrypt, bcrypt, scrypt, Argon2 or PBKDF2.

## Skills Demonstrated

- Evidence-integrity verification.
- Hash-based file reputation triage.
- Dual-use tool analysis.
- Linux password-hash interpretation.
- Password salting and cracking-risk analysis.

## Full Report

[Download the complete report](./report.pdf)
