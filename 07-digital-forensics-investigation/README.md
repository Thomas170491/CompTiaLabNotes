# Digital Forensics Investigation

## Summary

This investigation analyzed three forensic disk images to identify concealed or deleted evidence. It discovered a hidden logical partition, recovered deleted NTFS files through metadata and carved an image from a damaged FAT filesystem.

**Outcome:** Successful recovery of evidence across hidden, deleted and logically corrupted storage scenarios.

## Evidence and Tools

| Category | Details |
|---|---|
| Platform | Kali Linux VM |
| Images | `ext-part-test-2.dd`, `7-ntfs-undel.dd`, `11-carve-fat.dd` |
| Tools | `fdisk`, `mmls`, TestDisk, `fiwalk`, `fsstat`, `fls`, `istat`, `tsk_recover`, `mount` |

## Investigation Findings

| Phase | Method | Evidence recovered | Interpretation |
|---|---|---|---|
| Hidden partition analysis | Compared partition tables and offsets with `fdisk`, TestDisk and Sleuth Kit tools | Hidden sixth logical volume; `second-3.txt` and `SECOND-3.txt` | Extended-partition structure concealed data from basic OS visibility |
| Deleted NTFS recovery | Examined metadata and ran `tsk_recover` | `mult2.dat`, `frag1.dat`, `frag3.dat`, `sing1.dat` | Deletion did not securely erase the underlying data |
| FAT file carving | Analyzed the damaged image with `fdisk`, `fiwalk` and TestDisk | `pumpkin.jpg` | Sector-level content survived filesystem damage |

## Forensic Analysis

### Hidden logical partition

Basic partition output did not expose the complete storage structure. Offset analysis and comparison across tools confirmed an additional logical volume inside the extended partition.

### Deleted NTFS files

NTFS metadata remained sufficient to identify and recover deleted files, demonstrating the difference between logical deletion and secure erasure.

### Corrupted FAT filesystem

Although the logical partition structure was invalid or missing, raw analysis and carving recovered an image from the disk data.

## Security Relevance

- Hidden partitions may provide covert storage on compromised systems.
- Deleted data can remain recoverable when secure wiping is not used.
- Filesystem corruption does not guarantee evidence destruction.
- Using multiple tools improves confidence and reduces reliance on a single interpretation.

## Skills Demonstrated

- Disk-image and partition-table analysis.
- Offset calculation and hidden-volume discovery.
- NTFS metadata recovery.
- File carving from damaged media.
- Cross-tool validation.
- Anti-forensics awareness and evidence reporting.

## Full Report

[Download the complete report](./report.pdf)

