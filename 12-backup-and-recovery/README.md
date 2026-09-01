# Windows Server Backup and File Recovery

## Summary

This lab implemented and validated file-level backup and recovery on a Windows Server 2019 system. A secondary disk was prepared as dedicated backup media, `C:\Users` was backed up, a test file was deliberately deleted and removed from the Recycle Bin, and the file was successfully restored.

**Outcome:** The restore test confirmed that the backup set was usable rather than merely reporting a successful backup job.

## Environment

| Item | Value |
|---|---|
| System | PC10 |
| Operating system | Windows Server 2019 |
| Backup source | `C:\Users` |
| Backup target | Disk 1 / `Backup01` / `F:` |
| Tools | Windows Server Backup, DiskPart |

## Method

1. Prepared Disk 1 as an NTFS backup volume named `Backup01`.
2. Created controlled test data in user and public profile locations.
3. Performed a one-time backup of `C:\Users` to `F:`.
4. Deleted `document01.txt` and emptied the Recycle Bin.
5. Restored `document01.txt` from the backup set and confirmed recovery.

## Key Evidence

| Finding | Evidence | Security value |
|---|---|---|
| Dedicated backup target | Disk 1 formatted as `Backup01` and assigned `F:` | Reduced dependence on the primary OS volume |
| Recovery point created | `C:\Users` backed up with Windows Server Backup | Provided a restore source after loss or corruption |
| Restore validated | Deleted `document01.txt` recovered successfully | Demonstrated actual recoverability |

## SOC / Incident Response Relevance

Validated backups are a core resilience control for ransomware, accidental deletion, insider sabotage, failed patching, corruption and endpoint compromise. A completed backup job is not sufficient evidence of resilience until restoration has been tested.

## Recommended Controls

- Schedule recurring backups instead of relying on one-time manual jobs.
- Maintain an off-system, off-site, offline or air-gapped copy where appropriate.
- Protect backup media with access control and encryption.
- Alert on failed backup and restore operations.
- Document scope, retention, ownership and recovery procedures.
- Test restoration periodically.

## Skills Demonstrated

- Windows Server Backup administration.
- Backup-media preparation.
- File-level recovery validation.
- Resilience and recovery planning.
- Incident-recovery control analysis.

## Full Report

[Download the complete report](./report.pdf)
