# Drive Sanitization

## Summary

This lab compared normal deletion, forensic recovery, secure file deletion, formatting and full-disk zeroization on a simulated removable storage device in Kali Linux.

**Outcome:** Standard deletion was recoverable with TestDisk. `shred` prevented recovery of readable file contents but left some metadata visible. Formatting removed visible file structures in the tested workflow, while full-disk zeroization with `dd` removed the partition structure and provided the strongest sanitization result.

## Environment

| Item | Value |
|---|---|
| System | Kali Linux |
| Target device | 80 GiB simulated removable storage |
| Disk / partition | `/dev/sdb` / `/dev/sdb1` |
| Filesystem | FAT32 |
| Mount point | `/mnt/SalesStorage` |
| Tools | `fdisk`, `mkfs`, `mount`, `rm`, TestDisk, `shred`, `dd` |

## Key Evidence

| Test | Result | Security meaning |
|---|---|---|
| Normal deletion with `rm -r` | Deleted directory recovered with TestDisk | Deletion removed references, not underlying data |
| Secure deletion with `shred -uvz` | Recovered files no longer contained readable content | File contents were overwritten before deletion |
| Metadata after shredding | Directory and filenames remained visible | File-level sanitization may still leak context |
| Reformat with `mkfs -t fat` | TestDisk did not recover the deleted files | Formatting reduced recoverability but is not reliable sanitization by itself |
| Full-disk `dd` zeroization | Partition table removed; no recoverable partitions found | Whole-device overwrite provided the strongest tested result |

## Method

1. Partitioned and formatted `/dev/sdb` as a controlled FAT32 test device.
2. Copied sample data and deleted a directory normally.
3. Used TestDisk to confirm that normal deletion was reversible.
4. Securely deleted files with `shred` and repeated recovery testing.
5. Reformatted the partition and tested recovery again.
6. Repopulated the device, zeroed the entire disk with `dd`, and verified the result with `fdisk` and TestDisk.

## Security Analysis

The lab demonstrated that deletion, formatting and sanitization are different controls. Normal deletion does not destroy underlying data. File-level overwriting can protect contents while leaving metadata artifacts. For sensitive end-of-life media, a whole-device sanitization method must be chosen based on the media type and data classification.

## Recommended Controls

- Do not treat normal deletion or formatting as secure destruction.
- Use full-disk overwrite, crypto-erase, manufacturer secure erase or physical destruction where appropriate.
- Prefer manufacturer secure erase, crypto-erase or physical destruction for SSD/flash media because wear leveling can limit software overwrites.
- Encrypt removable media before use.
- Record sanitization method, device identity, operator, date and verification result.
- Validate sanitization through recovery testing or equivalent verification.

## Skills Demonstrated

- Data sanitization and media handling.
- Deleted-file recovery with TestDisk.
- Linux disk and filesystem administration.
- Secure deletion and zeroization validation.
- Evidence-based comparison of disposal controls.

## Full Report

[Download the complete report](./report.pdf)
