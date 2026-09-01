# EFS Data Recovery Agent Configuration

## Summary

This lab configured and validated a Windows Encrypting File System (EFS) Data Recovery Agent on a standalone host. A user encrypted two files, then lost access after an administrator forcibly reset the account password. Recovery failed until the DRA private key was imported, after which the administrator decrypted the files and restored user access.

**Outcome:** Successful validation of EFS key-loss behavior and preconfigured DRA recovery.

## Environment

| Item | Value |
|---|---|
| System | PC10, removed from the domain |
| Test user | Pat |
| Administrator | Admin |
| Recovery files | `EFSRA.CER`, `EFSRA.PFX` |
| Test folder | `C:\SecReports` |
| Tools | PowerShell, Command Prompt, `cipher`, Local Security Policy |

## Key Evidence

| Evidence | Result |
|---|---|
| DRA creation | Public certificate and password-protected private key created |
| Recovery policy | `EFSRA.CER` added as the local Data Recovery Agent |
| Encrypted files | `Jan-Security.txt`, `Feb-Security.txt` |
| Control file | `Mar-Security.txt` remained unencrypted |
| Pre-recovery test | Administrator could see but not open the encrypted files |
| Key-loss simulation | Pat lost access after the forced password reset |
| Recovery dependency | Decryption succeeded only after importing `EFSRA.PFX` |
| Final result | Files decrypted and user access restored |

## Method

1. Generated DRA material with `cipher /r:EFSRA`.
2. Added the public certificate to Local Security Policy before encryption.
3. Created two encrypted files and one unencrypted control file.
4. Confirmed that the administrator could not read the encrypted content.
5. Forced a password reset to simulate loss of access to the user's EFS key.
6. Tested recovery before and after importing the DRA private key.
7. Decrypted the protected files and validated restored access.

## Security Analysis

EFS protected file contents but did not hide filenames or file existence. The public CER established the recovery identity in policy, while the PFX contained the private key required for actual recovery. This makes the DRA private key a high-value asset requiring strict custody.

## Operational Lessons

- EFS recovery must be planned before files are encrypted.
- A forced password reset can break access to a user's EFS private key.
- A DRA decrypts protected data; it does not restore the user's original key.
- DRA private keys require secure backup, access control and auditing.
- Enterprise environments should use centralized recovery and key-management procedures.

## Skills Demonstrated

- Windows EFS configuration and validation.
- Certificate and private-key handling.
- Recovery-policy administration.
- Controlled key-loss testing.
- Security and business-continuity analysis.

## Full Report

[Download the complete report](./report.pdf)

